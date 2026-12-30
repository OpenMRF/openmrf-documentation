# Troubleshooting (Python)

On this page, you'll find quick fixes for common problems you may encounter. Start by identifying whether the issue occurs during installation, sequence generation, data import, dictionary simulation or reconstruction.

!!! tip "Your feedback matters!"
    Ran into an issue that's not listed here? Please let us know via the [Python repository](https://github.com/OpenMRF/openmrf-core-python). Include your operating system, OpenMRF revision, the command you ran, and the complete error message. Remove personal information and local paths from logs before sharing, and don't attach patient data.

## Installation and GPU support

### OpenMRF cannot be imported

Check that your IDE and terminal use the same Conda environment. From the repository root:

```bash
conda activate openmrf
python -c "import sys; print(sys.executable); print(sys.version)"
python -m openmrf.check
```

OpenMRF requires Python 3.13. The capability check distinguishes core failures from missing optional features. If the environment has become inconsistent, the supplied installer can rebuild it from the pinned environment definitions:

```bash
python install/install.py --profile cpu --recreate
```

Run the installer outside the target environment. Use `--profile cuda` instead if you previously selected the CUDA profile on Linux/WSL2. `--recreate` deletes and rebuilds the named Conda environment; preserve any additional packages or settings you need. `--dry-run` prints the planned commands without performing the installation.

### Native Windows: jax-finufft

If `ModuleNotFoundError` names `jax_finufft` during MRF reconstruction, the core installation may be fine, but the optional JAX NUFFT backend is missing. All modes of the current 2D MRF pipeline need it for shared coil calibration, not just iterative reconstruction.

Native Windows requires a local source build. Install Visual Studio Build Tools with the C++ workload and CMake, then run the installer preflight from the repository root:

```powershell
python install/windows/preflight.py
```

Resolve the reported blockers. To create or rebuild the CPU environment with the backend enabled:

```powershell
python install/install.py --profile cpu --with-jaxnufft
```

Add `--recreate` if the target environment already exists and should be rebuilt. For compiler errors and additional build constraints, consult the [Windows build guide](https://github.com/OpenMRF/openmrf-core-python/tree/main/install/windows). Linux/WSL2 avoids this local build requirement.

### JAX or PyTorch does not see a GPU

CUDA JAX is supported on Linux/WSL2, not on native Windows. GPU availability in one library doesn't imply availability in another. Check the NVIDIA driver and the active environment:

```bash
nvidia-smi
python -m openmrf.check
python -c "import jax; print(jax.devices())"
python -c "import torch; print(torch.cuda.is_available())"
```

The check reports the PyTorch, JAX, JAX NUFFT and CuPy capabilities separately. NNSTM uses PyTorch; the iterative MRF pipeline uses JAX, and the GPU density-compensation path requires CuPy and cuFINUFFT. Follow the [installation profiles](quickstart.md#1-install-openmrf) instead of installing arbitrary CUDA packages over the pinned environment.

When requesting support for an installation failure, you can reproduce the relevant installer command with `--log-file install.log` and share the sanitized log.

## Sequence generation

### Scanner definition or workspace not found

Check that the scanner name exactly matches the stem of a CSV in `specifications/scanner_specs/`. If you've moved your workspace, update the `path` entry in `specifications/user_specs/pulseq_user_definitions.csv`. See [Hardware Specifications](wiki/hardware.md).

### No sequence file was created

Check `flag_backup`: `0` only creates the sequence in memory, `1` enables the backup, and `2` also creates the export copy. If the console reports a duplicate Pulseq identifier, run the script again in the next minute. Check the workspace path and file permissions if saving fails.

### Requested TR cannot be realized or timing check fails

Inspect the realized TR after readout initialization and run with `flag_report = 1`. Consider the RF duration, gradient rephasing/spoiling and readout duration, and adjust the requested timing or geometry within verified hardware limits. Never raise scanner limits merely to suppress a timing error. A timing report is not a scanner safety certificate.

## Data import and dictionary simulation

### File dialog does not open

On a headless Linux machine, graphical dialogs may not be available. Supply explicit paths to `read_meas()` and `TRAJ_recon()` and disable manual ROI selection where appropriate. Ensure the local user configuration is present for sequence generation. Use a valid explicit output path and `save=True` for non-interactive result saving. See [Raw-Data Import](wiki/rawdata.md).

### Sequence backup cannot be found

Make sure the exported sequence and matching workspace backup are accessible. Check that the scanner protocol identifiers have been preserved and that you are using the correct reader. Where the reader permits it, supply `path_backup` explicitly; if necessary, set `params_dict.seq_path` to the actual `.seq`. Avoid using a backup from a different sequence just because it has the same number of frames.

### Dictionary simulation rejects a parameter or an RF event

Start with `BLOCH` / `STANDARD` and a small T1/T2 grid. Check units, positive relaxation times and LUT constraints. In particular, off-resonance in the LUT (`dw0`) is in rad/s, not Hz. The adiabatic STM table and NNSTM training domain must cover your tissue grid. Some events and physical models are not supported; see [Dictionary Generation](wiki/dictionary_generation.md#sequence-timing-and-physical-limitations) and [NNSTM](wiki/nnstm.md).

### The first simulation is very slow

RF resource generation, JIT compilation and (for NNSTM) training can take time on the first run. Subsequent runs reuse compatible cached resources. Start with a few atoms, check the selected simulation and training modes, and examine the [pre-simulation library](wiki/pre_simulation_library.md) before assuming the process is stuck.

## Reconstruction and mapping

### Out of memory

A fine multidimensional LUT, many temporal frames, many coils or multiple echoes can make a reconstruction expensive. Try a coarser physically meaningful parameter grid first. Disable unused reconstruction modes, avoid retaining expanded temporal images, and use appropriate coil compression. For low-rank reconstruction, check the retained dictionary rank, reconstruction grid oversampling and optional zero filling. Only reduce the model complexity after testing its effect on quantitative results.

### Trajectory mismatch or unexpected map values

Check that the acquired frames, ADC sample count, sequence and trajectory correspond to each other. A rejected measured-trajectory hash means the demo falls back to the nominal trajectory; verify that this is appropriate. For triggered data, ensure actual timing metadata are used. If a map accumulates at the edges of the LUT, check the signal model and parameter range rather than simply expanding the grid.

### Rosette echo detection fails

Enable `params_reco.plot_echoes = True` and inspect the trajectory. The multi-echo pipeline requires at least three complete echoes and consistent ADC dwell and reference timing. Confirm that the dictionary uses `adc_reference = "first"` and that the raw data and trajectory have matching ADC padding. See [Multi-Echo Reconstruction](wiki/multi_echo.md).
