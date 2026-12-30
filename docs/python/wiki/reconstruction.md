# MRF Reconstruction (Python)

OpenMRF provides three ways to reconstruct 2D non-Cartesian MRF data: direct matching, SVD matching and iterative low-rank reconstruction. All three are available through the same public interface, `omrf.MRF_recon()`. We recommend starting from [`demo_recon_mrf_2D.py`](https://github.com/OpenMRF/openmrf-core-python/blob/main/demos/reconstructions/demo_recon_mrf_2D.py) rather than assembling the complete pipeline yourself.

!!! info "Requirements"
    The 2D MRF pipeline uses the JAX-native NUFFT backend (`jax-finufft`) for shared coil calibration as well as direct, SVD and iterative reconstruction. On native Windows, use the CPU installation with `--with-jaxnufft`, or use Linux/WSL2. See [Troubleshooting](../troubleshoot.md#native-windows-jax-finufft).

## Select the reconstruction mode

| Mode | What is reconstructed? | When to use |
| --- | --- | --- |
| Direct | Individual temporal frames using an adjoint NUFFT, followed by full dictionary matching. | Reference/debugging, small or sufficiently sampled datasets. High memory demand for long fingerprints. |
| SVD | Adjoint reconstruction of temporal subspace coefficients, followed by compressed matching. | Quick initial inspection with a reduced temporal dimension. |
| Low-rank | Iterative data-consistent reconstruction in the temporal subspace, followed by compressed matching. | Highly undersampled data, when iterative reconstruction and regularization are beneficial. |

Choose one or more modes using `params_reco`. For an initial SVD reconstruction, for example:

```python
params_reco.direct_matching = False
params_reco.svd_matching    = True
params_reco.lowrank         = False
```

For iterative low-rank reconstruction, set `lowrank = True`. Multiple enabled modes share preprocessing and the dictionary, but each requires its own reconstruction and matching step.

## What the pipeline does

```mermaid
flowchart TD
    A[Raw data, noise and sequence backup] --> C[Prewhitening and trajectory preparation]
    B[Pulseq file and tissue LUT] --> D[Dictionary and temporal basis]
    C --> E[Coil calibration]
    D --> E
    E --> F{Reconstruction mode}
    F --> G[Direct frames]
    F --> H[SVD coefficients]
    F --> I[Iterative low-rank coefficients]
    G --> J[Dictionary matching]
    H --> J
    I --> J
    J --> K[Quantitative maps]
```

The pipeline resolves the original `.seq` file, simulates or loads the dictionary, and obtains the temporal basis. The data are prewhitened if noise data are available. The readout and trajectory are cropped consistently, density compensation is estimated and the final receive-coil sensitivities are calculated. The enabled reconstruction modes then reconstruct the images and match their temporal signals to the dictionary. For rosette multi-echo data, an additional water/fat separation stage precedes matching.

## Configure a study

The main settings are grouped into three namespaces:

| Namespace | Controls |
| --- | --- |
| `params_dict` | Sequence, simulation core, RF modeling, temporal basis energy and spatial sampling. |
| `params_reco` | Reconstruction modes, trajectory processing, coil handling and matching. |
| `params_lr` | Iterative solver and regularization; used for low-rank mode. |

Edit the study paths and settings in the demo. When `path_raw_traj = 0`, the demo passes `ktraj_meas = None` and the nominal trajectory is used. If a calibration scan is supplied, the demo checks the trajectory hash before using it. See [Trajectory Calibration](trajectory.md).

For `params_dict`, choose a sensible tissue grid and RF modeling method (see [Dictionary Generation](dictionary_generation.md)). `seq_path = None` allows the pipeline to locate the `.seq` from the backup identifiers; set an explicit path if necessary. Keep `adc_reference = "first"` for multi-echo data.

## Coil calibration and image geometry

| Setting in `params_reco` | Purpose |
| --- | --- |
| `rovir.on` | Optional region-optimized virtual coil selection; inspect the ROI and resulting coil images. |
| `coil_comp`, `n_coils` | Optional SVD coil compression and target coil count. |
| `espirit` | Use [ESPIRiT](https://doi.org/10.1002/mrm.24751) sensitivity maps when true; otherwise use OpenAdapt. |
| `read_os` | Oversampling of the reconstruction grid; final images are cropped. |
| `zero_filling` | Optional interpolation of reconstructed images. It does not increase acquired spatial resolution. |
| `dcf_device` | Device used for density compensation (`cpu` or `gpu`). |
| `gpu_rovir`, `gpu_coil_comp`, `gpu_espirit`, `gpu_matching` | Device controls for selected stages; use false on CPU-only systems. |

The demo uses a first temporal component image to calibrate the coil basis and sensitivity maps. Look at `images.pc1` to check the coil images, particularly when selecting an ROI for ROVIR. Coil compression can reduce memory and runtime; excessive compression may discard relevant signal. With manual ROVIR selection, make sure the region covers the tissue of interest.

## Iterative low-rank reconstruction

For an advanced application, the signal at each voxel is represented by coefficients in the dictionary-derived temporal basis. In a simplified notation, the reconstruction solves

$$ \widehat{x}=\arg\min_x \|E x-y\|_2^2 + \lambda_{\mathrm{TV}}\mathcal{R}_{\mathrm{TV}}(x)+\lambda_{\mathrm{LLR}}\mathcal{R}_{\mathrm{LLR}}(x). $$

Here $x$ contains the subspace coefficient images, $y$ denotes the weighted measured data and $E$ incorporates the temporal basis, coil sensitivities, non-Cartesian sampling and weighting. Spatial TV favors spatially coherent images; locally low-rank regularization exploits correlations in local image blocks. The solver uses nonlinear conjugate gradients. The numerical weights depend on the pipeline's normalization, and are not directly transferable to unrelated reconstruction packages.

The demo provides the following example settings:

```python
params_lr.n_iter            = 25
params_lr.lambda_spatial_tv = 0.003
params_lr.lambda_llr        = 0.02
params_lr.block_dim         = (6, 6)
params_lr.block_step        = 6
```

These are starting values, not universal optima. Too little regularization may leave undersampling artifacts; too much may blur structures or bias quantitative maps. Compare several settings on representative data. Increasing the dictionary energy threshold or `params_reco.n_pcs` can retain more temporal detail but increases the cost of the inverse problem. Use `n_pcs` only within the available dictionary rank.

## Run and inspect the results

With the variables initialized as in the demo:

```python
match, images, dict_comp = omrf.MRF_recon(
    DATA, NOISE, PULSEQ, params_dict, params_reco, params_lr,
    ktraj_meas, LUT, study_info=study_info,
)
```

| Output | Description |
| --- | --- |
| `match.lowrank`, `match.svd`, `match.direct` | Map namespace for each enabled mode. E.g. `match.lowrank.T1` is in seconds for conventional MRF. |
| `images` | Reconstructed coefficient images (or direct temporal images if saved), plus `pc1` coil images. |
| `dict_comp` | Compressed dictionary, including `phi`, `svd` and `NPCs`. |

For low-rank reconstruction of a conventional T1/T2 acquisition, you can plot `match.lowrank.T1 * 1e3` to display milliseconds. To inspect coefficient images use `omrf.xtv(images.lowrank)`. Direct temporal images are retained for conventional MRF only when `params_reco.save_direct` is enabled. `params_lr.save_uncomp` additionally expands the low-rank images into temporal frames, which increases memory demand.

Save the maps and settings using the same public function as the demo:

```python
omrf.MRF_save_recon(
    images, match, study_info, save="prompt", save_path=None,
    save_images=False, params_reco=params_reco, params_lr=params_lr,
    params_dict=params_dict,
)
```

Results are written in MAT v7.3 format. Set `save_images=True` if you also need the reconstructed image series; this can substantially increase file size. Use a new filename to avoid overwriting an existing result.

!!! tip "For reliable parameter maps"
    Inspect the acquisition metadata, coil calibration, trajectories, fingerprints and reconstructed series. Choose a grid suited to the tissue and check for maps accumulating at the LUT boundaries. Test reconstruction settings on phantom or reference data before quantitative interpretation. The general 2D pipeline does not implement full 3D MRF reconstruction.
