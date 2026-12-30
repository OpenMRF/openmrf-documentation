# Preparation Modules (Python)

Preparation modules modify magnetization before imaging and create sensitivity to the parameters of interest. In OpenMRF, they are independent of the readout: the same preparation can be combined with a spiral or Cartesian acquisition, provided the timing and signal model are appropriate.

## How to use a preparation module

The general workflow is to define the parameters, initialize the preparation once, and insert a selected variant whenever it is needed. The inversion example in the [sequence tutorial](../tutorial.md#5-define-the-inversion-and-noise-prescans) shows the complete setup. For cardiac MRF, `MRF.enc_list` selects preparations in sequence order and the segment helpers maintain the variant counters.

| Module | Main use | Important settings |
| --- | --- | --- |
| `INV` | Inversion recovery | `inv_rec_time`, `params_rf` |
| `SAT` | Saturation recovery | `sat_rec_time`, `params_rf` |
| `T2` | T2 preparation | `prep_times`, `params_rf_90`, `params_rf_180` |
| `SL` | Rotating-frame relaxation encoding | `tSL`, `fSL`, `seq_type`, RF parameters |
| `MLEV` | Phase-cycled refocusing / rotating-frame encoding | `n_mlev`, `t_inter`, refocusing RF duration |
| `ADIASL` | Adiabatic spin-lock | `N_HS`, adiabatic RF parameters |
| `FAT` | Spectrally selective fat saturation | `mode`, RF and crusher settings |
| `CEST` | Off-resonant saturation | RF train parameters and frequency offset |

Each module has an example in [`demos/preparations/`](https://github.com/OpenMRF/openmrf-core-python/tree/main/demos/preparations). These are a good starting point when you want to test a preparation separately from the MRF sequence.

## Inversion, saturation and T2 preparation

Inversion recovery and saturation recovery vary longitudinal magnetization through different recovery delays. `INV.inv_rec_time` and `SAT.sat_rec_time` may contain multiple values. The pulse type, duration and crusher settings are configured separately, so a change of RF waveform can also alter the preparation duration.

The T2 module uses tip-down, refocusing and tip-up pulses. In the cardiac template, two T2 preparation variants are defined with:

```python
T2.prep_times = np.array([40, 80]) * 1e-3
```

The RF parameters are defined by `T2.params_rf_90` and `T2.params_rf_180`. Inspect the realized timing and pulse shapes rather than equating the requested preparation time with the entire module duration. Finite RF durations and crusher events also matter for the sequence and signal model.

## Spin-lock preparations

The SL module supports different continuous and refocused spin-lock preparations (e.g. `SSL`, `RESL`, `CSL`, `BSL`, `QSL`). The [balanced spin-lock preparation](https://doi.org/10.1002/mrm.28585) is one option. Use `demo_sl.py` and the cardiac template to select a suitable type, define `tSL` [s] and `fSL` [Hz], and configure tip-down/up and refocusing pulses. `relax_type` controls the intended rotating-frame preparation, while `inv_mode` controls the final magnetization direction.

The spin-lock amplitude is commonly expressed as a frequency in Hz in the RF settings. The simulator represents rotating-frame relaxation explicitly for recognized spin-lock events. If you change pulse phases or waveforms, compare simulated signals with the intended locking direction and relaxation contrast. The presence of a preparation type in the sequence generator does not guarantee that an arbitrary modification is supported by the simulator.

`ADIASL` uses trains of adiabatic passages instead of constant locking RF. `N_HS` sets the number of passages; waveform parameters include duration, `f1max`, `beta` and `dfmax`. See `demo_adiasl.py` for an example.

## MLEV preparation

The MLEV module uses [phase cycling](https://doi.org/10.1016/0022-2364(81)90082-2) of successive refocusing pulses. The use of these pulses for combined T2 and T2ρ weighting is described [here](https://doi.org/10.1002/nbm.5199). One MLEV unit contains four refocusing pulses. In the cardiac template:

```python
MLEV.n_mlev                 = np.array([4, 8])
MLEV.t_inter                = 0
MLEV.params_rf_180.duration = 4e-3
```

These variants contain 16 and 32 refocusing pulses respectively. `t_inter = 0` selects the minimum raster-compatible delays, not literally zero delay. The time under the refocusing pulses is distinct from the interpulse relaxation time and the full module duration. After initialization, inspect `MLEV.t2p_prep_times`, `MLEV.t2_prep_times` and `MLEV.prep_durations` to distinguish them.

## Fat saturation and CEST

Fat saturation is a spectrally selective RF preparation followed by spoiling. It is configured independently of the segment encoding list in the cardiac template. Set `FAT.mode` according to whether the pulse should be included; verify that its frequency offset matches your field strength and experimental purpose. For multi-echo water/fat mapping, consider whether suppressing fat is compatible with the desired measurement.

The CEST module generates off-resonant RF saturation trains. You can use `demo_cest.py` to inspect pulse duration, amplitude, offset and phase cycling. **The current standard dictionary simulator is a single-pool model, not an exchange-pool simulator.** Quantitative CEST applications require an appropriate dedicated signal model.

## RF pulses and crushers

Most preparation modules use the common RF generator `omrf.RF_init()`. The RF type and its associated parameters determine the waveform (e.g. hard, composite or adiabatic). Crusher gradients are configured through the preparation's `params_crush` namespace. Their phase dispersion depends on the selected spatial extent; changing slice geometry can therefore affect the simulation.

!!! tip "Verify individual preparations"
    Use the preparation demos to inspect RF phases and pulse timing. Then simulate fingerprints from the complete sequence with [Dictionary Generation](dictionary_generation.md). For finite-duration RF and B0/B1 effects, also see [NNSTM](nnstm.md).
