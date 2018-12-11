## Folder "OPENFACE/tables"

### The table `itdcomplete.txt`

The `itdcomplete.txt` table is created from the `csv` `OpenFace` output file (hereafter `ofo.csv`, see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format)) during the call to the function `lpl.R.dev.hmad.createHeadModelAndResiduals(TRACKING_SOFTWARE, PROJECT_NAME)`. Each line of the table corresponds to a frame of the video treated. The columns of the `itdcomplete.txt` table are:
* **frame**: The video frame index (starting from 1). That is a clone of the `ofo.csv` **frame** column.
* **time**: The corresponding time in seconds (starting from 0). That is a clone of the `ofo.csv` **timestamp** column.
* **timem** and **times**: the column **time** transformed in minutes en seconds (e.g. time=100 s -> timem=1 mn; times=40 s)
* **confidence**: The confidence level (from 0 to 1) for landmarks detection (see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format)). That is a clone of the `ofo.csv` **confidence** column.
* **pitch**, **yaw** and **roll**: The pitch, yaw and roll angle in degrees characterizing the head pose. They are obtained from the `ofo.csv` columns **pose_Rx**, **pose_Ry** and **pose_Rz** by the formula: **pitch = - pose_Rx/alpha**; **yaw = pose_Ry/alpha** and **roll = pose_Rz/alpha** with **alpha=2&times;pi/360**.

* **MOx** and **MOy**: The mean location of the head in pixels along the x-axis and the y-axis. They are obtained from the `ofo.csv` columns **pose_Tx**, **pose_Ty** and **pose_Tz** by the formula: **MOx = fx&times;pose_Tx/pose_Tz + cx** and **MOy = fy&times;pose_Ty/pose_Tz + cy** with **(fx, fy)** the focal length parameters and **(cx, cy)** the optical center parameters of the camera.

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
<br> with **hmXi**, **hmYi** and **hmZi** the 3D coordinates of the landmark **i** given by the Head Model. Note that the indexes start from 1 and so are shifted if compared with the ones of the `ofo.csv` columns.

### The table `audf.txt`
