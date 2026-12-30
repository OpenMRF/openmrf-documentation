# Dictionary Generation (Python)

In MRF, every dictionary atom describes the expected complex signal evolution for a particular set of tissue parameters. OpenMRF obtains the encoding schedule from the actual Pulseq `.seq` file, including the RF shapes, gradients, delays and ADC events. This allows you to change the acquisition without manually deriving a new analytical signal equation.

## Define the tissue parameter grid

The function `omrf.MRF_get_LUT()` generates a lookup table (LUT). Each entry in the LUT corresponds to one dictionary atom. For example, to generate a T1/T2 dictionary with geometrically spaced relaxation times:

```python
from types import SimpleNamespace
import numpy as np
import openmrf as omrf

params_lut = SimpleNamespace()
params_lut.T1 = SimpleNamespace(range=[0.1, 3.0], factor=1.05)
params_lut.T2 = SimpleNamespace(range=[0.01, 0.3], factor=1.05)
params_lut.constraints = ["T2<T1"]
LUT = omrf.MRF_get_LUT(params_lut)
print(LUT.values.shape)
```

You can define each parameter in one of three ways:

| Definition | Example | When to use |
| --- | --- | --- |
| Explicit values | `values=[0.5, 1.0, 1.5]` | A few known tissue or phantom values. |
| Linear spacing | `range=[0.8, 1.2], step=0.05` | Uniform absolute resolution. |
| Geometric spacing | `range=[0.01, 3.0], factor=1.05` | Approximately uniform relative resolution; positive quantities only. |

Use a comparison such as `T2<T1` to remove unwanted parameter combinations. `LUT.names` identifies the columns of `LUT.values`; the individual parameter arrays are also available as `LUT.T1`, `LUT.T2`, etc. The grid is a Cartesian product, not a list of paired tissue values.

### Additional parameters

Depending on your encoding, you may also want to include one or more of the following parameters:

| Parameter | Meaning | Unit / convention |
| --- | --- | --- |
| `T1`, `T2` | Longitudinal and transverse relaxation | s |
| `T1p`, `T2p` | Rotating-frame relaxation | s |
| `T1p_adia` | Adiabatic rotating-frame relaxation | s |
| `db1` | Relative transmit RF amplitude | 1 = nominal B1 |
| `dw0` | Static off-resonance | rad/s |
| `dw0_std` | Intravoxel off-resonance distribution width (BLOCH only) | rad/s |

The default B1 scaling is 1 and the default off-resonance is 0. If not included in the LUT, `T1p` and `T2p` default to `T2`, and `T1p_adia` defaults to `T1p`. For experiments intended to estimate rotating-frame relaxation, define appropriate independent ranges rather than relying on these defaults.

For example, to account for a range of B1 scaling factors and off-resonances, add the following definitions **before** calling `MRF_get_LUT()`:

```python
params_lut.db1 = SimpleNamespace(values=[0.8, 1.0, 1.2])
params_lut.dw0 = SimpleNamespace(values=2 * np.pi * np.array([-100, 0, 100]))
```

!!! warning "Dictionary size"
    Every additional parameter multiplies the number of atoms. A grid with 100 T1, 100 T2 and 21 B1 values contains up to 210,000 atoms before constraints. Start with a coarse grid and refine it only when the sequence actually provides sensitivity to those parameters. Adding parameters alone does not make them identifiable.

## Choose a simulation method

Two independent switches select the magnetization representation and the RF treatment:

| | `STANDARD` | `NNSTM` |
| --- | --- | --- |
| `BLOCH` | Spatial isochromats, calculated slice profiles, precomputed adiabatic operators. | Isochromat-dependent finite-duration RF propagation using trained surrogates for eligible pulses. |
| `EPG` | Extended phase graphs, homogeneous excitation at the slice center and quantized z-gradient shifts. | Finite-duration RF operators predicted at the slice center and converted into the EPG representation. |

We recommend `BLOCH` / `STANDARD` as a starting point. Use EPG when its spatial assumptions are suitable; it does not resolve slice profiles or intravoxel B0 distributions. NNSTM is useful when the interplay of finite-duration RF, relaxation and B0/B1 variation is important. It requires waveform-specific trained models and is not necessarily faster than STANDARD for an individual simulation. See [NNSTM](nnstm.md).

### Run the simulation

Continuing the example above, set the path and nominal slice thickness of your actual sequence:

