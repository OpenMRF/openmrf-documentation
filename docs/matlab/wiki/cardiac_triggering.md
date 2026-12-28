# Cardiac Triggering

Cardiac triggering is used for cMRF sequences. You can find the trigger parameters and timing settings in the following Matlab sections.

---

### General Timing Adjustments
Since MRF sequences typically use multiple preparations with different durations, OpenMRF automatically calculates filling delays for each segment using the `MRF_adjust_segment_delays()` function. These delays are stored in `MRF.delay_dynamic`. Depending on `MRF.mode_seg`, they are used to synchronize segments, achieve constant segment durations or prescribe individual recovery times.

```matlab
% adjust dynamic segment delays
MRF_adjust_segment_delays();
```

---

### Trigger and Soft Delay

If `MRF.mode_seg` is set to `'trigger'`, the trigger object `TRIG_IN` is calculated and added to the beginning of every MRF segment. Note that the trigger must also be activated on the scanner. For Siemens systems, this can be done in the physio menu.

Another important concept is the soft delay. For cardiac scans, we typically want to shift the acquisition window to diastole. `MRF.delay_soft` defines a variable delay object within the Pulseq framework, which can be modified via the scanner GUI.

To ensure that the acquisition is completed before the next R-wave, enter the end of your desired acquisition window in the GUI, including a safety buffer. OpenMRF defines `MRF.delay_soft` with an offset based on the longest combined preparation and acquisition duration (`max(MRF.prep_acq_durations)`). The scanner applies the GUI input `acq_end` to this soft delay to match the desired timing.

```matlab
%% params: MRF segment timings and trigger options
MRF.mode_seg = 'trigger'; % 'trigger', 'constant', 'variable'

switch MRF.mode_seg
    case 'trigger' % cardiac MRF
        % enable cardiac triggering and soft delays

    case 'constant' % constant segment durations
        MRF.seg_duration = 1000 *1e-3; % [s] total segment duration

    case 'variable' % variable recovery times
        MRF.rec_times = rand(MRF.n_segm, 1); % [s] recovery time per segment
end
```

After initializing the preparation and readout modules, `MRF_adjust_segment_delays()` creates the trigger and delay objects automatically, as shown in `pulseq_cmrf_template.m`.

!!! example "Example"
    **Goal:** diastolic acquisition window:

    - Average RR interval: 1000 ms  
    - Acquisition duration: 250 ms (`MRF.acq_durations`, assuming equal acquisition durations)  
    - Longest preparation: 350 ms (`max(MRF.prep_durations)`)  
    - Total duration: 600 ms (`max(MRF.prep_acq_durations)`)  

    To account for RR variations, you enter 900 ms in the GUI.  
    This results in a nominal soft delay of:  
    **900 ms − 600 ms = 300 ms**

!!! warning "Short RRs"
    If a patient’s RR interval is too short, the acquisition may extend into the next cardiac cycle, leading to acquisition in the wrong cardiac phase or missed triggers. Always verify sequence timing before in vivo scans and include a sufficient safety buffer.

!!! tip "Phantom tests or abdominal MRF"
    If `MRF.mode_seg` is set to `'constant'` or `'variable'`, the sequence can be used for phantom validation or abdominal imaging. In constant mode, the user defines a fixed total segment duration (`MRF.seg_duration`, e.g. 1 s). In variable mode, the user defines a recovery delay for each segment (`MRF.rec_times`). In both modes, `MRF.delay_soft` is empty and `MRF.delay_dynamic` contains the conventional delays.

!!! tip "Disable filling delays"
    For some MRF sequences, it may be useful to minimize delays between all segments. This can be achieved by using variable mode and setting the recovery times to a single gradient raster step before calling `MRF_adjust_segment_delays()`:
    ```matlab
    MRF.mode_seg  = 'variable';
    MRF.rec_times = system.gradRasterTime * ones(MRF.n_segm, 1);
    ```

---

### Patient-Specific Dictionaries

OpenMRF calculates the dictionary directly from the `.seq` file. However, the `.seq` file does not contain:

- the user-defined soft delay from the scanner GUI  
- patient-specific trigger waiting times  

Therefore, a patient-specific dictionary must be calculated. The soft delay and trigger information must be passed to the dictionary simulation.

- The **soft delay** can be read automatically from supported raw-data headers or metadata (e.g. Siemens); record the scanner GUI value manually if it is not available  
- The **trigger waiting times** can be derived from ADC timestamps  

This is handled in the `mrf_reco()` pipeline via `MRF_read_seq_file()`:

```matlab
[~, SIM] = MRF_read_seq_file( params_dict.seq_path, ...
                              params_dict.f0, ...
                              params_dict.time_stamps, ...  % adc time stamps; used for correction of trigger delays
                              params_dict.soft_delays,...   % soft delay input; used for correction of sequence timings
                              params_dict.flag_kz, ...
                              params_dict.echo_mode, ...
                              PULSEQ.SPI.adcNPad,...
                              PULSEQ.SPI.adc.dwell,...
                              1e-6, ... 
                              0);
```

Please refer to the example reconstruction script `main_sequences/fingerprinting/reco_mrf.m`. The soft delay is taken from `study_info.soft_delays`. If it is unavailable or incorrect, replace that value with the recorded scanner GUI input in seconds (e.g. `0.9` for `acq_end = 900 ms`, not the resulting 300 ms delay):

```matlab
%% parameters: dictionary simulation
params_dict.seq_path    = [];
params_dict.sim_mode    = 'BLOCH';
params_dict.comp_energy = 0.9999;
params_dict.N_iso       = 1000;
params_dict.s_fac       = 2;
params_dict.f0          = [];
params_dict.time_stamps = study_info.time_stamps;  % adc time stamps: required for correction of trigger delays in cMRF
params_dict.soft_delays = study_info.soft_delays; % [s] soft delay user input: required for correction of the acquisition window in cMRF
params_dict.flag_kz     = [];
params_dict.echo_mode   = [];
```
