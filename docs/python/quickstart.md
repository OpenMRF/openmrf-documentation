# Quickstart Guide (Python)

In this guide, we'll install OpenMRF, compile a first sequence, simulate a small dictionary and explain how to reconstruct data acquired on the scanner. You can complete the first four steps without access to an MRI scanner.

## 1. Install OpenMRF

Install [Miniforge](https://github.com/conda-forge/miniforge) or another Conda distribution and Git. Clone the [Python repository](https://github.com/OpenMRF/openmrf-core-python) and open a Conda terminal in the repository root:

```bash
git clone https://github.com/OpenMRF/openmrf-core-python.git
cd openmrf-core-python
```

Choose one of the following installation profiles. Run the installer from a Conda-enabled terminal outside any existing OpenMRF environment. It creates an environment with Python 3.13 and installs the package and dependencies.

=== "Linux / WSL2 (CUDA)"

    Recommended if you have a compatible NVIDIA GPU. For WSL2, install the NVIDIA driver on the Windows host and run the following command inside your Linux distribution.

    ```bash
    python install/install.py --profile cuda
    ```

=== "Linux / WSL2 (CPU)"

    ```bash
    python install/install.py --profile cpu
    ```

=== "Native Windows"

    ```powershell
    python install/install.py --profile cpu
    ```

    This profile supports sequence design and simulation. The 2D MRF reconstruction pipeline requires `jax-finufft`, including its non-iterative modes. To enable it, install the CPU profile with `--with-jaxnufft`; this requires a local C++ toolchain and CMake. See [Troubleshooting](troubleshoot.md#native-windows-jax-finufft).

Activate the newly created environment and check which capabilities are available:

```bash
conda activate openmrf
python -m openmrf.check
```

!!! tip "Using an IDE?"
    In VS Code or your preferred IDE, select the Python interpreter from the `openmrf` Conda environment. Keep the repository as your working directory when following this guide. A missing optional GPU or NUFFT capability is not necessarily a failed installation.

For detailed platform-specific installation options, refer to the [installation guide in the repository](https://github.com/OpenMRF/openmrf-core-python/tree/main/install).

## 2. Configure OpenMRF

On the first call to `omrf.pulseq_init()`, you will be asked for your username, lab, a local workspace directory and your default scanner. These settings are stored in `specifications/user_specs/pulseq_user_definitions.csv`. If a graphical interface isn't available, the setup uses terminal prompts.

Choose a writable workspace directory with enough space for your sequences and backups. Scanner definitions are stored in `specifications/scanner_specs/`. The selected definition controls hardware limits and event timing; an explicit scanner selection in a demo overrides your default.

!!! warning "Scanner settings"
    The scanner in a demo is just an example. Before acquiring data, select the verified definition for your actual MRI system. See [Hardware Specifications](wiki/hardware.md).

## 3. Compile a test sequence

Start with a simple Cartesian gradient echo sequence. From the repository root, run:

```bash
python demos/sequences/basic_sequences/pulseq_gre.py
```

This opens a plot of the sequence. To generate your first MRF sequence, run:

```bash
python demos/sequences/fingerprinting/pulseq_mrf.py
```

The second script creates an inversion-prepared MRF sequence with spiral readouts. You can inspect the sequence and adjust its field of view, flip-angle train or trajectory. We'll explain the script in the [tutorial](tutorial.md).

At the top of the sequence script, you will find the following flags:

| Flag | Setting | Effect |
| --- | --- | --- |
| `flag_backup` | `0`, `1`, `2` | No export; write sequence and backup; additionally copy the `.seq` to `Seq_Export`. |
| `flag_report` | `0`, `1`, `2` | No report; timing check; additional sequence test report. |
| `flag_pns` | `0`, `1` | Disable or enable peripheral nerve stimulation simulation (requires the appropriate hardware file). |

Set `flag_backup = 1` or `2` to actually write the sequence, and `flag_report = 1` or `2` to check timing. With the default `flag_backup = 0`, no study backup is created. `flag_backup = 2` does not transfer the sequence to the scanner.

The workspace directory now contains a structure similar to this:

```text
Pulseq_Workspace/
    username/
        YYMMDD/
            YYMMDD_HHMM/
                YYMMDD_HHMM_username_seqname.seq
                backup_YYMMDD_HHMM_username_seqname.py
                backup_YYMMDD_HHMM_workspace.mat
                openmrf.tar
                md5_....txt
Seq_Export/
    username/
        YYMMDD_HHMM_username_seqname.seq
```

The backup contains the settings needed to reconstruct the experiment. Keep it together with the original `.seq` file. Check the console for backup-writing warnings before proceeding.

!!! warning "Timestamps"
    The study identifiers use minute resolution. If a backup with the same identifier already exists, the export is stopped to avoid ambiguity. Wait until the next minute before creating another sequence.

## 4. Simulate your first dictionary

You don't need to acquire data to see whether a sequence produces different signal evolutions for different tissues. For this example, we'll use the IR-FISP sequence included in `demos/simulations/`. Alternatively, use the path and nominal slice thickness of the sequence you exported in Step 3.

```python
from types import SimpleNamespace
import numpy as np
import matplotlib.pyplot as plt
import openmrf as omrf

params_lut = SimpleNamespace()
params_lut.T1 = SimpleNamespace(values=[0.8, 1.6])
params_lut.T2 = SimpleNamespace(values=[0.04, 0.06])
params_lut.constraints = ["T2<T1"]
LUT = omrf.MRF_get_LUT(params_lut)

params_dict = SimpleNamespace()
params_dict.seq_path = "demos/simulations/250725_1421_tomgr_mrf_yun.seq"
params_dict.dz = 5e-3
params_dict.sim_mode = "BLOCH"
params_dict.sim_mode_pre = "STANDARD"
params_dict.N_iso = 256
params_dict.comp_energy = 0.0
# Small adiabatic STM grid containing the four selected tissue pairs.
params_dict.pre_sim_ranges = SimpleNamespace(
    STM=SimpleNamespace(T1=(0.8, 1.6, 2.0), T2=(0.04, 0.06, 1.5))
)

M, SEQ, SIM, PRE, params_dict = omrf.MRF_calc_DICT(params_dict, LUT)

plt.plot(np.arange(1, M.shape[0] + 1), np.abs(M))
plt.xlabel("ADC index")
plt.ylabel("Signal magnitude")
plt.legend([f"T1={t1:g} s, T2={t2:g} s" for t1, t2 in zip(LUT.T1, LUT.T2)])
plt.show()
```

This generates four complex fingerprints (one for every T1/T2 combination). `comp_energy = 0.0` returns the full signal instead of an SVD-compressed dictionary. The first call may take longer because RF pre-simulations are generated when required. This small grid (including the adiabatic STM range) is for inspecting these four signals, not quantitative matching. Remove the custom `pre_sim_ranges` setting or expand its domain when changing the tissue grid. For sequences containing frequency offsets in ppm, also specify `params_dict.f0` in Hz using the actual transmit frequency.

For selecting relaxation ranges, simulation modes, and spatial sampling, see [Dictionary Generation](wiki/dictionary_generation.md).

## 5. Acquire data on the scanner

Export your `.seq` and follow the installation and acquisition instructions of the Pulseq interpreter available for your scanner. Preserve the protocol identifier and export the original raw data, not only reconstructed DICOM images. Also keep the generated workspace backup accessible to the reconstruction computer.

!!! warning "Before scanning"
    Timing checks and PNS estimates are not a complete MRI safety assessment. Validate RF power/SAR, gradients, stimulation limits, interpreter compatibility and sequence behavior on your system with the responsible MRI personnel. Test new sequences on an appropriate phantom under local procedures before considering human measurements.

A [trajectory calibration scan](wiki/trajectory.md) is recommended when measured and nominal non-Cartesian trajectories differ substantially.

## 6. Reconstruct your data

Open `demos/reconstructions/demo_recon_mrf_2D.py`. Start with a conventional 2D spiral dataset. The script loads the raw data, resolves the sequence backup, creates the dictionary and reconstructs parameter maps.

Set the study paths at the top of `main()`:

```python
path_raw_mrf  = None  # select your raw data in a file dialog
path_raw_traj = 0     # use nominal trajectory for this first test
multi_echo    = False
```

For Siemens `.dat` or ISMRMRD `.h5`, the reader selects the format automatically. For a vendor-specific `.mat` export, edit the `omrf.read_meas()` call to specify the vendor and, if necessary, the backup path. See [Raw-Data Import](wiki/rawdata.md).

The demo defaults to iterative low-rank reconstruction. All MRF reconstruction modes require `jax-finufft` in this version. If it is unavailable, install the appropriate profile before proceeding. On a CPU system with that backend installed, you can start with SVD matching on a small dataset:

```python
params_reco.direct_matching = False
params_reco.svd_matching    = True
params_reco.lowrank         = False
params_reco.gpu_rovir       = False
params_reco.gpu_coil_comp   = False
params_reco.gpu_espirit     = False
params_reco.gpu_matching    = False
params_reco.dcf_device      = "cpu"
```

Make these changes after the corresponding settings in the demo, or replace their existing values. SVD matching still needs a dictionary, and a fine grid can be expensive. In `params_lut`, adjust the T1/T2 range and spacing to the tissue or phantom you are studying.

Run the modified script from your IDE or the repository root:

```bash
python demos/reconstructions/demo_recon_mrf_2D.py
```

After reconstruction, the demo displays parameter maps and offers to save the results. Map values for relaxation times are in seconds. Inspect the maps and the reconstructed series before interpreting them quantitatively.

!!! tip "Where to go next?"
    See the [reconstruction guide](wiki/reconstruction.md) for mode selection, coil calibration and regularization, and [Multi-Echo Reconstruction](wiki/multi_echo.md) for rosette data. If a step fails, have a look at [Troubleshooting](troubleshoot.md).
