# Pre-Simulation Library (Python)

Some computational tasks in OpenMRF depend only on a particular set of physical and numerical parameters, not on the raw data of the current experiment. The `pre_sim_library/` folder stores these resources so they can be reused automatically.

## What is stored?

| Folder | Purpose |
| --- | --- |
| `adiabatic_stms/` | Precomputed adiabatic RF state-transition matrices (STANDARD). |
| `slice_profiles/` | Slice profiles used by BLOCH/STANDARD. |
| `compressed_dictionaries/` | SVD-compressed dictionaries. |
| `time_optimized_gradients/` | Previously calculated time-optimal gradient waveforms. |
| `nnstm/` | Trained waveform-specific networks (`.pt`) and optional training datasets (`.mat`). |
| `adiabatic_waveforms/`, `mrf_patterns/` | Provided waveform definitions and MRF patterns. |

## Reuse and performance

When an RF resource or compressed dictionary is required, the simulator calculates an identity from the relevant inputs and checks the library for a compatible file. If no compatible resource is found, it generates a new one. Changing the sequence, parameter grid, RF model or relevant numerical settings can therefore increase runtime on the first calculation, even when the changes appear small.

For STANDARD adiabatic operators, the dictionary's T1/T2 pairs must lie within the pre-simulated domain. The expert setting `params_dict.pre_sim_ranges.STM` can define a geometric grid with tuples of `(minimum, maximum, factor)`. For example:

```python
from types import SimpleNamespace

params_dict.pre_sim_ranges = SimpleNamespace(
    STM=SimpleNamespace(T1=(0.1, 4.0, 1.05), T2=(0.01, 2.0, 1.05))
)
```

Choose limits covering all intended tissue pairs, and check the approximation accuracy before reducing the grid: the STANDARD adiabatic STM lookup selects the nearest stored T1/T2 pair. For NNSTM models, the [training domain](nnstm.md#training-domain) has its own separate settings.

## Managing resources

You normally do not need to modify the library by hand. Hash-based filenames are internal identifiers and should not be renamed. Trained NNSTM models are saved automatically; reference training data are only stored if requested with `params_dict.nnstm_params.save_training_data = True`. Already stored compatible reference data can be reused without enabling that option.

If you need to free disk space, back up valuable trained models and remove only generated resources that you can afford to regenerate. Do not delete the provided MRF patterns or adiabatic waveform definitions. A resource format change can intentionally invalidate old caches; old files are not automatically migrated or deleted.

!!! tip "Reproducibility"
    Record the source revision, original sequence, simulation and training settings, and reconstruction options. Retain the trained models used for important quantitative results. Caching saves time, but is not a substitute for preserving the experimental settings and checking the numerical model.
