---
icon:
    material/home
hide: 
    - navigation
    - toc 
---

<br>

<div style="text-align:center">
  <img src="assets/OpenMRF.png" alt="OpenMRF logo" width="600">
</div>

<br>

<div class="center-buttons button-grid landing-buttons" markdown="1">

[:material-book-open-variant: MATLAB Documentation](matlab/index.md){ .md-button }

[:material-book-open-variant: Python Documentation](python/index.md){ .md-button }

[:fontawesome-brands-github: MATLAB GitHub](https://github.com/OpenMRF/openmrf-core-matlab){ .md-button target="_blank" rel="noopener" }

[:fontawesome-brands-github: Python GitHub](https://github.com/OpenMRF/openmrf-core-python){ .md-button target="_blank" rel="noopener" }

[:material-file-document-outline: OpenMRF Paper](https://doi.org/10.1002/mrm.70586){ .md-button target="_blank" rel="noopener" }

</div>

<br>

# Welcome to OpenMRF! 
OpenMRF is an open-source Pulseq-based framework for Magnetic Resonance Fingerprinting prototyping and harmonization. A detailed description and validation of the framework has been published at _Magnetic Resonance in Medicine_: 

> **Griesler T, Stebani J, Kaplan S, Angelov I, Albert P, Wech T, Blaimer M, Wang X, Chen Q, Zaitsev M, Zhu Z, Liu Q, Martin P, Nielsen JF, Hamilton JI, Nordbeck P, Seiberlich N, Gram M**

> *OpenMRF: A Modular, Vendor-Neutral Open-Source Framework for Magnetic Resonance Fingerprinting Using Pulseq*

> Magn Reson Med. 2026 Sep 6. doi: [10.1002/mrm.70586](https://doi.org/10.1002/mrm.70586).

## New to OpenMRF?

The original [MATLAB implementation](matlab/index.md) of OpenMRF has been scientifically validated in our [publication in Magnetic Resonance in Medicine](https://doi.org/10.1002/mrm.70586).

The [Python implementation](python/index.md) is under active development and represents the next generation of OpenMRF, aiming to provide extended functionality, highly accelerated computational pipelines, and a modern software architecture. Both implementations have their own dedicated documentation.

## Introduction
OpenMRF is a modular and vendor-neutral [open-source](https://github.com/orgs/OpenMRF/repositories) framework for Magnetic Resonance Fingerprinting (MRF) built on the [Pulseq](https://pulseq.github.io) standard. OpenMRF unifies all core components of the MRF workflow within a single framework: flexible sequence generation, automated Bloch-based dictionary simulation, and low-rank image reconstruction. The provided tools support a wide range of contrast preparations and readouts (e.g., spiral, radial, rosette) and include integrated solutions for trajectory calibration, spin-lock modeling, slice profile simulation, and metadata storage. Designed for reproducibility and portability, OpenMRF enables easy deployment of MRF protocols across multiple scanner platforms, including Siemens, GE, Philips and United Imaging systems.

We also provide a separate [`openmrf-publications`](https://github.com/OpenMRF/openmrf-publications) repository that contains the exact sequences and reconstruction scripts that were used to obtain the results presented in OpenMRF-related publications. 

## MRF IP Notice

Magnetic Resonance Fingerprinting (MRF) technology implemented in parts of the OpenMRF repositories is protected intellectual property owned by **Case Western Reserve University (CWRU)**. The underlying methods and related technology are subject to patent protection.

MRF is protected by the following foundational patents:

- **United States:** 8,723,518  
- **United States:** 10,241,174  
- **United States:** 10,416,259  
- **United States:** 10,627,468  
- **Europe:** EP 2897523  
- **Japan:** 6557710  
- **South Korea:** 10-1674848  
- **China:** ZL2013800592667 

The foundational scientific publication describing this technology is:

Ma D, Gulani V, Seiberlich N, Liu K, Sunshine JL, Duerk JL, Griswold MA.  
**Magnetic resonance fingerprinting.**  
*Nature.* 2013 Mar 14;495(7440):187–192.  
doi: https://doi.org/10.1038/nature11971

Use of the MRF-specific source code and associated software components contained in the respective OpenMRF repository is governed by a separate **End User License Agreement (EULA)**. The MRF technology remains the property of Case Western Reserve University and is provided subject to the terms and conditions defined in the applicable EULA.

By accessing or using the MRF functionality provided in OpenMRF, users acknowledge and agree to comply with the terms described in the applicable EULA.

<br><br>
<div style="text-align:center">
  <img src="assets/OpenMRF_banner.png" alt="OpenMRF banner">
</div>