## Folder "OPENFACE/tables"

### The table `itdcomplete.txt`

The `itdcomplete.txt` table is created from the `csv` `OpenFace` output file (hereafter `ofo.csv`, see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format)) during the call to the function `lpl.R.dev.hmad.createHeadModelAndResiduals(TRACKING_SOFTWARE, PROJECT_NAME)`. Each line of the table corresponds to a frame of the video treated. The columns of the `itdcomplete.txt` table are:
* **frame**: The video frame index (starting from 1). That is a clone of the `ofo.csv` **frame** column.
* **time**: The corresponding time in seconds (starting from 0). That is a clone of the `ofo.csv` **timestamp** column.
* **timem** and **times**: the column **time** transformed in minutes en seconds (e.g. time=100 s -> timem=1 mn; times=40 s)
* **confidence**: The confidence level (from 0 to 1) for landmarks detection (see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format)). That is a clone of the `ofo.csv` **confidence** column.
* **pitch**, **yaw** and **roll**: The pitch, yaw and roll angle in degrees characterizing the head pose. They are obtained from the `ofo.csv` columns **pose_Rx**, **pose_Ry** and **pose_Rz** by the formula: **pitch = - pose_Rx/alpha**; **yaw = pose_Ry/alpha** and **roll = pose_Rz/alpha** with **alpha=2&times;pi/360**.

