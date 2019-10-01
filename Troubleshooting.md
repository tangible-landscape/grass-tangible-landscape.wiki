## Various DEM reconstruction issues

![no data in the low lying areas of the model](img/troubleshooting/bottomnulls.png "No data in the low lying areas of the model")

![noise around the model](img/troubleshooting/tablescan.png "Noise around the model")

![rotated model](img/troubleshooting/rotation.png "Rotated model")

![too much no data model](img/troubleshooting/high_res.png "Small, frequent gaps in the scan")

## Sometimes scanner does not scan

* In the terminal it may show no device connected or some other message
  * Unplug scanner from power to reboot
  * Use the scanner's electric cable to disconnect.

## Scanning doesn't finish

* Tangible Landscape window is all grayed out.
* Output in the terminal is one line over and over again.
  * On Ubuntu, go to Dash or Launcher and start System Monitor
  * Find process called `r.in.kinect`.
  * Right click on its line and select `Kill`.

## See also

* [[Calibration]]
* [[Using the system]]
