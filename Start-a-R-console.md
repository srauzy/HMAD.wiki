### Step 1: Specify the path of the `HMAD` directory
Once you have started a `R` or `RStudio` console, you need to specify the path of the working directory (the path of the `HMAD` directory you installed on your computer, e.g. "C:/Users/rauzy/Desktop/HMAD" on a Windows system). Type in the `R` console:
> `HMAD_DIRECTORY <- "C:/Users/rauzy/Desktop/HMAD";`

> `setwd(HMAD_DIRECTORY);`

Note that the file separator symbol in `R` writes `/` whatever the system (Windows, Unix/Linux or Apple).

### Step 2: Load `R` sources and packages for the `HMAD` project
Load the sources and `R` packages of the project by typing in the `R` console:
> `source("sourceR/loadSourcesAndPackages.R");`

### Step 3: Define the software used to track the face
Define the tracking software and the path of the folder where executable files are installed. For `OpenFace`, type:
oad the sources and R packages of the project by typing in the `R` console:
> `TRACKING_SOFTWARE <- "OPENFACE";`

> `OPENFACE_DIRECTORY <- "C:/Users/rauzy/Desktop/OpenFace_2.0.5_win_x86";`