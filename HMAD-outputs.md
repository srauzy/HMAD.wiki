## Folder "OPENFACE/tables"

### The table `itdcomplete.txt`

The `itdcomplete.txt` table is created from the `csv` `OpenFace` output file (hereafter `ofo.csv`, see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format)) during the call to the function `lpl.R.dev.hmad.createHeadModelAndResiduals(TRACKING_SOFTWARE, PROJECT_NAME)`. Each line of the table corresponds to a frame of the video treated. The columns of the `itdcomplete.txt` table are:
* **frame**: The video frame index (starting from 1). That is a clone of the `ofo.csv` **frame** column.
* **time**: The corresponding time in seconds (starting from 0). That is a clone of the `ofo.csv` **timestamp** column.
* **timem** and **times**: the column **time** transformed in minutes en seconds (e.g. time=100 s -> timem=1 mn; times=40 s)
* **confidence**: The confidence level (from 0 to 1) for landmarks detection (see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format)). That is a clone of the `ofo.csv` **confidence** column.
* **pitch**, **yaw** and **roll**: The pitch, yaw and roll angle in degrees characterizing the head pose. They are obtained from the `ofo.csv` columns **pose_Rx**, **pose_Ry** and **pose_Rz** by the formula: pitch = - pose_Rx/alpha; yaw = pose_Ry/alpha and roll = pose_Rz/alpha with alpha=2&times;pi/360.

* **MOx** and **MOy**: The mean location of the head in pixels along the x-axis and the y-axis. They are obtained from the `ofo.csv` columns **pose_Tx**, **pose_Ty** and **pose_Tz** by the formula: MOx = fx&times;pose_Tx/pose_Tz + cx and MOy = fy&times;pose_Ty/pose_Tz + cy with (fx, fy) the focal length parameters and (cx, cy) the optical center parameters of the camera.



### The table `audf.txt`
