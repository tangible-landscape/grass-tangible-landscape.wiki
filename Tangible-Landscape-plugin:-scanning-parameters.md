# Tangible Landscape plugin: Scanning parameters

![](img/plugin/scanning_tab.png)

## Scan geometry
![](img/plugin/scanning_tab_geometry.png)

**Rotation angle:** the scan can be rotated by certain number of degrees around the vertical axis. This is useful when the orientation of the Kinect is different than the orientation of the physical model. For most setups 180 degrees is typically the right value.

The scanned point cloud usually includes all objects including model, sand pile, table, so we need to extract part of the point cloud which represents the physical model.



**Trim vertically:** Parameters to limit the point cloud vertically by two horizontal planes - top and bottom. The bottom value is the distance from the scanner to the table surface. See following figure.

**Calibration 1:**

**Trim horizontally:** Parameters to limit the point cloud by a bounding box - north, south, east, west. The values represent distances from the scanner to the border of the physical model. See following figure.

**Calibration 2:**

![](img/calib/extraction.png)

**Trim tolerance:**
![](img/calib/trimming.png)

## Georeferencing
![](img/plugin/scanning_tab_georef.png)

## DEM quality
![](img/plugin/scanning_tab_quality.png)