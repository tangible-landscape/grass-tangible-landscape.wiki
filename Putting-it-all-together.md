# Putting it all together

We assume we calibrated Tangible Landscape setup with a model and now we want to run it.

1. In _Scanning_ tab, input your DEM into _Reference DEM_ and input the correct vertical exaggeration in _Z-exaggeration_ field.

2. Press _Start_ button at the very top.
3. In _Output_ tab, click at the ![](img/plugin/eye.png) button, which adds the scanned DEM in the Map Display.
   The raster should be slightly changing with each new scan.
4. Adjust any scanning parameters for optimal DEM, such as resolution, interpolation, smoothness or number of scans.
   The settings have impact on the speed, for reference, see [[Tangible Landscape plugin: Scanning]].
5. To add contours, _Pause_ scanning and in tab _Analyses_ enter the name for the contour vector map and the desired contour interval.
   _Resume_ scanning and press the associated ![](img/plugin/eye.png) button to display the contours.

6. Now you are ready to play with sand!


## Running analyses
Tangible Landscape allows to use pre-defined geospatial analyses (such as water flow, contours, erosion),
as well as to develop your own analyses. It uses [GRASS GIS Python API](https://grass.osgeo.org/grass78/manuals/libpython/)
 to access GRASS GIS functionality.

Here we describe how to access the basic analyses.

1. In _Analyses_ tab, click on _Create new file with predefined analyses_ and create a new Python file (save it as e.g. _myanalyses.py_) somewhere on your computer.
2. Open it in a text editor and you should see already some import statements
and commented Python code. These can be uncommented and adjusted. For example, if we uncomment:

    ```python
    def run_simwe(scanned_elev, env, **kwargs):
        analyses.simwe(scanned_elev=scanned_elev, depth='depth', rain_value=300, niterations=4, env=env)
      ```

      This will activate waterflow (specifically, [r.sim.water](https://grass.osgeo.org/grass78/manuals/r.sim.water.html))
 computation.
 Once Tangible Landscape runs, after each scanning cycle a raster map 'depth'
  (you can change this name) is created.
3. You can add that raster map to the Map Display
  (look for _Add raster map layer_ tool in Layer Manager toolbar.) During scanning you
  can change the code, for example to change the rain value to adjust the amount of water flow.
   Once the file is saved the change will be reflected.

   ![Model of our DEM with water flow analysis](img/models/simple_box_model_water.jpg "Model of our DEM with water flow analysis")

See more details in [[Running analyses and developing workflows]].

## See also

* [[Running analyses and developing workflows]]
* [[Working with Activities]]
* [[Troubleshooting]]
