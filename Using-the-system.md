## Starting the system for the first time

* You can show and hide individual layers using checking and unchecking
  the checkbox on the left from layer name.
* Order of the layers influences which are at the top and thus visible.

## Start the system

Assuming that the computer was turned off.

* Start the computer.
* Start the projector (likely, you will need to use the power button on
  the remote control because the projector is too high).
* Start GRASS GIS.
 * The icon is green and white.
* Select appropriate Location and Mapset in the dialog
 * Values should be preselected from the last time
* Press `Start GRASS session`.
* Open existing workspace in the toolbar in the top part of the window
  (icon with arrow up), alternatively use `Ctrl+O` shortcut or `File > Workspace > Open`.
* Find your workspace file (it has `.gxw` extenstion)
 * On Ubuntu, it should be also in the `Recently Used` files.
* *Map Display* window with the map should start placed on the model
  and *Layer Manager* on the laptop screen.
* You need to grab one side of the window and move it a little bit
  (just few pixels, e.g. one) so that the map covers the whole model
 * The white space on the model should disappear.
 * There is a bug which we need to workaround here.
* Go to *Console* in *Layer Manager*, type `g.gui.tangible` and press `Enter`.
 * If you already did that before, press just arrow up in the *Console*
   which will show the previous command - it should be `g.gui.tangible`;
   press `Enter`.
* Values in the *Scanning* tab are the ones previously entered.
* Press `Scan` once to make sure it works and get a fresh scan.
* The dark terminal window will show messages about Kinect (scanner) device
  connected and working.
* Show the raster layer called `scan` to see what is scanned.
* In the *Analysis* tab, check that there is file a Python file (`.py`)
  which you want to use to run your analysis.

## Turn off the system

* Close the GRASS window from the layer manager.
* It asks if you want to close GUI or quit GRASS GIS, select Quit GRASS GIS.
* Depending on your settings, it may also ask about saving the workspace.
* Turn off the computer or put it to sleep.
* On Ubuntu, use the power symbol in the upper right corner of the screen.
  It will asks you for confirmation.
 * If you are not sure what is your suspend seetings, do suspend from
   the menu not by closing the lid. Once it is suspended you can close the lid.
* Turn off the projector after suspending the computer.
  * If you are turning off projector using the projector remote control
  (which is likely), note that with most devices, you need to click the
  power button twice.
* If you want to unplug the electricity, let the projector cool down first
  there is usually a indicator of the cooling at the projector itself.
  For example, the power button on the projector is flashing red on Optoma projectors
  (which is not well visible when the projector is high).
  After few minutes after shutting it down, it should save to unplug it.

## See also

* [[Troubleshooting]]
* [[Adding icon for specific setup to Dash, Launcher or Desktop]]
* [[Coastal game]]
* [[Adjustment and calibration]]
