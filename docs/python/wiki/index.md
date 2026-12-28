# Wiki (Python)

In this Wiki, you'll find more detailed information on specific topics that you may encounter when working with OpenMRF. If you're new to the framework, we recommend reading the [Quickstart guide](../quickstart.md) and [Build-Your-Sequence Tutorial](../tutorial.md) first.

## Sequence design and acquisition

| Topic | What you'll find |
| --- | --- |
| [Cardiac Triggering](cardiac_triggering.md) | Segment timing, soft delays and actual cardiac recovery times. |
| [Hardware Specifications](hardware.md) | Scanner profiles, local settings and timing checks. |
| [Preparation Modules](preparation_modules.md) | RF preparations for contrast encoding. |
| [Readout Modules](readout_modules.md) | Cartesian and non-Cartesian spatial encoding. |
| [Trajectory Calibration](trajectory.md) | Measuring and using actual k-space trajectories. |
| [Single Parameter Mapping](single_parameter_mapping.md) | Conventional relaxation and B0/B1 mapping tools. |

## Signal modeling

| Topic | What you'll find |
| --- | --- |
| [Dictionary Generation](dictionary_generation.md) | Parameter grids, Bloch/EPG simulation and compression. |
| [NNSTM](nnstm.md) | Neural surrogates for finite-duration RF propagation. |
| [Pre-Simulation Library](pre_simulation_library.md) | Reusing cached RF resources and dictionaries. |

## Raw data and reconstruction

| Topic | What you'll find |
| --- | --- |
| [Raw-Data Import](rawdata.md) | Scanner data formats, sequence backups and metadata. |
| [Noise Prewhitening](noise_prewhitening.md) | Noise prescans and receive-channel covariance. |
| [MRF Reconstruction](reconstruction.md) | Direct, SVD and iterative low-rank reconstruction. |
| [Multi-Echo Reconstruction](multi_echo.md) | Rosette echoes, water/fat separation and quantitative maps. |

!!! tip
    For a practical problem with your installation, sequence or reconstruction, see [Troubleshooting](../troubleshoot.md). For exact parameter defaults and executable examples, the [Python source repository](https://github.com/OpenMRF/openmrf-core-python) is the authoritative reference.
