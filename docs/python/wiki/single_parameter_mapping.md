# Single Parameter Mapping (Python)

MRF estimates multiple parameters from a single encoded signal evolution. For validation, it is often useful to acquire conventional reference measurements of one parameter at a time. OpenMRF provides sequence modules and fitting tools that can be used for this purpose.

## T1 and T2 reference measurements

The script `demos/reconstructions/demo_recon_spin_echo_T1_T2.py` illustrates the reconstruction and fitting of inversion-recovery and spin-echo reference data from NIST phantom experiments. It contains example study paths and scan lists, which must be replaced with your own measured data.

To generate the corresponding acquisition, use the preparation and readout modules as building blocks: for instance, an inversion preparation with multiple recovery times followed by imaging, or a spin-echo acquisition with different echo times. See [Preparation Modules](preparation_modules.md) and [Readout Modules](readout_modules.md).

!!! info "Sequence templates"
    The `demos/sequences/relax_mapping/` folder is currently reserved for complete conventional relaxation-mapping sequences. Use the basic sequence and preparation demos when building your own reference protocol. The reference reconstruction script is not a complete acquisition template.

## B0 and B1 mapping

The field-mapping examples in `demos/sequences/field_mapping/` provide a multi-echo GRE B0 acquisition (`pulseq_gre_b0.py`) and a WASABI acquisition (`pulseq_wasabi.py`) for simultaneous B0/B1 characterization. The corresponding WASABI reconstruction example is `demos/reconstructions/demo_recon_wasabi.py`. It calls `omrf.WASABI_recon()` to reconstruct the images and fit the field parameters. Follow the specific demo for trajectory, coil-map and fitting settings. Its result includes `WASABI.df0_Map` in Hz, `WASABI.db1_Map` as relative B1 scaling, and `WASABI.R2_Map` as the fit goodness-of-fit map (not the transverse relaxation rate).

For GRE acquisitions, start from `demo_recon_gre.py` and inspect the reconstructed complex echo images when implementing a phase-based field-map fit. Use the actual echo times and verify phase conventions and phase wrapping for your measurement.

## Compare reference measurements with MRF

When comparing relaxation maps, ensure identical spatial regions and consistent units. OpenMRF's MRF relaxation times are in seconds. For phantom studies, the utility `omrf.NIST_references()` supplies reference relaxation values for supported phantom and field-strength combinations; use the corresponding identifier (e.g. `"3.0T_MnCl2"`) and account for temperature and phantom-specific reference conditions.

Keep the reference acquisition and fit settings alongside the MRF sequence and reconstruction settings. Differences between a conventional measurement and MRF may reflect differences in the physical signal model as well as reconstruction or fitting errors. For MRF parameter selection, see [Dictionary Generation](dictionary_generation.md).
