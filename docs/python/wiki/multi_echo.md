# Multi-Echo Reconstruction (Python)

Rosette trajectories pass through or near the center of k-space several times during a single readout. OpenMRF can reconstruct these passages as separate echoes, providing access to additional contrast such as T2*, B0 and water/fat separation alongside MRF relaxation encoding.

## Get started

Use `pulseq_rosette_cmrf.py` in `demos/sequences/fingerprinting/` as a starting point for sequence design, and the same `demo_recon_mrf_2D.py` used for conventional MRF. The multi-echo pipeline is selected for data with `PULSEQ.SPI.geo.design == "rosette"` when multi-echo processing is enabled.

Set `multi_echo = True` at the top of the reconstruction demo. Its configuration includes the following corresponding settings:

```python
params_dict.adc_reference = "first"
params_reco.multi_echo    = True
params_reco.plot_echoes   = True
```

The last setting displays echo detection for inspection. Use an actual multi-lobe rosette with at least three complete echoes and consistent readout timing. Set `multi_echo = False` in the demo to use the conventional full-readout workflow instead.

## Echo detection and timing

The pipeline smooths the k-space trajectory in the kx–ky plane and computes its radius. Consecutive outer peaks delimit complete echoes; their shortest interval determines a common sample count. Minima of the smoothed radius define echo centers. The algorithm accounts for a missing final outer peak when applicable. Inspect the diagnostic plot and confirm that the detected echoes correspond to your physical readout, particularly if using a measured trajectory.

The signal reference is not taken from a nominal `SPI.TE` value. The dictionary reader computes $TE_{\mathrm{ref}}$ from the preceding imaging RF center to the center of the first **retained** ADC sample. The splitter obtains relative echo-center times $\Delta TE_e$ from the same reference:

$$ TE_e = TE_{\mathrm{ref}} + \Delta TE_e. $$

These absolute times are needed for decay fitting. The RF-to-ADC reference and ADC dwell must be constant across the simulated frames. Dictionary simulation and reconstruction must use identical ADC cropping.

## Water/fat separation and matching

All enabled reconstruction modes share the coil calibration from the full cropped readout. Density compensation is calculated separately for the echo trajectories, and each echo is reconstructed. The water/fat model then uses a six-peak fat spectrum to estimate a shared field map and decay, separates water and fat signal evolutions and matches each species against the dictionary. Individual species T2* values are estimated in a subsequent two-component fit.

Pass `study_info` to the reconstruction so the fat spectrum is scaled using the measured transmit frequency (`study_info.f0`, Hz). If it is unavailable, the pipeline uses the backup field strength (`PULSEQ.system.B0`). You may explicitly override it in tesla with `params_reco.field_strength` when appropriate.

!!! warning "Model assumptions"
    The current field-map initialization searches from −100 to +100 Hz and the decay fit uses bounded rates. Check field-map and T2* results for boundary effects, swaps or poor fits. Strong off-resonance, unsuitable echo timing and insufficient signal of either species can limit reliability. A fat-saturation preparation also changes the available fat signal.

## Access the additional maps

For low-rank reconstruction, the result namespace contains:

| Field | Meaning |
| --- | --- |
| `match.lowrank.T1.water`, `.T1.fat` | Species-specific T1 [s] |
| `match.lowrank.T2.water`, `.T2.fat` | Species-specific T2 [s] |
| `match.lowrank.T2star.water`, `.T2star.fat` | Species-specific T2* [s] |
| `match.lowrank.b0` | Field offset [Hz] |
| `match.lowrank.r2star` | Shared decay rate [1/s] |
| `match.lowrank.pdff` | Proton-density fat fraction (dimensionless) |

The corresponding fields are available under `match.svd` or `match.direct` if those modes are enabled. Echo times are stored in `images.TE`, `images.TE_ref` and `images.dTE` in seconds. Reconstructed image series have an extra leading echo dimension: `[echo, frame or component, y, x]`.

The demo displays PDFF in the range 0–1, but the noise-corrected map can retain values outside that range. Don't clip the underlying map automatically if performing ROI-based analysis.

!!! tip "Memory and validation"
    Start with SVD or low-rank reconstruction rather than direct matching on a large multi-echo dataset. Direct matching must temporarily hold every frame for every echo. Validate the echo times, water/fat separation and relaxation maps on representative phantom data before interpreting the additional parameters.
