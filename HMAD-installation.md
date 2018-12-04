# HMAD installation
The script and source codes of the `HMAD` project are written in `R`. So to some extents, there is no specific installation procedure. What you have to do is to download the zipped HMAD folder and unzip it somewhere on your computer (e.g. on the "Desktop" for example). 

[HMAD-master](https://github.com/srauzy/HMAD/archive/master.zip)


Mac : build/bin/FeatureExtraction -device 0

https://github.com/TadasBaltrusaitis/OpenFace/wiki/Unix-Installation
UNix/Linux : ./bin/FeatureExtraction

# Third-party installations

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
https://github.com/TadasBaltrusaitis/OpenFace/wiki/Unix-installation

### Mac OS:
https://github.com/TadasBaltrusaitis/OpenFace/wiki/Mac-installation

## R installation
Download the [R software](https://cran.r-project.org/)

### RStudio installation
Download [RStudio Desktop (Open Source Licence)](https://www.rstudio.com/products/rstudio/download/)