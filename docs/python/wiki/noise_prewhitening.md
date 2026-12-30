# Noise Prewhitening (Python)

Noise in individual MRI receive channels is generally correlated. Prewhitening transforms the acquired coil data so that the noise covariance becomes proportional to the identity matrix. This is particularly useful before coil compression, sensitivity estimation and iterative multi-coil reconstruction.

## Acquire noise-only data

For SPI-based sequences, set the number of noise readouts before adding the imaging blocks:

```python
SPI.Nnoise = 16
seq, SPI = omrf.SPI_add_prescans(seq, SPI, system)
```

The prescans should be acquired with the same receive-channel configuration as the imaging data. `read_meas()` separates the initial noise readouts based on `PULSEQ.SPI.Nnoise` and returns them as `NOISE`.

## Apply prewhitening

If $X$ contains the noise samples in its columns and the receive channels in its rows, an estimate of the noise covariance is

$$ \Psi = \frac{XX^H}{N-1}. $$

For a whitening transform $W$, $W\Psi W^H$ is proportional to the identity. The standalone OpenMRF utility offers Cholesky or eigenvalue-based whitening and applies a common rescaling to preserve overall noise energy.

```python
DATA, NOISE, PULSEQ, study_info = omrf.read_meas(path_raw_mrf)
DATA_white, Psi, W = omrf.noise_prewhitening(DATA, NOISE, mode_w="cholesky", flag_plot=1)
```

Here `DATA` and `NOISE` are coil-first arrays; the noise is reshaped across acquisitions and ADC samples to estimate the covariance. The function can plot the covariance and whitening matrices.

## Use in the reconstruction pipeline

Normally, you do **not** need to call the standalone helper: `omrf.MRF_recon()` already applies its own prewhitening implementation when nonempty `NOISE` is provided. By default it discards the first 19 samples of each noise readout (`params_reco.noise_drop`) and renormalizes the noise energy (`noise_renorm`). Do not whiten the data twice. If no noise data are available, the pipeline skips this step.

!!! warning "Unstable noise covariance"
    Check that the noise prescans are truly noise-only, that the channel count matches the imaging data, and that enough independent samples are available. A singular or poorly conditioned covariance may indicate missing, duplicate or corrupted receive channels. Inspect the noise before changing numerical settings.
