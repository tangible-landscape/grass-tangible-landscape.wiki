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

![Aligned stands](img/calib/aligned_stands.jpg "Aligned stands")
![Stands with legs aligned](img/stands_and_legs.jpg "Aligned legs of projector and sensor stands")

## Setting values in Tangible Landscape dialog

Trim scan (NSEW) is measured from the center of the scanner.
It is needed when the space around the model is not clear from other things
(like laptop, piles of sand) but in any case must include the model.
To set the values change the vertical limits to something wider
(remember what you had there before) and you should then see some things
placed on the table around the model as scanned and projected over the model.
This will help you to see how far you are scanning and how much you want to trim.
Do not trim too much to be sure you include the whole model.
At the end, set the vertical limits back to the original values.

![Computer desktop projected on the model](img/parts/desktop.jpg "Second computer desktop projected on the model")
![Scanning items outside model](img/parts/scanning_outside_model.jpg "Scanning laptop and stand leg outside of the model")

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
