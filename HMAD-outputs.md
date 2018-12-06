## Folder "OPENFACE/tables"

### The table `itdcomplete.txt`

The `itdcomplete.txt` table is created from the `csv` `OpenFace` output file (hereafter `ofo.csv`, see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format)) during the call to the function `lpl.R.dev.hmad.createHeadModelAndResiduals(TRACKING_SOFTWARE, PROJECT_NAME)`. Each line of the table corresponds to a frame of the video treated. The columns of the `itdcomplete.txt` table are:
* **frame**: The video frame index (starting from 1). That is a clone of the `ofo.csv` **frame** column.
* **time**: The corresponding time in seconds (starting from 0). That is a clone of the `ofo.csv` **timestamp** column.
* **timem** and **times**: the column **time** transformed in minutes en seconds (e.g. time=100 s -> timem=1 mn; times=40 s)
* **confidence**: The confidence level (from 0 to 1) for landmarks detection (see the [OpenFace ouput description](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Output-Format))
* **pitch**, **yaw** and **roll*: The pitch, yaw and roll angle in corresponding time in seconds (starting from 0). That is a clone of the `ofo.csv` **timestamp** column.

### The table `audf.txt`
