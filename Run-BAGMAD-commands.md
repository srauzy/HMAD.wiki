The `BAGMAD` acronym stands for Blink And Gaze Movements Automatic Detection. The `BAGMAD`  `R` scripts allow to create from a video record an automatic annotation of eye blinks activity and gaze direction annotation. The gaze direction annotation propose two labels : "eye contact" when the locutor looks in the direction of the locutor and "no eye contact" when he looks away.

We explain how to run `BAGMAD` `R` scripts and the outputs they produce. It is assumed that you have already created a project corresponding to your video file and that you have performed the three steps described page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands). 

The `BAGMAD` commands are presented below. You will also find them in the `R` script file `HMADcommands.R` located in your `HMAD-master` directory.

# Automatic annotations of the eye blinks and gaze direction

It is assumed that you have started a `R` or `RStudio` console, that you have already initialized `HMAD` paths and variables in the `R` environment, that you have created the video project, the OpenFace output and created the table of residuals (step 1 to 3 of the page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands)). In particular, the R object `hmad_object` exists because you already typed: 

> hmad_object <- lpl.R.dev.hmad.hmadObject.createDefaultHmadObject(HMAD_DIRECTORY, PROJECT_NAME, verbose)

If you have done all the job in a previous `R` session, that is also the command to type for loading the data in the `hmad_object` R object. In that case you will have to define the variables `HMAD_DIRECTORY`, `TRACKING_SOFTWARE` and `PROJECT_NAME` as explained page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands).

### Compute the automatic blinks and gaze annotations and create output tables

In order to annotate the video with blinks and gaze annotations, you need first to instantiate the 'media_file' variable which is the path of the video file. If your media file is in the default directory, you can retrieve its path by typing: 

> PROJECT_DIRECTORY <- paste(HMAD_DIRECTORY, "projects", PROJECT_NAME, sep="/");

> extension <- "mp4"; # The extension of your video file

> media_file <- lpl.R.dev.hmad.hmadObject.getVideoFile(PROJECT_DIRECTORY, extension);

Then type in the `R` console:

> bmad <- lpl.R.dev.hmad.bagmadObject.createDefaultBagmadObject(HMAD_DIRECTORY, PROJECT_NAME, hmad_object, media_file, verbose); 

The command generates 3 output files in the "projects/PROJECT_NAME/OPENFACE" folder:

* In the subfolder "bagmad/tables", the file `bmad.txt` contains a table of time intervals (with boundaries column **tmin** an column **tmax** in seconds) annotated with the eye blink intervals. There is two labels for the **blink** column, **B** for the regular eye blinks, **P** if the pitch angle of the head is too negative (`pitch < - 25 degrees`) and that it is likely that OpenFace detects a false positive blink.

* In the subfolder "bagmad/tables", the file `gmad.txt` contains a table of time intervals (with boundaries column **tmin** an column **tmax** in seconds) annotated with the gaze status, **eye contact** when the locutor looks in the the direction of the interlocutor and **no eye contact** when he looks away. 

* In the subfolder "bagmad/result", the file `bagmad.eaf` contains two tiers (in the 'eaf' format) which allows to visualize and edit the `BAGMAD` automatic annotations through the `ELAN` software. 