# Trajectory Calibration (Python)

The actual k-space trajectory on the scanner may differ from the designed trajectory due to gradient delays and eddy currents. These effects can cause blurring or other artifacts in non-Cartesian reconstruction. OpenMRF includes two methods for measuring trajectories based on the phase evolution of magnetization in thin slices displaced from isocenter: the Duyn[^1] and Robison[^2] methods.

## 1. Generate a calibration sequence

First generate and export your imaging sequence with its backup. Open `demos/sequences/calibrate_trajectories/pulseq_traj_meas.py` and select the same scanner profile as your imaging experiment.

Set the variable `backup_file` before its first use in the script (the example path is commented out):

```python
backup_file = "/data/Pulseq_Workspace/user/YYMMDD/YYMMDD_HHMM/backup_YYMMDD_HHMM_workspace.mat"
```

The selected backup must contain the SPI object of the imaging sequence. The script uses it to generate a trajectory measurement rather than designing a new imaging trajectory. Choose `TRAJ.method = "robison"` or `"duyn"` as implemented in the demo, and inspect its repetition, slice-offset and gradient-limit settings. For an approximate measurement of rotated projections, the demo uses `TRAJ.flag_approx = True` and `TRAJ.NR = 16`.

Check the timing, hardware constraints and suitability of the calibration protocol with your scanner staff before running it. Save the generated calibration sequence and its own backup, then acquire and export the raw calibration data.

## 2. Reconstruct the measured trajectory

Use [`demo_traj_meas.py`](https://github.com/OpenMRF/openmrf-core-python/blob/main/demos/reconstructions/demo_traj_meas.py) as a template. Set the calibration raw-data path (or use a file chooser) and provide the calibration backup if automatic lookup fails:

```python
import openmrf as omrf

ktraj_meas, ktraj_hash = omrf.TRAJ_recon(None, None, None, plot_id=0)
```

The arguments are the raw-data path, backup path, vendor and projection IDs for plotting. Use explicit vendor selection for vendor-specific `.mat` files. Set `plot_id` to a list of suitable projection IDs to compare measured and nominal trajectories. The function returns the trajectory and a hash identifying its original reference geometry.

## 3. Use the result for MRF reconstruction

The main reconstruction demo performs the hash check automatically. If you are adapting it, retain the following logic:

```python
import numpy as np

ktraj_calc     = omrf.SPI_load_ktraj(PULSEQ)
ktraj_hash_mrf = omrf.pulseq_get_wave_hash(np.reshape(ktraj_calc, -1, order="F"))

if ktraj_hash != ktraj_hash_mrf:
    ktraj_meas = None
```

This prevents using a measured trajectory with a different nominal trajectory geometry. A matching hash is necessary but does not prove that the calibration was measured on the correct scanner or under the correct gradient conditions. Check the measurement and inspect the trajectory plot as well.

Pass `ktraj_meas` to `omrf.MRF_recon()`; `None` uses the nominal trajectory. In `demo_recon_mrf_2D.py`, setting `path_raw_traj = 0` explicitly skips calibration, whereas `None` opens the trajectory measurement chooser.

!!! info "Trajectory shape"
    The 2D MRF pipeline expects trajectories in cycles/m with shape `[2 or 3, NTraj, NRead]`, where `NRead` matches the untrimmed raw readout. Cropping and conversion to internal NUFFT coordinates are handled in reconstruction.

[^1]: Duyn JH et al. Simple correction method for k-space trajectory deviations in MRI. *J Magn Reson.* 1998. [doi:10.1006/jmre.1998.1396](https://doi.org/10.1006/jmre.1998.1396).
[^2]: Robison RK et al. Trajectory measurement method implemented in OpenMRF. [doi:10.1002/mrm.27583](https://doi.org/10.1002/mrm.27583).
