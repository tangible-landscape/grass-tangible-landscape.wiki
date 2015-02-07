## Explanation of Kinect Fusion reconstruction volume settings
There are two important settings:
* Voxel per meter: the higher the better, we use 640 or 512. The reconstructed mesh vertices have spacing 1000 / 640 = 1.6 mm or 1000 / 512 = 2 mm. That does not mean that the precision is 2 mm. The precision is of the Kinect Fusion is unclear.
* Volume voxel resolution: the name is misleading, this decides how large the scan can be. For example for 640 voxels per meter and 640 x 640 resolution the scan will be 1 m x 1 m. For 512 voxels per meter and 640 x 512 resolution, the scan will be 1.25 m x 1 m.

####Kinect v2 field of view
70 x 60 degrees which means that to scan 1 m horizontally we get the minimum Kinect height as 

    tan(55 degrees * pi / 180) * 0.5 m = 0.71 m



# What are the rules for the sandbox?

## What is the maximum size of a sandbox?
This must be a function of the angle of projection (or of the Kinect?) by the projector height above the sandbox. Also, one must be able to reach to the middle. The symtable sandbox is approximately 1.4 m by 1.2 m, which may be a maximum for usability. One would also imagine that the size of cnc machined models, 3d printed models and sand have different rules.

## What are the rules for depth?
Z exaggeration is significant and there should be a formula to determine best scales.

## What is the sensitivity of Kinect at a given height above sand?
The ability to discern change in Z or markers (count pins, height of block).

## What are rules for volume and weight?
Maximum sandbox size and depth, multiplied by density of polymer sand, should give us a weight that the table must support. This is important if the unit is to be transportable.

# What are the rules for scaling?


## Proposed Rule 1.
The minimum x,y interaction at the sand is 1.0 cm X 1.0 cm. This means model scale must be a convenient function of 1 cm2.

## Proposed Rule 2.
The minimum z scaling is vertical exaggeration X z scale X 5.0 mm.

# Reverse engineer to set model parameters.

## Sandbox dimensions xy divided by 

## Example: Sonoma Study Site

### Cell size should be at least 1.0 ha.
Sand interaction 1.0 cm. (Note: if cell size was 10 ha to fit more onto the table, a 10 ha intervention would always be square. If cells are 1 ha, a 10 ha intervention could be a chain of 10 cells). Raise projector/kinect until 1 cell = 1 cm2.
### Maximum width 140 cm.
Thus, maximum viewable extent would be 100m X 140 = 1,400 m or 1.4 km. Thus, max height is 1.2 km. This assumes the projector can be raised to get to 1 cell = 1 cm2.
