## Desktop and displays settings

* On Ubuntu, disable sticky edges to be able to move with windows more
  freely. Use Dash and type Displays.
* On Ubuntu, hide launcher (bar) on the projector display. Use Dash
  and type Displays.
* Set the displays (screens) on the computer in the way that the projector
  is on the appropriate side of the computer screen. Do not use mirroring,
  so you can control normal application windows on the computer screen.
  On Ubuntu use Dash and type Displays.


## Position of projector and scanner

### Kinect resolution and height above model
Kinect v2 resolution is 512 x 424 points and its resolution is 70.6 x 60 degrees.
Given the height _h_ above the model, we can compute the distance _a_ between two scanned points:

    a = h * tan((70.6/512)*pi/180)

So for example for height 0.7 m above the model, the resolution is 1.7 mm. In Tangible Landscape plugin, we usually use 2 or 3 mm. If we want to keep resulting raster resolution higher than the Kinect resolution supports, we can switch on interpolation instead of binning (in the main scanning tab). Interpolation will avoid white (no data) pixels, but scanning cycle takes little longer.

 Given the size of our model _s_, we can compute the ideal height _h_ above the model to achieve best resolution (utilizing the full resolution):

   h = max(0.5, s / (2 * tan (35*pi/180)))

where the 0.5 is distance in meters, which is the minimum for scanning.

### Setup

You need to level the scanner in both directions.
Use level to get it right, alternatively use software calibration
to inform you about the angle and iteratively level the sensor.
Note that we are assuming that the table and the model on it are leveled.

![Aligned stands](img/calib/aligned_stands.jpg "Aligned stands")
![Stands with legs aligned](img/stands_and_legs.jpg "Aligned legs of projector and sensor stands")

## Software calibration

This automatic calibration takes care of relative rotation of the scanner
and the table (ideally both should be leveled).

* Clear the table under the scanner before you start calibrating, so
  that the scanner scans only the empty table.
* Press `Calibrate` button.
 * Results are automatically stored and used next time.
 * If you move with the scanner or the table, calibrate again.

You might be able to skip the calibration if you leveled the sensor well
enough.

## Setting values in Tangible Landscape dialog

* Put model on the table.
 * If you don't have a model, build one from sand. Note that if you are
   using Kinetic sand, you should to make if fluffy before you start
   building the model. At the begging, you don't need to actually build
   the model of a landscape, it is enough to have something with
   approximate size and height of the desired model.
 * What is important here is to have the height, size and position
   of the model we will be using later.
* In the *Layer Manager*, add the digital elevation model you are using
  as the reference for you physical model.
 * Set this raster as a reference DEM in the `Scanning` tab in the
   *Tangible Landscape* dialog.
 * If you are building the model from sand, add also contours.
* Move and resize the window to fit the model.
* In the Layer Manager, add the `scan` layer, so you can see what is scanned.
* Set the vertical limits to wide enough numbers to encompass model and
  also the table.
 * Vertical limits are measured in cm from the scanner down.
 * Note that the Kinect scanner needs about 5 minutes to warm up. It measures
   even before that but the vertical distances and limits will change.
* Set the trim scan values for all the directions to see the whole model
  but not more than necessary.
 * This is an iterative process set values, press the `Scan` button
   and see the result.
 * Start with large numbers, you should see other things placed on the
   table.
 * Make the numbers smaller when you see things on the table.
 * Make the numbers larger when you are not sure if uou see the whole model.

Note that the horizontal nor vertical limits does not have to be precise
but more precise numbers will nicely remove hands and other objects
around the model from the scanning process.

Trim scan (NSEW) is measured from the center of the scanner.
It is needed when the space around the model is not clear from other things
(like laptop, piles of sand) but in any case must include the model.
To set the values change the vertical limits to something wider
(remember what you had there before) and you should then see some things
placed on the table around the model as scanned and projected over the model.
This will help you to see how far you are scanning and how much you want to trim.
Do not trim too much to be sure you include the whole model.
At the end, set the vertical limits back to the original values.

![Computer desktop projected on the model](img/calib/desktop.jpg "Second computer desktop projected on the model")
![Scanning items outside model](img/calib/scanning_outside_model.jpg "Scanning laptop and stand leg outside of the model")

| Field | Value | When to change |
| ----- | ----- | -------------- |
| Scanned raster | scan | No need to change it |
| Reference DEM | BH_ground_1m_base | Changed only if we change data |
| Z exaggeration | 4 | Exaggeration of the model |
| Number of scans | 2 | More for more precise, less for faster |
| Rotation | 180 | Always the same for usual setup |
| Smoothing | 7 | More for smoother, less for faster |
| Resolution | 2 | Less for more precise, more for faster |
| Limit vertically | 60 87 | When setup changed vertically |
| Trim scan NSEW | 20 42 38 45 | When setup changed horizontally |
| Trim tolerance | 0.3 | No need to change it |
