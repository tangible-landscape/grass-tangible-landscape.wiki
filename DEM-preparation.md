## How to use digital elevation models (DEM)
Tangible Landscape typically runs with defined DEM (in scanning tab) which is used to georeference the scanned data, so that we can overlay other data (e.g., orthophotos) on the model.

#### DEM
Depending on the format of the available DEM, we import it into GRASS. The DEM is expected to be in _raster_ format commonly used in GIS applications (for example GeoTIFF) and its _spatial reference system_ (SRS) should be defined. To find DEMs see [elevation data sources](https://github.com/tangible-landscape/grass-tangible-landscape/wiki/Data-sources#elevation-data).

Using Location Wizard create a new Location based on the georeferenced raster (or XY in case the SRS is missing). You can import the raster automatically during creating the Location, or later using `r.import` module (File -> Import raster data).

To make things easy, the DEM should be rectangular. If it's not, trim the DEM:

1. Set the computational region to match the DEM (called `dem` for example). Run in GUI command console:

    `g.region raster=dem`

1. Zoom to see the entire raster. Then in Map Display toolbar -> Various zoom options -> Set computational region interactively -> draw the rectangle. Repeat if necessary. Use _Zoom to computational region extent_ tool in that toolbar to inspect the selected extent. Then run:

    `r.mapcalc "dem_trim = dem"`

Enter the reference DEM name into the _Reference DEM_ field in Tangible Landscape plugin (Scanning tab).


#### No DEM available
This is not recommended, since the system was not developed for this, but it's possible. In case you don't want to use any specific DEM, these are the steps:

1. Create new GRASS Location and in Location wizard select XY location. Start GRASS in PERMANENT or create new mapset. (Any other Location will work too, but XY Location is appropriate for this.)
1. Decide what model size you will have, and set computational region appropriately. For example, if your model is 35 cm x 30 cm, set the region to have the same aspect ratio and save it to a _named region_ (run this in GUI command console):

      `g.region s=0 w=0 e=350 n=300 t=0 b=0 save=ref_region`

1. Set this named region into _Reference region_ (see [[Tangible Landscape plugin: scanning parameters]]).
1. Then the scan raster will have horizontal coordinates between 0 - 350, however the values of the raster depend on the scale.

1. Don't forget that for computing contours, for example, first check the vertical range (`r.info map=scan`) and set the contour interval appropriately.
