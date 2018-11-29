
# The three steps for running `HMAD` in `R`:
* [Initialize the various directory paths](https://github.com/srauzy/HMAD/wiki/Run-HMAD-command-in-R/_edit#step-1-initialize-directory-paths)
* [Create a new project and run `OpenFace` on the video file](https://github.com/srauzy/HMAD/wiki/Run-HMAD-command-in-R/_edit#step-2-create-a-new-project-and-run-openface-on-the-video-file)
* [Run `HMAD` commands on the `OpenFace` output](https://github.com/srauzy/HMAD/wiki/Run-HMAD-command-in-R/_edit#step-3-run-hmad-commands-on-the-openface-output)

# Step 1: Initialize directory paths

### 1.1. Specify the path of the `HMAD` directory
Once you have started a `R` or `RStudio` console, you need to specify the path of the working directory (the path of the `HMAD` directory you installed on your computer, e.g. "C:/Users/rauzy/Desktop/HMAD" on a Windows system). Type in the `R` console:
> `HMAD_DIRECTORY <- "C:/Users/rauzy/Desktop/HMAD";`

> `setwd(HMAD_DIRECTORY);`

Note that the file separator symbol in `R` writes `/` whatever the system (Windows, Unix/Linux or Apple).

### 1.2. Load `R` sources and packages for the `HMAD` project
Load the sources and `R` packages of the project by typing in the `R` console:
> `source("sourceR/loadSourcesAndPackages.R");`

### 1.3. Define the software used to track the face
Define the tracking software and the path of the folder where executable files are installed. For example, if you installed `OpenFace` in the folder "C:/Users/rauzy/Desktop/OpenFace_2.0.5_win_x86", type:
> `TRACKING_SOFTWARE <- "OPENFACE";`

> `OPENFACE_DIRECTORY <- "C:/Users/rauzy/Desktop/OpenFace_2.0.5_win_x86";`

# Step 2: Create a new project and run `OpenFace` on the video file

### 2.1. Define the project name
Each video file to treat will be associated to a project. To define the project name (e.g. "MY_PROJECT", please use capital letters), type:
> `PROJECT_NAME <- "MY_PROJECT";`

You can retrieve the list of existing projects by typing:
> `lpn <- printProjectNames();`

If you want to create a new project, feed the variable `PROJECT_NAME` with the new project name (e.g. "MY_NEW_PROJECT"): 
> `PROJECT_NAME <- "MY_NEW_PROJECT";`

and type in the `R` console:
> `lpl.R.dev.hmad.createNewProject(TRACKING_SOFTWARE, PROJECT_NAME);`

The command creates a new folder in the `HMAD` directory of path "projects/PROJECT_NAME". It is asked afterwards to copy or drop the video file corresponding to the project at the root of this folder.

If you wish to remove/delete a project, please remove manually the corresponding folder in the "projects" directory.

# Step 3: Run `HMAD` commands on the `OpenFace` output
