# Neural State-Transition Matrices (NNSTM, Python)

NNSTM provides an optional, physics-informed RF simulation method for MRF. It addresses a practical limitation of conventional RF models: finite-duration pulses can couple relaxation, off-resonance and transmit-field amplitude in ways that instantaneous rotations or fixed slice profiles do not fully capture. Repeated raster-resolved Bloch simulation is expensive, while lookup tables grow rapidly when more physical parameters are included.

Instead of learning an entire fingerprint, NNSTM learns the RF propagation operator for a particular normalized waveform. The operator can then be applied to different initial magnetization states in different acquisition schedules.

## Enable NNSTM in your dictionary

In the [dictionary settings](dictionary_generation.md) or the reconstruction demo, select:

```python
params_dict.sim_mode     = "BLOCH"  # or "EPG"
params_dict.sim_mode_pre = "NNSTM"
```

OpenMRF identifies eligible RF waveforms, loads compatible neural networks from the pre-simulation library or trains them if none are available, and uses the predicted RF operators during dictionary simulation. Different RF amplitudes and global phases of the same normalized waveform can reuse its network. A different waveform or raster duration may require a new model.

!!! warning "First simulation"
    Default training uses one million reference STMs and ten thousand validation samples, with up to 500 epochs per model. The first simulation of a new waveform can therefore be much more expensive than subsequent runs. Start with a small experiment and use a GPU for training when available. NNSTM is intended to improve RF model fidelity; it is not guaranteed to be faster than STANDARD dictionary simulation.

## Physical concept

The augmented magnetization vector $\widetilde{M}=[M_x,M_y,M_z,1]^T$ allows RF propagation including longitudinal recovery to be represented by an affine matrix. For a pulse sampled at raster intervals $\Delta t$, the full propagator is the product of successive Bloch matrix exponentials:

$$ \Phi = \exp(A_N\Delta t)\cdots\exp(A_1\Delta t),\qquad \widetilde{M}_{\mathrm{out}}=\Phi\widetilde{M}_{\mathrm{in}}. $$

The bottom row of $\Phi$ is fixed, so only 12 coefficients are needed. The neural model uses two branches and analytically factors isotropic relaxation and the longitudinal recovery scaling. Its four physical inputs are relaxation rates $R_1=1/T_1$, $R_2=1/T_2$, angular off-resonance $\Delta\omega_0$ and peak angular RF amplitude $\omega_{1,\max}$.

![Physics-informed NNSTM architecture and example RF waveforms](../../assets/nnstm_concept.svg){ loading=lazy }

*Physics-informed RF operator prediction and waveform-specific training. The homogeneous and recovery branches produce nine and three coefficients respectively; analytical scaling reconstructs the affine STM.*

For a constant slice-selection gradient, the local offset is $\Delta\omega_0(z)=\gamma(\Delta B_0+G_z z)$, where $\gamma$ is the angular gyromagnetic ratio. BLOCH uses position-dependent operators, while EPG predicts at the slice center and transforms the RF operator into its configuration-state representation. Both cores share compatible trained models, but EPG does not resolve the slice profile.

## Training domain

| Parameter | Default domain |
| --- | --- |
| T1 | 0.01–5 s |
| T2 | 0.001–5 s, with T2 ≤ T1 |
| Off-resonance | −1000 to +1000 Hz |
| Peak RF amplitude | 0–2000 Hz |

For slice-selective RF, the frequency range is extended automatically to include the gradient-induced offset across the reference spatial grid. To modify the domain, use the public range helper before simulation:

```python
from types import SimpleNamespace

ranges = omrf.NNSTM_default_ranges()
ranges.df0 = [-1500, 1500]  # Hz, before slice-gradient extension
params_dict.pre_sim_ranges = SimpleNamespace(NNSTM=ranges)
params_dict.nnstm_params = SimpleNamespace(device="auto", save_training_data=False)
```

This example assumes `params_dict` and `omrf` are already defined. `device="auto"` selects CUDA when available, otherwise CPU. Changing the training domain or training settings may cause a new model to be trained. The simulator rejects out-of-domain inputs instead of silently extrapolating.

## Advanced: predict an individual RF operator

You can also use the NNSTM API independently of an MRF sequence. For example, for a normalized rectangular waveform:

```python
import numpy as np
import openmrf as omrf

rf = np.ones(1000, dtype=complex)
dt = 1e-6
model = omrf.NNSTM_init(rf, dt)
Phi = omrf.NNSTM_predict(model, 1 / 1.0, 1 / 0.08, 2 * np.pi * 100, 2 * np.pi * 250)
M_out = Phi @ np.array([0., 0., 1., 1.])
```

The waveform must have unit peak magnitude. Training ranges are specified in seconds and Hz, while prediction uses relaxation rates in s⁻¹ and angular frequencies in rad/s. The example predicts propagation for T1 = 1 s, T2 = 80 ms, off-resonance 100 Hz and RF amplitude 250 Hz. The standalone example trains or loads a model; it does not change the direct analytic treatment of short rectangular RF in the MRF simulator.

## What to validate

Use `demo_nnstm.py` for waveform-specific prediction tests and `demo_compare_BLOCH_EPG_STANDARD_NNSTM.py` to compare complete fingerprints. Examine errors across the expected relaxation and B0/B1 range, not just at nominal conditions. Reduced training settings can be useful for software tests but are not necessarily accurate enough for quantitative imaging.

NNSTM supports eligible global RF (including global adiabatic pulses) and RF with a constant slice-selection gradient. It does not support concurrent time-varying gradients, x/y-gradients during eligible RF or slice-selective adiabatic RF. Specialized CW spin-lock propagation remains in use. The standard model is single-pool Bloch, not an exchange model. For model files and caching, see the [Pre-Simulation Library](pre_simulation_library.md).
