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
You can use level to get it approximately right, the rest can be done through software calibration.
Note that we are assuming that the table and the model on it are leveled.

![Aligned stands](img/calib/aligned_stands.jpg "Aligned stands")
![Stands with legs aligned](img/setup/stands_and_legs.jpg "Aligned legs of projector and sensor stands")

## Software calibration
There are 2 calibration phases. Before the first calibration phase, it is important to keep Kinect running for approximately 10 minutes to warm it up, because during this time the measurement is not stable. Press the main Start button and wait. Then stop scanning (using Stop button) and start the calibration. Calibration itself launches the scanning, so scanning must be off before that.

__Calibration 1:__ The first phase of calibration procedure estimates the distance between the scanner and the table, and estimates how the scanner is tilted (the scanner axis should be completely perpendicular to the table, but often isn't). It is important to remove things from the table before calibration. Then press Calibration 1 and wait couple seconds. Then, Trim vertically, B field should be automatically adjusted and rotation matrix describing the tilting correction is saved into user settings.

__Calibration 2:__ The second phase of calibration procedure is used when we need to find the boundaries of the physical model. (If you don't have a physical model, you have to adjust the values manually based on the region you would like to capture in the scan.)
Put the model on the table and align it with the projector's projection. It detects the model boundaries, so it is important to keep the surroundings of the model clear. Then press Calibration 2 and wait couple seconds. After that, the Trim horizontally, N, S, E, W fields are adjusted.

Note: the _Trim vertically_ and _Trim horizontaly_ can be adjusted manually in case the calibration fails for some reason.



## Setting values in Tangible Landscape dialog

See [[Tangible Landscape plugin: scanning parameters]]
* Put model on the table.
 * If you don't have a model, build one from sand. Note that if you are
   using Kinetic sand, you should to make if fluffy before you start
   building the model. At the begging, you don't need to actually build
   the model of a landscape, it is enough to have something with
   approximate size and height of the desired model.
* Set your reference DEM raster in the `Scanning` tab in the
   *Tangible Landscape* dialog ( [[Tangible Landscape plugin: scanning parameters]]).
 * If you are building the model from sand, add also contours, see [[Tangible Landscape plugin: Analyses]].
* Move and resize the Map Display window to fit the model.
* Press _Start_ button to start scanning. You should see something like this in the terminal:
```
[Info] [Freenect2Impl] enumerating devices...
[Info] [Freenect2Impl] 7 usb devices connected
[Info] [Freenect2Impl] found valid Kinect v2 @2:8 with serial 509076142542
[Info] [Freenect2Impl] found 1 devices
creating OpenGL processor
[Info] [Freenect2DeviceImpl] opening...
[Info] [Freenect2DeviceImpl] transfer pool sizes rgb: 20*16384 ir: 60*8*33792
[Info] [Freenect2DeviceImpl] opened
[Info] [Freenect2DeviceImpl] starting...
[Info] [Freenect2DeviceImpl] submitting rgb transfers...
[Info] [Freenect2DeviceImpl] submitting depth transfers...
[Info] [Freenect2DeviceImpl] started
[Info] [DepthPacketStreamParser] 1 packets were lost
running
[Info] [OpenGLDepthPacketProcessor] avg. time: 4.49882ms -> ~222.28Hz
```
* In the Layer Manager, add the `scan` layer, so you can see what is scanned, and the contours.



![Computer desktop projected on the model](img/calib/desktop.jpg "Second computer desktop projected on the model")
![Scanning items outside model](img/calib/scanning_outside_model.jpg "Scanning laptop and stand leg outside of the model")


