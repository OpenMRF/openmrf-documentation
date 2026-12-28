# Build-Your-Sequence Tutorial (Python)

A central feature of MRF is the great flexibility in sequence design. We encourage you to start with an existing sequence, then modify the preparation, flip-angle pattern and readout to suit your experiment. The dictionary simulator interprets the compiled Pulseq file, so many changes do not require changes to the reconstruction code. However, the simulator must support the physical events used in the sequence (see [Dictionary Generation](wiki/dictionary_generation.md)).

In this tutorial, we'll walk through two examples in [`demos/sequences/fingerprinting/`](https://github.com/OpenMRF/openmrf-core-python/tree/main/demos/sequences/fingerprinting): `pulseq_mrf.py` and `pulseq_cmrf_template.py`. Keep a copy of the original script and work on a modified version. The code snippets below refer to sections of those scripts, rather than forming two new standalone scripts.

## How sequence scripts are organized

Most demos follow the same pattern:

```mermaid
flowchart TD
    A[Initialize Pulseq and scanner] --> B[Define field of view]
    B --> C[Set contrast encoding and readout parameters]
    C --> D[Initialize preparation and readout objects]
    D --> E[Add events to sequence]
    E --> F[Inspect, check and export]
```

OpenMRF uses Python's `SimpleNamespace` to group related parameters. For example, `FOV.dz` contains the nominal slice thickness and `SPI.geo.design` selects the trajectory. The `*_init()` functions compute the RF, gradient and timing objects; `*_add()` functions insert these objects into the sequence. Retain the returned objects, as counters and module settings may be updated.

!!! info "Units and indexing"
    Times are in seconds, distances in meters and flip angles in radians unless a parameter specifies otherwise. RF amplitudes and frequencies in sequence modules are commonly expressed in Hz. The dictionary simulator uses angular off-resonance in rad/s. Python array indices start at zero; some module counters (e.g. acquisition line labels) intentionally start at one. Use the loops in the demos as a guide.

## IR-FISP MRF type sequences: `pulseq_mrf.py`

The IR-FISP approach[^1] uses an inversion followed by a train of excitations with variable flip angles and repetition times. A non-Cartesian trajectory enables rapid, highly undersampled acquisition of the transient signal.

### 1. Initialize the sequence and select a scanner

```python
from types import SimpleNamespace
import numpy as np
import openmrf as omrf

seq_name       = "mrf_"
pulseq_scanner = "Siemens_Vida_3T_MIITT"
flag_backup    = 0
flag_report    = 1
flag_pns       = 0
seq, system, pulseq = omrf.pulseq_init(seq_name, pulseq_scanner, flag_backup, flag_report, flag_pns)
```

