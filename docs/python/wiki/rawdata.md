# Raw-Data Import (Python)

The raw-data reader connects the scanner acquisition to the OpenMRF sequence and reconstruction settings. In addition to the measured k-space data, the reconstruction requires the original sequence and the corresponding OpenMRF workspace backup.

## Load an acquisition

```python
import openmrf as omrf

DATA, NOISE, PULSEQ, study_info = omrf.read_meas()
```

Without a filename, a file dialog opens. For batch processing or remote workstations, provide explicit paths instead:

```python
DATA, NOISE, PULSEQ, study_info = omrf.read_meas(
    path_raw="/data/scan.dat",
    path_backup="/data/backup_YYMMDD_HHMM_workspace.mat",
    vendor="Siemens",
)
```

`path_backup` is optional when automatic backup lookup succeeds. An explicit backup overrides the automatically selected one if the reader succeeds; it must belong to exactly the same acquisition. Keep the `.seq` accessible as well. Absolute Windows raw-data and backup paths are translated by the reader when running under WSL2.

## Supported formats

| Raw-data format | `vendor` argument | Notes |
| --- | --- | --- |
| Siemens `.dat` | `Siemens` (automatically detected) | Twix data and scanner metadata. |
| ISMRMRD `.h5` | `ISMRMRD` (automatically detected) | Standard acquisition data and XML header. |
| GE `.mat` | `GE` (explicit) | Vendor-specific exported data. |
| United Imaging `.mat` | `UI` (explicit) | Vendor-specific exported data. |
| Philips `.mat` | `Philips` (explicit) | Vendor-specific exported data. |

A `.mat` extension alone does not identify a scanner format. Consult your Pulseq interpreter and the corresponding reader in `openmrf/rawdata/` for the expected export convention. A generic MAT-file containing a reconstructed image is not equivalent to raw data.

!!! info "ISMRMRD metadata"
    Standard acquisition data can be read, but the conventions for Pulseq identifiers, soft delays and vendor-neutral timing metadata are not universally defined. Check the warnings and supply the correct workspace backup and acquisition timing where necessary. Successful import does not by itself establish full reconstruction compatibility.

## Understand the outputs

| Output | Contents |
| --- | --- |
| `DATA` | Complex imaging data, with axes `[coil, frame, ADC sample]` for the 2D MRF pipeline. |
| `NOISE` | Noise-only prescans, separated using the backup's `SPI.Nnoise`; empty if unavailable. |
| `PULSEQ` | Sequence geometry, module parameters, identifiers and scanner settings. |
| `study_info` | Study name and acquisition metadata, including `f0` [Hz], `time_stamps` and `soft_delays` when available. |

Before reconstructing, inspect the shapes and the sequence identifier. For example:

```python
print(DATA.shape, NOISE.shape)
print(getattr(PULSEQ, "seq_name", "unknown"))
print(getattr(study_info, "f0", None))
```

For SPI data, ensure that the number of frames and readout samples agree with the simulated sequence and trajectory. Do not remove noise or crop ADC samples a second time without understanding the pipeline's preprocessing.

## Organizing studies

Keep the original scanner data, the `.seq`, and its workspace backup together or in a consistently accessible workspace hierarchy. The backup identifies the generated sequence and contains the module parameters used during generation. If files are relocated, preserve the identifiers and set `params_dict.seq_path` explicitly when automatic sequence resolution no longer works.

Pass `study_info` to `omrf.MRF_recon()` to retain the measured timing and frequency information. This is especially important for [cardiac triggering](cardiac_triggering.md) and [multi-echo reconstruction](multi_echo.md).
