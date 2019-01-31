The `EBMAD` acronym stands for EyeBrows Movements Automatic Detection. The `EBMAD`  `R` scripts provided herein are thus specialized for eyebrows movements detection task. Two actions are considered: Eyebrows raising and eyebrows frowning. 

We explain how to run `EBMAD` `R` scripts and the outputs they produce. It is assumed that you have already created a project corresponding to your video file and that you have performed the three steps described page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands). 

The `EBMAD` commands are presented below. You will also find them in the `R` script file `HMADcommands.R` located in your `HMAD-master` directory.

# Automatic annotations of the eyebrows movements

It is assumed that you have started a `R` or `RStudio` console, that you have already initialized `HMAD` paths and variables in the `R` environment, that you have created the video project, the OpenFace output and created the table of residuals (step 1 to 3 of the page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands)). In particular, the data frame `df` exists because you already typed: 

> df <- lpl.R.dev.hmad.createHeadModelAndResiduals(TRACKING_SOFTWARE, PROJECT_NAME);

If you have done all the job in a previous `R` session, that is also the command to type for loading the data in the the data frame `df`. In that case you will have to define the variables `HMAD_DIRECTORY`, `TRACKING_SOFTWARE` and `PROJECT_NAME` as explained page [Run `HMAD` commands](https://github.com/srauzy/HMAD/wiki/Run-HMAD-commands).

### Compute the automatic annotations and create output tables

In order to annotate the video with eyebrows movements annotations, type in the `R` console:

> ebmdf <- lpl.R.dev.ebmad.computeEBMAD(TRACKING_SOFTWARE, PROJECT_NAME, df);

This command generates output files in the "projects/PROJECT_NAME/OPENFACE" folder:

* In the subfolder "EBMAD/tables", the files `ebfmad.txt`, `ebrmad.txt` and `ebmad.txt` which contains a table of time intervals (with boundaries column **tmin** an column **tmax** in seconds) annotated from class **A** to **E** (column **class**) encoding the confidence in predicting the presence of an eyebrows movement. Class **A** stands for high probability of presence, decreasing to **E** for more uncertain prediction. Class **N** is associated with time area where the probability to observe an eyebrows movement is low and class **X** traces time areas where the video signal is not good enough for achieving any detection. When a prediction is done (classes **A** to **E** annotations), the type of eyebrows movement is also given (label **Raise** or **Frown** in the **ebmotion** column).

* In the subfolder "EBMAD/tables", the files `dfwcebf.txt` and `dfwcebr.txt` contains the wavelet coefficients respectively for the `frown` and the `raise` functions.

* In the subfolder "EBMAD/tables", the files `df1Dqfebf.txt` and `df1Dqfebr.txt` contains the model of noise coefficients in the wavelets space respectively for the `frown` and the `raise` functions.

* In the subfolder "result", the file `ebmaddescription.html` summarizes as an `html` table the characteristics of the automatic annotations obtained.

### Create an `ELAN` `eaf` format ouput

To create the `ELAN` `eaf` annotations file, first define the following parameters and file names by typing:

> MEDIA_FILE_NAME <- lpl.R.dev.ebmad.lpl.R.dev.ebmad.getVideoFileName(PROJECT_NAME);

> VIDEO_MIME_TYPE <- lpl.R.dev.ebmad.getElanMimeType(PROJECT_NAME);

> type <- "RAISE_AND_FROWN";

> EAF_ANNOTATION_FILE_NAME <- lpl.R.dev.ebmad.getDefaultAnnotationFileName(type);

And type afterwards the command:

> lpl.R.dev.ebmad.createElanEAFFile(type, TRACKING_SOFTWARE, PROJECT_NAME, MEDIA_FILE_NAME, EAF_ANNOTATION_FILE_NAME, VIDEO_MIME_TYPE);

It will create an `eaf` file in the directory "projects/PROJECT_NAME/OPENFACE/result" which allows to visualize and edit the `HMAD` automatic annotations through the `ELAN` software (as illustrated by the example below). 

<img src="https://github.com/srauzy/HMAD/blob/master/images/hmad_AD_elan.jpg" alt="OpenFaceVideo" height="430px"/> 
