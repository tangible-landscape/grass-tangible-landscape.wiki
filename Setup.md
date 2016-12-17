This page discusses how to setup a common Tangible Landscape system.
Note that although the guide is written in a linear way to be easily
understandable, you may need to iterate some steps to achieve the
desired settings.

![](img/setup/system_setup.png "Setup")

## Parts

This guide assumes you have these parts:

* 2x stands
* 2x grips
* 2x arm with grip (cut in 1/2)
* 2x (baby) plate
 * with extra hole (drilled) in the middle or whatever is appropriate
   for the scanner and projector
* 1x projector
* 1x sensor
* 2x screws (and possibly washers)
* cables
* laptop computer
* wireless mouse

You can use any extra or equivalent parts you want.

Tools:

* Screw driver
* Small level

## Stand and arms

* Spread legs for the stand and put the stand into the legs if they are separate pieces.
 * Note that in case of the Avenger C-Stands, the legs must click into the right position
   (see a photo below).
* Attach the independent grip to the stand so that the the grip part stays free.
* Put the arm into the grip (use the bigger hole in the grip which the arm fits into).

Note that the grip permanently attached to the arm should stay free.
We will use it to attach the plate with sensor or projector.
In this way, we will be able to position the projector or sensor
by moving the arm in the independent grip attached to the stand.

Once you will be putting the stands for sensor and projector next to each other,
place the legs in parallel to each other in a way that the higher leg always
goes over the one which is one level lower.

Cover the ends of the arms with the rubber cover to avoid potential injuries
or damage. This is more important when the stands are placed in the way
that people go around them or when the stands are placed close to a wall
or a window.

![Legs loose and clicked in](img/setup/click_legs.jpg "Avanger stand legs loose and clicked into the position")
![Attaching grip](img/setup/attaching_grip.jpg "Attaching the grip to the stand")
![Attaching arm](img/setup/attaching_arm.jpg "Attaching the arm on the stand")
![Stands with legs aligned](img/setup/stands_and_legs.jpg "Aligned legs of projector and sensor stands")
![Arm end with a cover](img/setup/arm_end_cover.jpg "Covered ends of the arms")

### Customizing the plates

* Clamp the baby plate.
* Pick a location for the additional hole offset from the center of the plate by approx. 2.5 cm or 1 inch.
* Use a hammer and center punch to make an indentation in the plate where the hole will be.
* Drill the hole through the plate at low torque.
* Use a grinder or file to remove metal burrs caused by drilling.

![](img/setup/tl_setup_customization_1.jpg "Parts and tools for customization")
![](img/setup/tl_setup_customization_2.jpg "Drilling an additional hole in the plate")
![](img/setup/tl_setup_customization_3.jpg "The additional hole drilled in the plate")

### Customizing the arms

* If the arm is too long, use a saw to cut off the unneeded length.
* Use a grinder to chamfer the cut edge and remove metal burrs caused by sawing.
* Put a rubber cover over the cut end of the arm.

## Sensor

* Connect sensor with the plate ideally using a screw,
  screw hole in the sensor (Kinect 2 has one) and a (extra) hole in the plate.
* Attach the plate to the grip fixed at the end of an arm.
* Position the sensor above the model.
* Level the sensor in both directions.
* To make the setup nicer as well as to avoid the cables being scanned
  lead the cables on the arm back and around the stand down.

Choose the position of the sensor above the model in a way that
it can see the whole model and it is somewhere between closer edge of
the model and the middle of the model. To position the Kinect sensor,
you can use the test application which comes with libfreekinect2 library
which will show what Kinect can see.

Leveling the sensor may avoid the need for calibrating when the table
is leveled as well. Skipping calibration may in turn enable you to move
with the sensor later on to aligned its scanning plane with a tilted model.

![Plate with extra hole](img/setup/plate_with_hole.jpg "Plate with an extra hole in it")
![Sensor and plate holes](img/setup/scanner_plate_holes.jpg "Kinect sensor and a plate with holes")
![Arm with a sensor](img/setup/arm_with_sensor.jpg "Arm with a sensor mounted")
![Positioning a sensor](img/setup/positioning_sensor.jpg "Positioning the sensor above the model")
![Leveling a sensor](img/setup/leveling_sensor.jpg "Leveling the sensor")
![Cables on an arm](img/setup/cables_on_arm.jpg "Leading cables on the arm")

## Projector

* Connect sensor with the plate ideally using a screw,
  screw hole in the scanner.
* Attach the plate to the grip fixed at the end of an arm.
* Slightly tilt the projector to project back in the direction of the stand.
 * You will need to correct projector keystone settings to counter this tilt.
* Extend the arm far from the stand so that it is somewhere above the half
  of the model further from the stands.
* Move the projector high enough to project over the whole model and also
  some space around (to be able to move windows around).
* Some projector have different modes, see what mode is appropriate for you.
 * For example some Epson projectors have eco mode which is silent and
   consumes less energy but gives a worse image which might be OK in a
   darker room or if the projector is close enough to the model.

One screw is enough for small projectors (which usually have one screw hole).
Washers may be needed depending on the screw size, size of the hole in the plate
and depth of the screw hole in the projector.
You may need to drill your own hole(s) to the right potion(s).

Alternative to using screws is using a plastic or Velcro cable ties
which are usually enough for small projectors.

The purpose of the projector tilt and position is that the sensor doesn't shadow
part of the model. At the same time, the sensor should be close enough to the
center of the model to get a similar quality of the scan across the whole model.

The projector, sensor, table, and the model should be all aligned.

![Projector with hole](img/setup/projector_with_hole.jpg "Projector with hole")
![Connecting a projector with a plate](img/setup/connecting_projector_and_plate.jpg "Attaching the projector to the plate")
![Projector with cables](img/setup/projector_with_cables.jpg "Projector with power cable and right angle adapter for HDMI cable")
![Tilted projector](img/setup/tilted_projector.jpg "Projector tilted back to project on the model but not creating shade from the sensor")
![Positioning projector](img/setup/positioning_projector.jpg "Positioning the projector high enough to project on the model")

## Setting the computer

* Set rotation and position of the displays to match your physical setup.
 * In Ubuntu, go to Dash (Ubuntu logo in upper left corner) and type
   `Displays`. You will probably need to change the rotation of the projector
   display to `180 Degrees`.
* Turn off sticky edges or any similar settings which changes size of the
  windows automatically when they are moved to edge of the screen.
 * In Ubuntu, go again to `Displays` and set *Sticky edges* to `OFF`.
* Turn off the system side bars or menu bars or make them hide.
 * In case your projector is small and model large, you definitively want
   to do this to get more space to manipulate with the *Map Display* window.
 * This is also good just to get a cleaner space visually around the model.
 * In Ubuntu, go again to `Displays` and set *Launcher placement* to the
   computer primary display only.
* Set desktop background to something non-distracting.
 * In Ubuntu, go to `Apperance` (type `Appearance` in Dash or go through
   *System Settings*) and in look set background, for example, to black color.
* On Ubuntu, it might be good change the default theme *Ambiance* to
  *Radiance* since it has light window title bars which are more visible
  than the dark ones.

## Complete setup

![Final setup](img/setup/final_setup.jpg "Final setup")
