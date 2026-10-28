## `HMAD` project: Automatic Detection of Head Movements and Internal Facial Movements

**Author:** Stéphane Rauzy, Aix Marseille University & CNRS, Laboratoire Parole et Language, Aix-en-Provence, France
<br> **Scientific contributors:** Mary Amoyal (LPL, AMU), Auriane Boudin (LPL, AMU), Aurélie Goujon (LPL, AMU), Stéphane Rauzy (LPL, CNRS & AMU)

The main objective of the `HMAD` project is to provide `R` scripts allowing to detect automatically head and facial movements from a video record. 

The `HMAD` project makes use of existing solutions such the [OpenFace toolkit](https://github.com/TadasBaltrusaitis/OpenFace/wiki) proposed by Tadas Baltrušaitis in order to analyze the video signal, track the face, provide head pose estimation, perform facial landmark detection, facial action unit recognition, and eye-gaze estimation. 

The `R` scripts of the `HMAD` project are therefore an additional layer which propose automatic tools for specific head or facial movements detection task (e.g. eyebrows raising and frowning actions, smiles annotation on the Smiling Intensity Scale ...).

This wiki is organized as follows: 

* The way to install `HMAD` `R` scripts and to proceed to third-party installations (the [R software](https://cran.r-project.org/) and the [OpenFace toolkit](https://github.com/TadasBaltrusaitis/OpenFace/wiki)) is described in the [[HMAD installation]] page. 

* How to run `HMAD` script commands from an `R` console is explained page [[Run HMAD commands]] and the description of the resulting HMAD outputs can be found page [[HMAD outputs]].

* How to run `EBMAD` scripts, which perform an automatic annotation of eyebrows movements (raise and frown) and create for example `eaf` output file format editable with the `ELAN` software, is presented page [[Run EBMAD commands]].

* How to run `SMAD` scripts, which perform an automatic annotation of smiles activity following the SIS system (Smiling Intensity Scale, Gironzetti et al. (2016)). The SIS system proposes 5 levels of annotation, from no-smiling facial expression (level S0) to laughing smile (S4). The `SMAD` scripts allow also to create  `eaf` output file format editable with the `ELAN` software. `SMAD` scripts are presented page [[Run SMAD commands]].

* How to run `BAGMAD` scripts, which perform an automatic annotation of eye blinks and gaze direction (i.e. whether the locutor is looking in the direction of the interlocutor or away) by using the AU45 action unit and gaze direction information provided by OpenFace. The `BAGMAD` scripts allow you to create  `eaf` output file format editable with the `ELAN` software. `BAGMAD` scripts are presented page [[Run BAGMAD commands]].

<img src="https://github.com/srauzy/HMAD/blob/master/images/OFtrack2.png" alt="OpenFaceVideo" height="130px"/> <img src="https://github.com/srauzy/HMAD/blob/master/images/lmopenfaceYM1.jpg" alt="HeadModel" height="130px"/> <img src="https://github.com/srauzy/HMAD/blob/master/images/hmad_bpryL.jpg" alt="boxplotResiduals" height="130px"/> <img src="https://github.com/srauzy/HMAD/blob/master/images/hmad_AD_elan_1c.jpg" alt="ElanHMADAnnotation" height="130px"/>

### Citations

If you make use of any part of the `HMAD` project source codes or results, please report the present url, i.e.  https://github.com/srauzy/HMAD, and cite the following references:

Stéphane Rauzy and Aurélie Goujon, 2018, _Automatic annotation of facial actions from a video record: The case of eyebrows raising and frowning_, proceedings of the Workshop on Affects, Compagnons Artificiels et Interactions, WACAI 2018, Porquerolles, France. [⟨hal-01769684⟩](https://hal.archives-ouvertes.fr/hal-01769684)

Stéphane Rauzy and Mary Amoyal, 2023, _Automatic tool to annotate smile intensities in conversational face-to-face interactions_, Gesture, Volume 21 (Issue 2-3), pp. 320-364. [⟨10.1075/gest.22012.rau⟩](https://dx.doi.org/10.1075/gest.22012.rau) [⟨hal-04194987⟩](https://hal.science/hal-04194987)

For the [`OpenFace` toolkit](https://github.com/TadasBaltrusaitis/OpenFace/wiki), please cite:

Tadas Baltrušaitis, Amir Zadeh, Yao Chong Lim, and Louis-Philippe Morency, 2018, _OpenFace 2.0: Facial Behavior Analysis Toolkit_, proceedings of the IEEE International Conference on Automatic Face and Gesture Recognition, 2018. ([OpenFace citation page](https://github.com/TadasBaltrusaitis/OpenFace/wiki#citation))

And  for the [`R` software](https://www.r-project.org/):

R Core Team, 2018, _R: A Language and Environment for Statistical Computing_, R Foundation for Statistical Computing, Vienna, Austria, 2018.





