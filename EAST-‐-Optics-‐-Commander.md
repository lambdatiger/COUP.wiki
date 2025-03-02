This page lists all eastern vehicle commander optics and their properties in COUP.

# TPKU-2 (ТПКУ-2)
One of the iterations of TPK-1, it found it's way into majority of eastern armor produced around the first generation of MBTs.

## Specifications

| Type | Day |
| ---- | --- |
| Magnification | 5x |
| FOV | 7,5* |

## Grid
### Day

![Untitled-1](https://github.com/user-attachments/assets/8af8655d-c5cb-4d92-b777-e7a7fc6153e4)

## Features
Scope features angle grid at the center (both vertical and horizontal lines), and stadiametric rangefinder grid at the bottom.

### Angle Grid
Angle grid is located above and to the flanks of crosshair, and consists of a series of equally distanced vertical and horizontal lines<br>
Both vertical and horizontal lines possess scale interval of 4 milliradian, and could also be used for rangefinding if target's dimensions - either height or width - are known.

To determine distance to the target, the following formula could be used:

```math
Distance = \frac{Dimension}{Angle}
```
<br>where $Angle$ is radian angle under which target's $Dimension$ could be observed.

#### Example:

Assume that target covers entire space between two neighboring grids, while having width $Dimension_t = 2 m$<br>
Then, distance to the target would be $Distance_t = \frac{2}{0.004 * 1} = 500$ (meters) 

### Rangefinding Grid
Rangefinding grid is located below scope crosshairs, and consists of two elements - straight solid, and dashed curved lines.<br>
This grid is intended to be used to measure rough distance to enemy armor at a glance by using vehicle's height, assumed to be 2.7 meters that was average for western tanks at the time.

To measure rough distance to target, fit it between solid line at the bottom and dashed curve at the top - value of the number above the section of curved line would be your rough distance to the target in hundreds of meters, i.e. target measuring at 8 would be ~800 meters away.

## Notes
Try to be generous with FOV for gameplay reasons; on most of the vehicles with these optics commander does not have access to prism observation devices.

# TKN-1S (ТКН-1С)
NV-only commander optics installed in place of TPKU-2 during nighttime operations.

## Specifications
TODO - Awaiting manual

## Grid
TODO

## Features
TODO

## Notes
IRL requires IR spotlight (Luna, OU-3GA-2M) to function, otherwise acts as your typical generation 1 NVG.

# TKN-3 (ТКН-3)
Standard commander observation device for majority of eastern 2nd generation MBTs, IFVs and later APC models, featuring integrated dual night and day modes.

## Specifications
| Type | Day | NV |
| ---- | --- | -- |
| Magnification | 5x | 4.2x |
| FOV | 10* | 7* |


## Grid
### Day
![Untitled-2](https://github.com/user-attachments/assets/3f68fb46-6a59-40a6-b17f-0a587ae7b784)

### NV

NV grid gets green backlight but otherwise retains the same structure as day grid.

## Features
Grid features the same elements as on [TPKU optics](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Commander#grid) with the very same rangefinding capabilities; only change is repositioning of it's elements in scope area.<br>
Scale interval on angle grid remained the same - 4 milliradian between neighboring lines - and so did the base height for rangefinding grid (2.7 meters). 


## Notes
As it's predecessor TKN-1, TKN-3 NV mode relies on IR spotlight to illuminate the area on darker nights and to spot tank-sized targets over 400 meters away.


# 1PZ-3
2A42 commander's AA/backup optics.

## Specifications
TODO

## Grid
TODO

## Usage
TODO

## Features
TODO

## Notes
Seems to have remained the same in-between revisions of BMP-2.
<br>While it wouldn't make a lot of sense to add this as a separate available turret optics mode, maybe it would be beneficial to force operator into it if manual fire gets enabled - IRL commander would slide TKN-3 block out of the way to use 1PZ-3 and fire the cannon.
