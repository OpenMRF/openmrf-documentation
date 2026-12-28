# Python Documentation

Welcome to the Python documentation of OpenMRF! The Python implementation is built upon [PyPulseq](https://github.com/imr-framework/pypulseq) ([doi:10.21105/joss.01725](https://doi.org/10.21105/joss.01725)) and provides an integrated workflow for flexible MRI sequence generation, automated dictionary simulation, and low-rank image reconstruction.

<div class="center-buttons button-grid" markdown="1">

[:rocket: Quickstart Guide](quickstart.md){ .md-button }

[:material-code-tags: Build-Your-Sequence Tutorial](tutorial.md){ .md-button }

[:material-book-open-variant: Wiki](wiki/index.md){ .md-button }

[:material-wrench: Troubleshooting](troubleshoot.md){ .md-button }

</div>

<div class="center-buttons" markdown="1">

[:fontawesome-brands-github: Python GitHub](https://github.com/OpenMRF/openmrf-core-python){ .md-button target="_blank" rel="noopener" }

</div>

## New to OpenMRF?

We strongly recommend starting with the [Quickstart guide](quickstart.md). It takes you from installation to your first sequence and dictionary, and explains how to reconstruct acquired data. Once you're familiar with the basic workflow, the [Build-Your-Sequence Tutorial](tutorial.md) shows how to adapt an IR-FISP or cardiac MRF experiment to your own needs. The [Wiki](wiki/index.md) provides more detailed information on individual modules and reconstruction settings.

!!! info "Scope of the Python implementation"
    OpenMRF supports preparation and readout modules for 2D and 3D sequence design, as well as a dedicated 2D MRF reconstruction pipeline. The presence of a 3D sequence or a preparation module does not imply that a corresponding quantitative reconstruction or signal model is available. See the [dictionary](wiki/dictionary_generation.md) and [reconstruction](wiki/reconstruction.md) pages for details.

## Codebase overview

The main [`openmrf-core-python`](https://github.com/OpenMRF/openmrf-core-python) repository is organized as follows:

| Folder | Contents |
| --- | --- |
| `demos/` | Executable examples for sequence generation, simulation, reconstruction and individual modules. Start here when adapting an experiment. |
| `openmrf/` | Core package: sequence tools, preparations, readouts, raw-data import, Bloch/EPG simulation, NNSTM and reconstruction. |
| `specifications/` | Scanner hardware definitions and local user settings. |
| `pre_sim_library/` | Reusable waveform definitions, RF simulation resources, trained models and compressed dictionaries. |
| `install/` | Installation scripts and environment specifications. |
| `tests/` | Automated software tests. |

Most functions required for an experiment are accessible through the public package interface:

```python
import openmrf as omrf
```

You generally don't need to modify the core package to change an MRF experiment. Copy a suitable demo, adjust its parameters and keep the original sequence and backup alongside your data.

The MRF-specific entry points in `openmrf/cwru/` are governed by a separate **End User License Agreement (EULA)** provided by Case Western Reserve University. See the license information in the repository. Bundled third-party components retain their respective licenses.

## System requirements

- Python 3.13, installed through the supplied Conda installer.
- Linux, WSL2 or native Windows. We recommend Linux/WSL2 for the complete GPU-accelerated reconstruction workflow.
- Sufficient RAM and disk space for dictionaries, raw data, and reconstruction results. Requirements depend on the protocol and parameter grid.
- An NVIDIA GPU and compatible driver are recommended for CUDA acceleration; CPU execution is also possible. Native Windows has limitations for JAX-based reconstruction.

See the [installation instructions](quickstart.md#1-install-openmrf) for the available profiles and how to check your setup.
