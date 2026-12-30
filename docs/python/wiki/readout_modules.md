# Readout Modules (Python)

Readout modules define the spatial encoding and data acquisition independently of the magnetization preparation. OpenMRF provides several Cartesian and non-Cartesian modules.

| Module | Readout | Sequence example |
| --- | --- | --- |
| `GRE` | Cartesian gradient echo | `pulseq_gre.py` |
| `BSSFP` | Balanced steady-state free precession, Cartesian 3D | `pulseq_bssfp.py` |
| `TSE` | Cartesian turbo spin echo | `pulseq_tse.py` |
| `SPI` | Non-Cartesian readouts | `pulseq_spi.py` |

Find these examples in [`demos/sequences/basic_sequences/`](https://github.com/OpenMRF/openmrf-core-python/tree/main/demos/sequences/basic_sequences). The corresponding reconstruction examples are in `demos/reconstructions/`. The general 2D MRF reconstruction pipeline uses SPI.

## Cartesian readouts

For GRE, define the FOV, TE/TR, excitation and spoiling settings, then initialize the readout with:

```python
GRE, ktraj_adc, ktraj_full = omrf.GRE_init(GRE, FOV, system)
```

The GRE demo loops through flip angles, echo times, repetitions and phase-encoding lines, adding one readout at a time with `GRE_add()`. BSSFP requires balanced gradient moments across the repetition to maintain the steady state; avoid transferring the gradient spoiling settings from GRE to BSSFP. TSE instead uses a refocusing echo train. Use the corresponding demo to change the echo train and phase encoding.

## Non-Cartesian readouts: SPI

The SPI module provides a common interface for several sampling geometries. `SPI_init()` calculates the nominal trajectory, RF and gradient objects, and feasible repetition timing. `SPI_add()` inserts one readout at a time.

### Geometry and projection order

| `SPI.geo.design` | Geometry |
| --- | --- |
| `spiral` | Spiral interleaves; variable-density options in the design functions. |
| `radial`, `radialHalf` | Full or half radial readout. |
| `rosette` | Oscillatory trajectory repeatedly passing near k-space center. |
| `cones`, `seiffert` | 3D trajectory families. |
| `import` | User-supplied trajectory via the import workflow. |

Set `SPI.mode_2D_3D` to the geometry mode used by the corresponding demo (`2D`, `3D`, or `3D_stacked`). The `SPI.geo` namespace controls the base readout, while `SPI.proj` controls projection order and rotation across repetitions. For a spiral MRF example:

```python
SPI.geo.design        = "spiral"
SPI.geo.N_interleaves = 24
SPI.proj.mode         = "RoundGoldenAngle"
SPI.proj.Nid          = 48
```

The spiral example uses the Hargreaves variable-density design (`SPI.geo.design_fun = "hargreaves"`; [doi:10.1002/mrm.20489](https://doi.org/10.1002/mrm.20489)). The `FOV_coeff` array controls the density profile. These settings belong to a larger SPI configuration; see the [tutorial](../tutorial.md#4-set-the-readout-parameters). Do not change only the trajectory name when switching geometry: each design may require its own parameters. Use the trajectory-specific scripts in [`demos/readouts/`](https://github.com/OpenMRF/openmrf-core-python/tree/main/demos/readouts) and the rosette MRF example.

### Excitation, timing and spoiling

`SPI.exc_time`, `SPI.exc_tbw` and `SPI.exc_mode` define the slice excitation. `SPI.adcBW` controls the desired sampling bandwidth; actual dwell time must comply with the scanner raster. The `SPI.spoil_*` settings define gradient/RF spoiling, while the `SPI.lim_*` factors limit gradient amplitude and slew rate during individual waveform sections. Inspect the realized `SPI.TR` after initialization.

Smaller voxels require larger k-space extent; a longer readout may increase off-resonance effects. More interleaves can reduce individual readout duration, but also alter the undersampling pattern. Evaluate these trade-offs together with the contrast schedule and reconstruction.

## Check the result

Plot the sequence and the nominal k-space trajectory, then validate timing and safety. The backup stores the readout information required for reconstruction. If gradient imperfections are important, perform a [trajectory calibration](trajectory.md) on your scanner. For rosette trajectories, see [Multi-Echo Reconstruction](multi_echo.md) for the additional requirements on echo geometry and timing.

!!! info "3D support"
    The SPI demos include 3D and stacked 3D sequence-generation examples. The public end-to-end MRF reconstruction pipeline currently targets 2D data; general 3D MRF reconstruction is not part of this workflow.
