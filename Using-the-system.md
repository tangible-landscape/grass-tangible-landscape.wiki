## Starting the system for the first time

* Start the projector (likely, you will need to use the power button on
  the remote control because the projector might be too high).
* Start the computer.
* Start GRASS GIS.
 * The icon is green and white.
* Select appropriate GRASS Database directory, Location and Mapset in the dialog.
 * This should be data you already prepared ahead.
* Press `Start GRASS session`.
* Go to *Console* in *Layer Manager*, type `g.gui.tangible` and press `Enter`.
 * If you already did that before, press just arrow up in the *Console*
   which will show the previous command - it should be `g.gui.tangible`;
   press `Enter`.
* Do the [[Adjustment and calibration]] if you haven't done that yet.
  If you did that already, the values in the *Scanning* tab are the ones
  previously entered.
* Press `Scan` once to make sure it works and to get a fresh scan.
* The dark terminal window will show messages about Kinect (scanner) device
  connected and working.
* Show the raster layer called `scan` to see what is scanned.
* In the *Analysis* tab, check that there is file a Python file (`.py`)
  which you want to use to run your analysis.
* Add the desired raster and vector map layers to the *Map Display*
  using toolbar buttons in the *Layer Manager* (alternatively use main menu
  `File > Map display > Add raster` or `Add vector`).
* You can show and hide individual layers using checking and unchecking
  the checkbox on the left from layer name.
* Order of the layers influences which are at the top and thus visible.
* Once you set your layers and sizes of the windows, you may want to save
  them as a workspace. There is a button in the toolbar in the top part
  of the *Layer Manager* window (icon with arrow down), alternatively use
  `Ctrl+S` shortcut or `File > Workspace > Save`.

## Start the system

Assuming that the computer was turned off (not suspended).

* Start the projector (likely, you will need to use the power button on
  the remote control because the projector is too high).
* Start the computer.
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
* Press `Scan` once to make sure it works and to get a fresh scan.
* The dark terminal window will show messages about Kinect (scanner) device
  connected and working.
* Show the raster layer called `scan` to see what is scanned.
* In the *Analysis* tab, check that there is file a Python file (`.py`)
  which you want to use to run your analysis.

## Turning off the system

When you want to turn off the computer:

* Close the GRASS window from the *Layer Manager*.
* It asks if you want to close GUI or quit GRASS GIS, select Quit GRASS GIS.
* Depending on your settings, it may also ask about saving the workspace.
 * You you want to change this behavior, in *Layer Manager* go to
 `Settings > Preferences > General` check or uncheck
 `Ask when quitting wxGUI or closing display`, click `Save`.
* Turn off the computer.
* On Ubuntu, use the power symbol in the upper right corner of the screen.
  It will asks you for confirmation.
* Turn off the projector.
 * Note that with most devices, you will need to click the power button
   twice to confirm turning off.
 * If you want to unplug the electricity, let the projector cool down first
   there is usually a indicator of the cooling at the projector itself.
   For example, the power button on the projector is flashing red on Optoma projectors
   (which is not well visible when the projector is high).
   After few minutes after shutting it down, it should save to unplug it.

When you want to suspend the computer:

* On Ubuntu, use the power symbol in the upper right corner of the screen.
  It will asks you for confirmation.
 * If you are not sure what is your suspend seetings, do suspend from
   the menu not by closing the lid. Once it is suspended you can close the lid.
  * To change the settings, go to Dash, type `System Settings` and
    find `Power` or just type it. Change action of `When the lid is closed`.
* Turn off the projector after suspending the computer.
 * See the notes above for details about turning of the projector.
* Next time, you will wake the computer from suspend, start the projector
  first, then you should have all the windows in the position you left
  them in.

If you need to move with the model when the system is off but you plan to
put t back, mark the position for the model on the table with a pencil or tape.

## See also

* [[Troubleshooting]]
* [[Adding icon for specific setup to Dash, Launcher or Desktop]]
* [[Coastal game]]
* [[Adjustment and calibration]]