* **MOx** and **MOy**: The mean location of the head in pixels along the x-axis and the y-axis. They are obtained from the `ofo.csv` columns **pose_Tx**, **pose_Ty** and **pose_Tz** by the formula: **MOx = fx&times;pose_Tx/pose_Tz + cx** and **MOy = fy&times;pose_Ty/pose_Tz + cy** with **(fx, fy)** the focal length parameters and **(cx, cy)** the optical center parameters of the camera which are given in the [camera_floc.txt](https://github.com/srauzy/HMAD/wiki/HMAD-outputs/_edit#the-file-camera_floctxt) table.

* **vM01x** to **vM68x** and **vM01y** to **vM68y**: The location (in pixels) of the 68 `OpenFace` facial landmarks along the x-axis and the y-axis with respect to the mean head location **MOx** and **MOy**. They are obtained from the `ofo.csv` columns **x_0** to **x_67** and **y_0** to **y_67**, for a given landmark index **i**, by the formula: **vMix = x_(i-1) - MOx** and **vMix = y_(i-1) - MOy** (e.g. **vM17x = x_16 - MOx**). Note that the indexes start from 1 and so are shifted if compared with the ones of the `ofo.csv` columns.

* **S**: The scale factor, which measures the depth of the head along the z-axis. The average of scale parameter **S** equals unity on the video duration, **S > 1** means that the head is closer than the average depth. The scale parameter is obtained from the `ofo.csv` column **pose_Tz** following: **S = pose_Tz/meanTz** with **meanTz = mean(pose_Tz)**.

* **label**: The categorial parameter **label** encodes the specific geometry of the head detection conditions along the video:
<ul>
<ul>
<li> <b>label = N</b>: Frames with no signal or with low confidence level of detection for the head (<b>confidence < 0.8</b>)</li>
<li><b>label = S</b>: Frames with to high or too low scale parameter <b>S</b> (at 3 &sigma;)  </li>
<li><b>label = P</b>: Frames far away from the optical camera center (at 3 &sigma;)  </li></li>
<li><b>label = L</b>: Frames far away from the frontal position (30 degrees away from 0 for the pitch, roll or yaw angles)  </li>
<li><b>label = Y</b>: Frames which eventually enter the computation of the Head Model </li>
</ul>
</ul>

* **rP01x** to **rP68x** and **rP01y** to **rP68y**: The residuals of the 68 `OpenFace` facial landmarks projected along the x-axis and the y-axis of the x-y frontal plane dynamically moving with the face. 
<br> They are obtained from the `ofo.csv` columns **X_0** to **X_67** and **Y_0** to **Y_67**, for a given landmark index **i**, by the set of formula: 
<br> **uobs = X_(i-1) - pose_Tx**
<br> **vobs = -Y_(i-1) + pose_Ty**
<br> **Xobs = (cxx - cxz&times;czx/czz)&times;uobs + (cxy - cxz&times;czy/czz)&times;vobs** 
<br> **Yobs = (cyx - cyz&times;czx/czz)&times;uobs + (cyy - cyz&times;czy/czz)&times;vobs** 
<br> where **cxx**, **cxy**, **cxz**, **cyx**, **cyy**, **cyz**, **czx**, **czy** and **czz** are the 9 coefficients of **R<sup>-1</sup>**, the inverse of the rotation matrix **R = Rx&times;Ry&times;Rz**, and:
<br> **rPix = Xobs - hmXi + cxz/czz&times;hmZi**
<br> **rPiy = Yobs - hmYi + cyz/czz&times;hmZi** 
<br> with **hmXi**, **hmYi** and **hmZi** the 3D coordinates in the Head Rest Frame of the landmark **i** given by the Head Model (see next section, the [Head Model table](https://github.com/srauzy/HMAD/wiki/HMAD-outputs#the-head-model-table-dhmttxt)). Note that the indexes start from 1 and so are shifted if compared with the ones of the `ofo.csv` columns.

* The **error amplitude eaX and eaY**: The error amplitude on the **X** and **Y** axis in the Head Rest Frame due to the projection effect (normalized to **eaX = eaY = 1** for a frontal pose).

* The **global dispersion estimate gde**: For each frame, the global average dispersion of the residuals over X and Y axis.

### The file `camera_floc.txt`

The `camera_floc.txt` table contains computed values for the focal length of the camera (in pixels on the x-axis **fx** and the y-axis **fy**), the position in pixels of the camera optical center on the x-axis **cx** and the y-axis **cy** and the mean distance in millimeters between the camera and the head **mZ** (along the z-axis).

### The table `audf.txt`

The `audf.txt` file table contains for each video frames the 17 AU intensity measurements and 18 detection measurements proposed by `OpenFace` (see [OpenFace ouput csv file](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format#csv-file) for a complete description of these quantities). The first column **time** is the video frame timestamp in seconds.

## Folder "OPENFACE/model"

### The Head Model table `dhmt.txt`

The Head Model `dhmt.txt` table gives the 3-Dimensional positions of the facial landmarks in millimeters. They are obtained from the `csv` `OpenFace` output file (hereafter `ofo.csv`, see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format)) by first computing 
the facial landmark residuals in world coordinates:
<br> **wPix = X_(i-1) - pose_Tx**, **wPiy = -Y_(i-1) + pose_Ty** and  **wPiz = -Z_(i-1) + pose_Tz**
<br> Applying them in a second step the correction **R<sup>-1</sup>**, the inverse of the rotation matrix **R = Rx&times;Ry&times;Rz** in order to work in the Head Rest Frame:
<br> **(rPix, rPiy, rPiz) = R<sup>-1</sup>(wPix, wPiy, wPiz)**
and at last applying a linear regression with a null slope on each **rPix**, **rPiy** and **rPiz** to obtain the 3D coordinates of the landmarks in the Head Rest Frame and the standard error associated with each estimate. You will find these estimates in  `dhmt.txt` file table.
<br> Note that the estimate of landmark positions have been obtained on a filtered subset of the video frames fulfilling the **label = "Y"** criterion (see [previous section](https://github.com/srauzy/HMAD/wiki/HMAD-outputs/_edit#the-table-itdcompletetxt)).

<img src="https://github.com/srauzy/HMAD/blob/master/images/landmarks.png" alt="OpenFaceLandmark"/> 

<br> **Figure**: Example of the X-Y projection of the Head Model and the related landmark indexes 

### The internal facial resisuals dispersion table `rrsdt.txt`

For each landmarks, the `rrsdt.txt` file table contains the standard dispersion in millimeters of the projected residuals. They account for errors in the estimates (noise, bad evalutation of pose angles along time, ...) as well as the true dispersion created by the internal facial movements (movements of the lips, eyebrows, etc).

## Folder "OPENFACE/result"

### The HTML file `description.html`

The HTML file `description.html` can be opened with your browser and summarize the main characteristics of the video treated: paths and filenames of the outputs, number of video frames, duration... It will also summarize the quality and geometry of the video (see the description of the column **label** above), the head dimension in millimeters, the standard deviation of the internal facial residuals movements, ... 