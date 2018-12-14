## `HMAD` project: Automatic Detection of Head Movements and Internal Facial Movements

**Author:** Stéphane Rauzy, Laboratoire Parole et Language, CNRS & AMU, Aix-en-Provence, France

The main objective of the `HMAD` project is to provide `R` scripts allowing to detect automatically head and facial movements from a video record. 

The `HMAD` project makes use of existing solutions such the [OpenFace toolkit](https://github.com/TadasBaltrusaitis/OpenFace/wiki) proposed by Tadas Baltrušaitis in order to analyze the video signal, track the face, provide head pose estimation, perform facial landmark detection, facial action unit recognition, and eye-gaze estimation. 

The `R` scripts of the `HMAD` project are therefore an additional layer which propose automatic tools for specific head or facial movements detection task (e.g. eyebrows raising and frowning actions, ...).

This wiki is organized as follows. The way to install `HMAD` `R` scripts and to proceed to third-party installations (the [R software](https://cran.r-project.org/) and the [OpenFace toolkit](https://github.com/TadasBaltrusaitis/OpenFace/wiki)) is described in the [[HMAD installation]] page. How to run `HMAD` script commands from an `R` console is explained page [[Run HMAD commands]]. The description of the resulting HMAD outputs can be found page [[HMAD outputs]].

<img src="https://github.com/srauzy/HMAD/blob/master/images/OFtrack2.png" alt="OpenFaceVideo" height="150px"/> <img src="https://github.com/srauzy/HMAD/blob/master/images/lmopenfaceYM1.jpg" alt="HeadModel" height="150px"/> <img src="https://github.com/srauzy/HMAD/blob/master/images/hmad_AD_elan_1c.jpg" alt="ElanHMADAnnotation" height="150px"/>