Change the scanner profile to your system. While prototyping, use `flag_backup = 0`; enable it when you want to save the sequence and its metadata. See the [Quickstart](quickstart.md#3-compile-a-test-sequence) for the other flags.

### 2. Field of view geometry

```python
FOV          = SimpleNamespace()
FOV.Nxy      = 256
FOV.Nz       = 1
FOV.fov_xy   = 256e-3
FOV.dz       = 5e-3
FOV.z_offset = 0
FOV.fov_z    = FOV.dz
FOV          = omrf.FOV_init(FOV)
```

The example specifies a single 5 mm slice and a nominal in-plane resolution of 1 mm. Increasing the matrix size without changing the FOV increases the required k-space extent. Regenerate the trajectory and check its duration and hardware limits after changing the geometry.

### 3. Set flip angles and repetition times

The default pattern is based on the IR-FISP example:

```python
MRF                   = SimpleNamespace()
MRF.pattern           = "yun"
MRF.FAs, MRF.TRs      = omrf.MRF_get_FAs_TRs(MRF.pattern, 1)
MRF.FAs[MRF.FAs == 0] = 1e-6
MRF.NR                = len(MRF.FAs)
pulseq.seq_name       = pulseq.seq_name + MRF.pattern
```

To design a custom pattern, replace this section with, for example:

```python
MRF             = SimpleNamespace()
MRF.pattern     = "sin_70"
MRF.FAs         = omrf.MRF_calc_FAs_sin(np.array([[10, 30, 200], [1, 70, 200], [10, 10, 100]])) * np.pi / 180
MRF.NR          = len(MRF.FAs)
MRF.TRs         = 14e-3 * np.ones(MRF.NR)
pulseq.seq_name = pulseq.seq_name + MRF.pattern
```

Each row of the input array describes the flip-angle range and number of repetitions of a sinusoidal section. Alternatively, supply your own equally sized arrays for `MRF.FAs` and `MRF.TRs`. Avoid exact zero flip angles in these excitation trains, as in the original demo.

### 4. Set the readout parameters

```python
SPI                = SimpleNamespace()
SPI.mode_2D_3D     = "2D"
SPI.adcBW          = 400e3
SPI.NR             = MRF.NR
SPI.mrf_import     = SimpleNamespace()
SPI.mrf_import.TRs = MRF.TRs
SPI.mrf_import.FAs = MRF.FAs

SPI.exc_mode      = "sinc"
SPI.exc_shape     = "ex"
SPI.exc_time      = 2e-3
SPI.exc_tbw       = 6
SPI.exc_fa_mode   = "import"
SPI.reph_duration = 1e-3
```

The readout imports the MRF timing and flip-angle train. Slice selectivity is controlled by the RF duration and time-bandwidth product together with the FOV. The demo also defines gradient and RF spoiling: retain those settings for your first experiments.

The k-space geometry is defined separately:

```python
SPI.geo               = SimpleNamespace()
SPI.geo.design        = "spiral"
SPI.geo.design_fun    = "hargreaves"
SPI.geo.N_interleaves = 24
SPI.geo.FOV_coeff     = np.array([1, -0.5])
SPI.geo.Ns            = int(1e5)
SPI.geo.ds            = 1e-3
SPI.geo.flag_rv       = 0

SPI.proj      = SimpleNamespace()
SPI.proj.mode = "RoundGoldenAngle"
SPI.proj.Nid  = 48
```

`SPI.geo` specifies the base readout; `SPI.proj` describes how it is rotated across repetitions. The `lim_*` parameters in the demo scale scanner gradient and slew limits for the individual parts of the sequence. Keep these definitions in place.

After setting all readout parameters, initialize the readout:

```python
SPI, ktraj_ref = omrf.SPI_init(SPI, FOV, system, 1)
MRF.TRs = SPI.TR
```

!!! warning "TR limitations"
    The requested TR is not necessarily the realized TR. The readout initialization determines feasible timings from the sequence objects. Inspect `SPI.TR` and the timing report instead of assuming that all requested values were achieved.

See [Readout Modules](wiki/readout_modules.md) for other sampling patterns and trajectory design options.

### 5. Define the inversion and noise prescans

The inversion module is initialized separately. The demo uses a hyperbolic secant RF pulse and crusher gradients:

```python
INV                        = SimpleNamespace()
INV.inv_rec_time           = 10e-3
INV.params_rf              = SimpleNamespace()
INV.params_rf.type         = "HYPSECH"
INV.params_rf.duration     = 10e-3
INV.params_rf.beta         = 700
INV.params_rf.mu           = 4.9
INV.params_crush           = SimpleNamespace()
INV.params_crush.nTwists_x = 4
INV.params_crush.nTwists_y = 4
INV.params_crush.nTwists_z = 11.6
INV                        = omrf.INV_init(INV, FOV, system)

SPI.Nnoise = 16
seq, SPI = omrf.SPI_add_prescans(seq, SPI, system)
```

`INV.inv_rec_time` specifies the recovery setting of the inversion module, not the duration of its RF pulse. The noise prescans are used for [noise prewhitening](wiki/noise_prewhitening.md).

### 6. Assemble and export the sequence

Now insert the prepared blocks. The actual encoding order is defined here:

```python
loop_rf_inc = 0
loop_lin    = 1
flag_UI     = getattr(pulseq, "flag_UI", 0)

seq.add_trid("inversion")
seq, INV = omrf.INV_add(seq, INV)

for loop_NR in range(SPI.NR):
    seq, SPI, loop_rf_inc, loop_lin = omrf.SPI_add(seq, SPI, loop_NR=loop_NR, loop_rf_inc=loop_rf_inc, loop_kz=0, flag_UI=flag_UI, flag_rot=1, loop_lin=loop_lin)

seq.plot()
PULSEQ = omrf.pulseq_exit(locals(), __file__)
```

`pulseq_exit()` uses the script's local variables to assemble the backup. Keep the module names (`FOV`, `SPI`, etc.) used by the demo and retain this call at the end of the sequence script. If you have enabled backups, the original `.seq` and its workspace are saved together.

!!! tip "Before your first acquisition"
    Run a timing report and simulate a small dictionary as described in the [Quickstart](quickstart.md#4-simulate-your-first-dictionary). Plot the flip-angle train, the realized TRs and several fingerprints when changing the encoding. Perform the necessary scanner-specific safety checks before acquiring data.

## Cardiac MRF type sequences: `pulseq_cmrf_template.py`

Cardiac MRF divides the acquisition into segments that can be synchronized to the cardiac cycle. Contrast preparations and the recovery between segments contribute to the signal encoding. The supplied template demonstrates the mechanics of combining several preparation types; its specific encoding list is not intended as an optimized experimental protocol.

### 1. Define contrast encoding

Each element of `MRF.enc_list` specifies the preparation for one segment. Here is a shortened example to illustrate the idea:

```python
MRF = SimpleNamespace()
MRF.enc_list = ["Inversion", "No_Prep", "T2", "T2"]
MRF.n_segm = len(MRF.enc_list)
```

For this list, provide one inversion recovery setting and two T2 preparation times when initializing `INV` and `T2`. The actual demo contains more preparation variants. Supported names include `Inversion`, `Saturation`, `T2`, `SL`, `MLEV`, `ADIASL` and `No_Prep`. Fat saturation can be configured separately.

### 2. Define acquisition windows

```python
MRF.nr     = 48
MRF.NR     = MRF.n_segm * MRF.nr
MRF.TRs    = np.zeros(MRF.NR)
MRF.FA_min = 4 * np.pi / 180
MRF.FA_max = 15 * np.pi / 180
MRF.FAs    = omrf.MRF_calc_FAs_sin_rand(MRF.FA_min, MRF.FA_max, MRF.nr, MRF.n_segm)
```

`MRF.nr` is the number of readouts per segment, whereas `MRF.NR` is the total. The initial zero TR values request minimum feasible timing in the readout initialization. Use `SPI.nr = MRF.nr` and import the complete FA/TR arrays as in the demo. Check the duration of the resulting acquisition window against your intended cardiac phase.

### 3. Choose the segment timing

=== "ECG-triggered"

    ```python
    MRF.mode_seg = "trigger"
    ```

    This inserts an input trigger and a soft delay to synchronize acquisition windows.

=== "Constant duration"

    ```python
    MRF.mode_seg     = "constant"
    MRF.seg_duration = 1.0
    ```

    Sets a target segment duration in seconds, including preparation and readout. Useful for phantom experiments without triggering.

=== "Variable recovery"

    ```python
    MRF.mode_seg  = "variable"
    MRF.rec_times = np.full(MRF.n_segm, 0.5)
    ```

    Specifies individual delays before the preparations. These are recovery delays, not total segment durations.

More details on soft delays and the reconstruction of triggered data can be found in [Cardiac Triggering](wiki/cardiac_triggering.md).

### 4. Initialize the contrast preparations

The cardiac template uses the same initialization concept as IR-FISP, but allows a vector of settings for each preparation type. For example, its T2 block defines:

```python
T2.prep_times = np.array([40, 80]) * 1e-3
```

This is the requested T2 preparation time array; the actual module duration includes the RF and crusher events as defined by `T2_init()`. Keep the RF and crusher settings of the template initially. For the shortened encoding example above, also reduce `INV.inv_rec_time` to one value and disable or omit unused preparations as appropriate.

See [Preparation Modules](wiki/preparation_modules.md) for the meaning of the RF and timing parameters, including spin-lock and MLEV preparations.

### 5. Validate and assemble the segments

The following is the corresponding section from the full template (all referenced preparation objects must already have been initialized):

```python
MRF = omrf.MRF_check_enc_list(MRF, SAT=SAT, INV=INV, T2=T2, SL=SL, MLEV=MLEV)
MRF, TRIG_IN = omrf.MRF_adjust_segment_delays(MRF, SPI, system, SAT=SAT, INV=INV, T2=T2, SL=SL, MLEV=MLEV, FAT=FAT)

SPI.Nnoise = 16
seq, SPI = omrf.SPI_add_prescans(seq, SPI, system)

flag_UI = getattr(pulseq, "flag_UI", 0)
seq, MRF, SPI, loop_rf_inc, loop_lin = omrf.MRF_add_segments(seq, MRF, SPI, system, TRIG_IN=TRIG_IN, SAT=SAT, INV=INV, T2=T2, SL=SL, MLEV=MLEV, FAT=FAT, flag_UI=flag_UI)
```

`MRF_check_enc_list()` checks that the number of occurrences of each preparation agrees with the number of initialized variants. `MRF_adjust_segment_delays()` accounts for different preparation and readout durations. Finally, `MRF_add_segments()` inserts the events in the specified order. Plot and export as for the IR-FISP example.

## Where to go next?

Once your sequence is ready, use the [dictionary simulator](wiki/dictionary_generation.md) to investigate tissue sensitivities. The reconstruction demo uses the compiled sequence and acquisition metadata rather than a hard-coded IR-FISP or cardiac signal model. For additional inspiration, explore the other scripts in `demos/sequences/`, including the rosette cMRF and stacked 3D examples. Check the corresponding signal model and reconstruction support before deploying a new experiment.

[^1]: Jiang Y et al. MR fingerprinting using fast imaging with steady state precession (FISP) with spiral readout. *Magn Reson Med.* 2015;74:1621–1631. [doi:10.1002/mrm.25559](https://doi.org/10.1002/mrm.25559).
