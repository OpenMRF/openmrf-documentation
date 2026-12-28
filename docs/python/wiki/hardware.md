# Hardware Specifications (Python)

One of the main goals of OpenMRF is to separate sequence design from scanner hardware. The same experimental idea can be implemented on different systems by selecting the appropriate scanner definition and regenerating the sequence under its limits.

## User definitions

Your local settings are stored in `specifications/user_specs/pulseq_user_definitions.csv`. OpenMRF creates the file when you first initialize a sequence. It uses semicolon-separated key/value pairs:

```text
user;researcher
lab;My MRI Lab
scanner;Siemens_Vida_3T_MIITT
path;/home/researcher/Pulseq
```

Replace these example values with your own. The workspace path must be writable and accessible when reconstructing your data. The file is local to your installation and should not be committed with shared sequences.

## Scanner definitions

The folder `specifications/scanner_specs/` contains one CSV file per scanner profile. Select a profile by its filename without the `.csv` extension:

```python
seq, system, pulseq = omrf.pulseq_init("mrf", "Siemens_Vida_3T_MIITT", flag_report=1)
```

Omit the scanner argument to use the default from the user settings. If your scanner is not listed, create a new CSV using an existing profile as a template and obtain the correct values from your local scanner documentation or MRI physicist.

| CSV field(s) | Meaning / unit |
| --- | --- |
| `B0`, `gamma` | Field strength [T] and gyromagnetic ratio [Hz/T]. |
| `maxGrad`, `gradUnit` | Maximum gradient amplitude and its declared unit. |
| `maxSlew`, `slewUnit` | Maximum slew rate and its declared unit. |
| `maxB1` | RF amplitude limit in µT (converted to Hz internally). |
| `rfDeadTime`, `rfRingdownTime`, `adcDeadTime` | Hardware dead times and ringdown [s]. |
| `adcRasterTime`, `rfRasterTime`, `gradRasterTime`, `blockDurationRaster` | Event raster times [s]. |
| `ascfile` | Optional Siemens hardware file for PNS simulation. |

The readout modules may apply additional fractional limits (`SPI.lim_read_grad`, `SPI.lim_read_slew`, etc.) to individual gradients. These are useful for adapting a protocol without changing the underlying scanner specifications. Never increase a hardware limit just to make a sequence compile.

## PNS and timing checks

If a suitable Siemens `.asc` file is available, place it in `specifications/scanner_specs/asc_files/` and reference its filename in the scanner CSV. Enable `flag_pns = 1` in your sequence script; the optional `pns_orientation` variable selects the orientation. With `flag_report = 1`, the exit function runs Pulseq's timing check; `2` adds a more extensive report. Review the console output even if the sequence file has been written.

!!! warning "Hardware checks are not scanner approval"
    The simulated limits and timing reports help during development but do not replace the scanner's safety monitoring or local protocol validation. Confirm interpreter compatibility, RF/SAR and gradient safety, and test the sequence appropriately before in vivo use.

See [Quickstart](../quickstart.md#5-acquire-data-on-the-scanner) for the export and acquisition workflow.
