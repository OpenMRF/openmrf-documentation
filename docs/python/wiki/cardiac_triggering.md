# Cardiac Triggering (Python)

In cardiac MRF, acquisitions are divided into short windows synchronized to the cardiac cycle. Because different magnetization preparations take different amounts of time, simply starting each preparation at the R-wave would lead to different imaging windows. OpenMRF combines dynamic delays with Pulseq soft delays to align the acquisition windows and account for variable recovery times.

## Select the segment mode

In `pulseq_cmrf_template.py`, `MRF.mode_seg` controls the timing between segments:

| Mode | Additional setting | Behavior |
| --- | --- | --- |
| `trigger` | None | Input trigger (`physio1`), soft delay `acq_end`, and a preparation-dependent compensating delay. |
| `constant` | `MRF.seg_duration` [s] | Fixed target segment duration; no ECG trigger. |
| `variable` | `MRF.rec_times` [s] | Explicit recovery delay for each segment; no ECG trigger. |

For example, to run a phantom experiment without ECG triggering:

```python
MRF.mode_seg     = "constant"
MRF.seg_duration = 1.0
```

Choose a duration longer than the preparation plus acquisition time of every segment. If your acquisition window is too long, reduce the number of readouts per segment or redesign the readout.

## Triggered segment timing

`MRF_adjust_segment_delays()` determines the duration of each preparation and its subsequent acquisition, creates the necessary delay objects and reports the minimum RR interval for trigger mode. `MRF_add_segments()` then inserts them in the following order:

```mermaid
flowchart LR
    A[R-wave trigger] --> B[Soft delay]
    B --> C[Dynamic delay]
    C --> D[Preparation]
    D --> E[Imaging window]
```

The soft delay with hint `acq_end` is defined using the longest preparation/acquisition combination. The dynamic delay compensates shorter combinations so that the acquisitions can end at a common cardiac phase when the interpreter applies the requested soft delay. This requires an interpreter that supports the relevant trigger and soft-delay events. The generated sequence is not in itself a guarantee that every heart rate will be compatible with the intended window.

See the [cardiac sequence tutorial](../tutorial.md#cardiac-mrf-type-sequences-pulseq_cmrf_templatepy) for the corresponding code.

## Reconstruction of triggered data

Relaxation during recovery depends on the actual RR intervals. For quantitative reconstruction, preserve the raw ADC timestamps and the soft-delay values provided by your scanner. `omrf.read_meas()` returns these values in `study_info` when available. Pass this object to the reconstruction pipeline:

```python
DATA, NOISE, PULSEQ, study_info = omrf.read_meas(path_raw_mrf)
# Leave the timing fields unspecified to use available scan metadata.
params_dict.time_stamps = None
params_dict.soft_delays = None
match, images, dict_comp = omrf.MRF_recon(DATA, NOISE, PULSEQ, params_dict, params_reco, params_lr, ktraj_meas, LUT, study_info=study_info)
```

The snippet assumes the other reconstruction variables have been initialized as in the [reconstruction demo](reconstruction.md). Explicit dictionary timing values take precedence over available scan metadata. If you supply timestamps manually, use one increasing timestamp in seconds per original ADC block (including prescans). Soft-delay inputs are in seconds, indexed by their Pulseq numeric ID; they are not a list of RR intervals. If the reader cannot recover them, consult the raw headers and the interpreter's timing records; do not silently substitute a nominal RR interval for an irregular acquisition.

!!! warning "Check the actual acquisition"
    Verify trigger detection, effective cardiac phase, and the number and order of acquired frames before matching. Vendor-neutral timestamp and soft-delay metadata are not universally standardized; see [Raw-Data Import](rawdata.md).
