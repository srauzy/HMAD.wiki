# HMAD installation
The script and source codes of the `HMAD` project are written in `R`. So to some extents, there is no specific installation procedure. What you have to do is to download the `HMAD` scripts and data files structured and zipped in the `HMAD-master` folder and unzip it somewhere on your computer (for example on your "Desktop"). 

Download the zipped folder [HMAD-master.zip](https://github.com/srauzy/HMAD/archive/master.zip)

It is hereafter assumed that the unzipped version of the `HMAD-master` folder is installed somewhere on your computer (e.g. "C:/Users/rauzy/Desktop/HMAD-master" on a Windows system). You also need to perform the third-party installations below. 
    
# Third-party installations

The script and source codes of The `HMAD` project are written in `R`. You will thus need the [R software](https://www.r-project.org/) to be installed in order to run `HMAD` scripts. A second point is that the `HMAD` scripts are an additional layer to face tracking softwares which analyze the raw video signal and perform facial landmark detection. You will need to install one of these solutions (herein the [OpenFace toolkit](https://github.com/TadasBaltrusaitis/OpenFace/wiki)).   

## OpenFace installation

Download and install the [OpenFace toolkit](https://github.com/TadasBaltrusaitis/OpenFace/wiki) corresponding to your Operating System.

### Windows OS:
Please follow the instructions given by Tadas Baltrušaitis on the [OpenFace Windows installation](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Windows-installation) page.

We checked the installation procedure for the 32-bits binaries on Windows 10; everything worked fine for us.

During the installation, you will have to download additional model files. This can be done by executing the `download_models.ps1` PowerShell script, see the [OpenFace Model download](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Model-download) page. For user not familiar to Windows commands line, the download procedure requires to open a `cmd.exe` console, to move to the OpenFace folder you unzipped  (make use of the change directory command `cd` for example), and to execute the command line:

`powershell -executionpolicy bypass -File download_models.ps1`

Please wait… It will take some amount of time to request and download the data… 

The OpenFace executable binaries in the OpenFace folder are ready to run! You can test the installation by launching the command line: 

`FeatureExtraction.exe -f "samples/changeLighting.wmv" –verbose`


### Unix/Linux OS:

Please follow the instructions given by Tadas Baltrušaitis on the [OpenFace Unix/Linux installation](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Unix-installation) page.

We have not checked the Unix installation of OpenFace. If your installation is successfull, it is expected that you can execute from the OpenFace directory the commmand:

`./build/bin/FeatureExtraction -f "samples/changeLighting.wmv" –verbose`

### Mac OS:

Please follow the instructions given by Tadas Baltrušaitis on the [OpenFace Mac installation](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Mac-installation) page.

We have not checked the Mac installation of OpenFace. If your installation is successfull, it is expected that you can execute from the OpenFace directory the commmand:

`./build/bin/FeatureExtraction -device 0 -f "samples/changeLighting.wmv" –verbose`

## R installation
The `HMAD` project is written in `R`, a free software environment for statistical computing and graphics. The [R software](https://www.r-project.org/) is available for UNIX/Linux platforms, Windows and MacOS. To download and install `R`, please visit the [Download R](https://cran.r-project.org/) page and follow the instruction corresponding to your Operating System. The `HMAD` command lines execute from the `R` console. 

### RStudio installation
While the `R` console is sufficient for executing the `HMAD` scripts, you may prefer to use a more friendly environnement such as `RStudio`. You can download a free version of `RStudio Desktop (Open Source Licence)` on the [RStudio download](https://www.rstudio.com/products/rstudio/download/) page.