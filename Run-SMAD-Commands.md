The `SMAD` acronym stands for Smile Movements Automatic Detection. The `SMAD`  `R` scripts allow to create from a video record an automatic annotation of smile activity following the SIS system (Smiling Intensity Scale, Gironzetti et al. (2016)). The SIS system proposes 5 levels of annotation, from no-smiling facial expression (level S0) to laughing smile (S4). 

We explain how to run `SMAD` `R` scripts and the outputs they produce. It is assumed that you have already created a project corresponding to your video file and that you have performed the three steps described page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands). 

The `SMAD` commands are presented below. You will also find them in the `R` script file `HMADcommands.R` or `SMADcommands.R` located in your `HMAD-master` directory.

# Automatic annotations of the smile activity

It is assumed that you have started a `R` or `RStudio` console, that you have already initialized `HMAD` paths and variables in the `R` environment, that you have created the video project, the OpenFace output and created the table of residuals (step 1 to 3 of the page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands)). In particular, the two data frames `df` and `audf` exist because you already typed: 

> df <- lpl.R.dev.hmad.createHeadModelAndResiduals(TRACKING_SOFTWARE, PROJECT_NAME);

> audf <- lpl.R.dev.hmad.createActionUnitTable(TRACKING_SOFTWARE, PROJECT_NAME);

If you have done all the job in a previous `R` session, that is also the command to type for loading the data in the the two data frames `df` and `audf`. In that case you will have to define the variables `HMAD_DIRECTORY`, `TRACKING_SOFTWARE` and `PROJECT_NAME` as explained page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands).

### Compute the automatic smile annotations and create output tables

In order to annotate the video with SIS automatic annotations, type in the `R` console:

> smad <- lpl.R.dev.smad.computeSMAD(TRACKING_SOFTWARE, PROJECT_NAME, df, audf);

This command generates an output file in the "projects/PROJECT_NAME/OPENFACE" folder:

* In the subfolder "smile14/tables", the file `smad.txt` which contains a table of time intervals (with boundaries column **tmin** an column **tmax** in seconds) annotated from class **S0** to **S4** (column **smile14**) encoding the level of smile on the SIS scale. Class **X** traces time areas where the video signal is not good enough for achieving any detection.

### Create an `ELAN` `eaf` format ouput

To create the `ELAN` `eaf` annotations file, first define the following parameters and file names by typing:

> MEDIA_FILE_NAME <- lpl.R.dev.ebmad.getVideoFileNameWithRegex(PROJECT_NAME, "mp4");

> VIDEO_MIME_TYPE <- lpl.R.dev.ebmad.getElanMimeTypeWithRegex(PROJECT_NAME, "mp4");

> EAF_ANNOTATION_FILE_NAME <- lpl.R.dev.smad.getDefaultAnnotationFileName();

And type afterwards the command:

> lpl.R.dev.smad.createElanEAFFile(TRACKING_SOFTWARE, PROJECT_NAME, MEDIA_FILE_NAME, EAF_ANNOTATION_FILE_NAME, VIDEO_MIME_TYPE);

It will create an `eaf` file in the directory "projects/PROJECT_NAME/OPENFACE/smile14/result" which allows to visualize and edit the `SMAD` automatic annotations through the `ELAN` software (as illustrated by the example below). 

<img src="https://github.com/srauzy/HMAD/blob/master/images/ElanS14ex1.png" alt="ElanSMADExample" height="430px"/> 