# MATLAB Documentation

Welcome to the MATLAB documentation of OpenMRF! The MATLAB implementation is built upon the MATLAB version of Pulseq by Kelvin J. Layton and Maxim Zaitsev ([doi:10.1002/mrm.26235](https://doi.org/10.1002/mrm.26235)).

<div class="center-buttons button-grid" markdown="1">

[:rocket: Quickstart Guide](quickstart.md){ .md-button }

[:material-code-tags: Build-Your-Sequence Tutorial](tutorial.md){ .md-button }

[:material-book-open-variant: Wiki](wiki/index.md){ .md-button }

[:material-wrench: Troubleshooting](troubleshoot.md){ .md-button }

</div>

## New to OpenMRF?
We strongly recommend getting started by reading the [Quickstart guide](quickstart.md) carefully. A tutorial on how to create a custom MRF sequence can be found [here](tutorial.md). For more detailed information on specific topics, refer to the [wiki](wiki/index.md).

## Codebase overview
The main [`openmrf-core-matlab`](https://github.com/OpenMRF/openmrf-core-matlab) repository contains the following subfolders: 

- `include_cwru/`: Contains MRF-specific source code governed by a separate **End User License Agreement (EULA)** provided by Case Western Reserve University.

- `include_miitt/`: Contains the low-rank reconstruction code provided by the MIITT group and Jeffrey Fessler's [MIRT toolbox](https://web.eecs.umich.edu/~fessler/code/). Includes an installation script. **Do not** add this folder manually to your MATLAB path; use the `install_OpenMRF.m` script.

- `include_misc/`: Miscellaneous utilities and helper functions.

- `include_pre_sim_library/`: Library containing stored pre-simulated slice profiles, adiabatic efficiencies and compressed dictionaries.

- `include_pulseq_master/`: Copy of the official Pulseq repository ([GitHub link](https://github.com/pulseq/pulseq), v1.5.1, 09.03.2026).

- `include_pulseq_toolbox/`: Contains standard imaging readouts (cartesian, radial, spiral, rosette) combined with various preparation modules (inversion recovery, saturation, MLEV-T2, spin-lock, adiabatic spin-lock, CEST). Also includes simulation tools which can be used for dictionary generation.

- `main_sequences/`: Example Pulseq sequences and reconstruction scripts.

- `user_specifications/`: User specific definitions (automatically generated via `install_OpenMRF.m`) and MRI system specifications (create a `.csv` file for your system's gradient limits and timings).

## System Requirements
- **MATLAB** tested with R2024b and R2025a on Win11 and Ubuntu 22.04.