```python
params_dict = SimpleNamespace()
params_dict.seq_path      = "demos/simulations/250725_1421_tomgr_mrf_yun.seq"
params_dict.dz            = 5e-3
params_dict.sim_mode      = "BLOCH"
params_dict.sim_mode_pre  = "STANDARD"
params_dict.N_iso         = 512
params_dict.s_fac         = 2.0
params_dict.adc_reference = "first"
params_dict.comp_energy   = 0.9999

DICT, SEQ, SIM, PRE, params_dict = omrf.MRF_calc_DICT(params_dict, LUT)
```

| Setting | Meaning |
| --- | --- |
| `dz` | Nominal slice thickness [m]; required for the automatic spatial grid and EPG gradient scaling. |
| `N_iso` | Number of spatial isochromats (default 1000). |
| `s_fac` | Extent of the simulated slice relative to `dz` (default 2). |
| `f0` | Transmit frequency [Hz], needed to interpret RF offsets and phases specified in ppm. |
| `adc_reference` | `first` (default) or `center`, within the retained ADC interval. |
| `comp_energy` | Zero for full fingerprints, otherwise fraction of SVD energy retained (default 0.9999). |
| `n_thread` | Optional simulation thread setting; see the simulation demos. |

For Bloch simulation, the default grid spans $-s_{\mathrm{fac}}d_z/2$ to $+s_{\mathrm{fac}}d_z/2$. Increasing the number of isochromats can reduce numerical errors caused by discrete spatial sampling. Check convergence of representative fingerprints as you vary both extent and sampling density, particularly for strong gradient moments. Expert users may supply explicit `z` coordinates (and matching `x`, `y` arrays) instead.

### What happens inside `MRF_calc_DICT()`?

```mermaid
flowchart TD
    A[Pulseq file and timing metadata] --> B[MRF_read_SEQ]
    B --> C[MRF_init_SIM: event operators]
    C --> D[MRF_init_PRE: RF resources]
    D --> E{Selected core}
    E --> F[Bloch]
    E --> G[EPG]
    F --> H[Complex fingerprints]
    G --> H
    H --> I[Optional SVD compression and cache]
```

The returned `SEQ` describes the interpreted events, `SIM` contains simulation operators, `PRE` contains the RF resources and the last output contains the resolved settings. Normally you only need the first output; the remaining objects are useful for debugging and numerical comparisons.

## SVD compression

Let the full dictionary $D$ have dimensions $N_{\mathrm{ADC}}\times N_{\mathrm{atoms}}$. OpenMRF performs the SVD of its non-conjugated transpose:

$$ D^T = U\Sigma V^H. $$

Retaining the first $r$ columns of $V$ yields the temporal basis stored as `phi` ($\Phi$). The compressed atoms are stored as `(D.T @ phi).T`. The number of retained components is determined from the fraction of squared singular values retained. Low-rank reconstruction operates in this smaller temporal subspace rather than reconstructing each individual frame.

With `comp_energy > 0`, `DICT` contains `phi`, `svd` and `NPCs`; compatible compressed dictionaries are cached. For signal inspection, use `comp_energy = 0.0` to obtain a complex array with shape `[N_adc, N_atoms]`. Compression reduces the size of the stored result but does not eliminate the memory needed to generate the initial full dictionary.

## Sequence timing and physical limitations

For retrospective reconstruction, the acquisition timestamps and soft delays should describe the actual scan, not just the intended timing in the `.seq`. The [reconstruction pipeline](reconstruction.md) supplies available metadata from `study_info` when the corresponding dictionary settings are unspecified. The `adc_reference` determines which sample represents the signal in each readout; `first` is the center of the first retained ADC sample and is required for [multi-echo reconstruction](multi_echo.md).

For standalone simulation of a cropped readout, set `params_dict.adc_npad` to the same zero-based crop indices used in reconstruction. One index specifies the start; two indices specify `[start, exclusive_stop]`. Omit this setting to retain all ADC samples. The reconstruction pipeline normally fills the crop setting from the sequence backup.

The current single-pool Bloch and EPG models do not implement Bloch-McConnell exchange or EPG-X. Slice-selective adiabatic RF, ADC frequency offsets and ADC phase-shape modulation are not supported by the dictionary parser/simulator. EPG does not implement general x/y-gradient dephasing or state truncation. For RF resources in STANDARD mode, check that your T1/T2 pairs fall inside the adiabatic STM table domain, and do not expect an approximate RF model to capture every coupled B0/B1 effect.

!!! tip "Compare before you scale up"
    The scripts `demo_compare_BLOCH_EPG.py` and `demo_compare_BLOCH_EPG_STANDARD_NNSTM.py` in [`demos/simulations/`](https://github.com/OpenMRF/openmrf-core-python/tree/main/demos/simulations) illustrate comparisons with selected tissue states. Use a small grid and examine the actual complex fingerprints before calculating a large dictionary.
