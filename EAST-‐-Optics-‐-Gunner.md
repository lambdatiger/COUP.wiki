# 1A40

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# 1G42

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# 1PN22M1
Pre-1974 2A28 gunner optics, featuring grid for HEAT (PG-15V) shot.

## Specifications
| Property / Channel | Day | NV (I Gen) |
| ---- | --- | -- |
| Magnification | 6x | 6.7x |
| FOV | 15* | 6* |
| Grid Illumination | Toggled (Orange Yellow) | Enabled (Green) |

## Grid
### Day
<img src="https://github.com/user-attachments/assets/ff59e0b5-3e57-45f6-b208-08269f04a461" alt="1PN22M1" width="512" height="512"/>


<br>Dimensions:<br><br>
<img src="https://github.com/user-attachments/assets/7acfeb4e-cbf3-4779-b28a-17190729fcbc" alt="1PN22M1 Dimensions" width="512" height="512"/>


### NV
<img src="https://github.com/user-attachments/assets/b6f07144-1bed-4cb9-bb09-2c8a48bbb19f" alt="1PN22 NV" width="512" height="512"/>

<br>Dimensions:<br><br>
<img src="https://github.com/user-attachments/assets/5d712548-5653-4efe-a992-a97d02351de0" alt="1PN22M1 Dimensions" width="512" height="512"/>

## Usage
### Day Grid
Day grid contains several elements - sub-400 meters crosshair at the top, set of angle grid lines and chevrons in the center, stadiametric rangefinder for 2.7 meter-high targets to the right and ATGM crosshair at the bottom.
<br>
<br>
Sub-400 meter crosshair is what you would expect, it is gun's and coaxial machinegun's zero.
<br>
<br>
Set of angle grid lines and chevrons at the center is used to aim HEAT shot and coaxial MG at a distance, as both have similar ballistics.
<br>Lines and chevrons are grouped in the rows, each row denoting a distance in hundreds of meters to the target starting from 400 and scaling all the way up to 1300 meters.
<br>Each column in the row denotes angle correction, and is intended to be used to lead moving targets; distance between two neighboring marks is specified as 5 milliradian.
<br>Bottom two rows of chevrons are used for targets 1300 meters away, and their use depends on environment temperature:
- Under 0 °C, use bottommost chevron row.
- At and around 0°C, use topmost chevron row.
- Over 0 °C, use _bottom_ of 1200-meter row's mark.

At any other distance aiming at a target must be done using _top_ of the chevron or mark in corresponding row.
<br>
<br>
Stadiametric rangefinder grid is used to assess a rough range to the enemy vehicle at a glance, hence why it's premeasured for 2.7 meter-high targets which was within the common ballpark for western armor at the time.
<br>To measure a distance to 2.7 meter-high target, fit it between solid and dashed lines inside rangefinder reticle - number at the top would denote a rough distance in hundreds of meters to the target.
<br>
<br>
Malyutka ATGM crosshair is used to align missile rail's elevation with target before commencing launch, primarily so ATGM would clear the ground and ground level obstacles on it's initial segment of flight path.
<br>If Malyutka ATGM is not installed (i.e. BMP-1P), it serves no other purpose.

### NV Grid
NV grid is much simpler compared to it's day counterpart, containing singular chevron, two vertical and two horizontal lines.
<br>
<br>
Chevron and two vertical lines are ranged at 400, 600 and 800 meters respectively.
<br>Grid use depends on environment temperature:
- Over +10°C, use top of chevron or respective line for aiming
- Between +10°C and -10°C, use middle of chevron or respective line
- Under -10°C, use bottom of chevron or respective line 

Horizontal lines are used, as you would expect, for leading moving targets and are located 10 milliradian away from each other.
<br>
<br>
Should be noted that optic's distancing options fit well for general capabilities of it's NV channel, as it was expected to spot vehicle-sized targets up to 400 meters away without IR spotlight.


## Additional Features
### Illumination
Day grid can be illuminated for use in low visibility conditions, NV grid is permanently illuminated.

## Notes
Used on _very_ early BMP-1s that wouldn't have carried HE shot; CWR takes place in 1982, at which point most of the vehicles would have been refitted with new optics.<br>
However, it would be great to keep it as an option documented for modmakers.

# 1PN22M2
Late (installed on BMP-1s after July 1974) 2A28 gunner optics, featuring grids for HEAT and HE shots (PG-15V and OG-15V respectively).

## Specifications
| Property / Channel | Day | NV (I Gen) |
| ---- | --- | -- |
| Magnification | 6x | 6.7x |
| FOV | 15* | 6* |
| Grid Illumination | Toggled (Orange Yellow) | Enabled (Green) |

## Grid
### Day
<img src="https://github.com/user-attachments/assets/9726d31e-ae92-4f24-a5c8-d1e69d6816f9" alt="1PN22M2" width="512" height="512"/>

<br>Dimensions:<br><br>
<img src="https://github.com/user-attachments/assets/8d960501-2e64-461c-80ca-2bd0d4157d5b" alt="1PN22M2 Dimensions" width="512" height="512"/>

Seemingly identical to 1PN22M1 save for bottom HE grid, but including drawing from manual for posterity.

### NV
[Same as 1PN22M1](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Gunner#nv)

## Usage
### Day Grid
Very similar to it's predecessor, [1PN22M1](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Gunner#day-grid) with additional, much longer scale added for HE shot to the right of the scope's center.
<br> БР (left, "armor piercing") scale denotes HEAT shot grid, and ОГ (right, "fragmentation grenade") scale denotes HE grid.
<br>
<br>
First third of HE grid reuses existing HEAT grid, rest is extended below the scope center.
<br>Due to the fact of HE shot having much steeper ballistics compared to initial grid, aiming is a little awkward; if target is at:
- 300, 400, 500, 700, 900 meters use bottom of the corresponding row's line for aiming
- any other distance not listed above, use top of corresponding row's chevron or line (as you would with HEAT shot)

Temperature adjustments are not needed for HE shot.

### NV Grid
No change from [1PN22M1](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Gunner#nv-grid); important to note that M1 NV grid was made with HEAT shot in mind, so it **will not** be compatible with HE.

## Additional Features
### Illumination
Day grid can be illuminated for use in low visibility conditions, NV grid is permanently illuminated.

## Notes
Mainline 2A28 sight, should be used on all of CUP and CWR BMP-1s.

# 1PZ-2
Late KPVT/PKT turret optics.

## Specifications
TODO

## Grid
TODO

## Usage
TODO

## Features
TODO

# 1PZ-9

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# 9Sh119M1

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# 9Sh127

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# BPK-1-42

Pre-1986 2A42 gunner optics, featuring grid for AP, HE shot and coaxial PK machine gun.

## Specifications
| Property / Channel | Day | NV (II Gen) |
| ---- | --- | -- |
| Magnification | 5.6x | 5x |
| FOV | 10* | 8* |
| Grid Illumination | Toggled (Orange Yellow) | Enabled (Green) |

## Grid
### Day
<img src="https://github.com/user-attachments/assets/ed9e2062-7f2a-4b0c-9e07-5246ee8f079d" alt="BPK-1-42" width="512" height="512"/>

### NV
Simply a subset of day grid, as seen on second picture:

<img src="https://github.com/user-attachments/assets/fc32df01-88fa-43f8-bdd9-36b8d3c30360" alt="BPK-1-42 NV" width="512" height="512"/>
<img src="https://github.com/user-attachments/assets/6456d1d0-e3c1-414c-86bf-4673be7e99d6" alt="BPK-1-42 NV" width="512" height="512"/>

## Usage
### Day Grid
Day grid contains 4 primary elements - reticle chevron with four vertical lines in the center, two ranging subgrids flanking the chevron, and rangefinder under right (HE-FRAG + MG) ranging subgrid.
<br>
<br>
Reticle is pretty simple; it consists of one chevron and four vertical angle correction lines, two to each side of the chevron; distance between two neighboring lines is measured at 4 milliradian.
<br>Aiming should be done using top of the chevron or corresponding line.
<br>
<br>
Ranging subgrids are featured for the following weapons:
- 2A42 AP (БР, "armor piercing") shot, located to the left of the reticle; ranging from 0 to 2000 meters.
- 2A42 HE (ОФЗ, "fragmentation high explosive") shot, located to the right of the reticle; ranging from 0 to 4000 meters.
- Coaxial PK machinegun (ПКТ, "Machinegun, Kalashnikov, Tank"), located to the right of the reticle and combined with 2A42 HE subgrid; ranging from 0 to 2000 meters.

Each subgrid has two scales and one index tab, latter marked in red on [day grid picture](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Gunner#day-2).
<br>Operator zeroes their optics mechanically - reticle, both subgrids and rangefinder can be dragged up or down together while the index tabs remains static; note that grid movement is vertical only.
<br>Hence, in order to zero the sight at desired distance, operator has to move the grid into position where index tab matches the desired distance for used weapon and ammo combination on corresponding ranging subgrid, as seen here:

<img src="https://github.com/user-attachments/assets/90a8e6fe-b9b4-497d-987a-419ed18053a2" alt="BPK-1-42 Zeroed" width="512" height="512"/>

<br>Note the index tabs marked in red; in this particular example cannon is zeroed for 2 km if using AP shot, slightly above 1800 meters for HE and 950-1000 meters for PK.
<br>
<br>
Finally, rangefinder grid is typical for eastern optics of it's time, and is set up to enable operator to measure distances to 2.7 meter-high targets at a glance within 600 to 2000 meters.
<br>To do so, fit the target between solid line at the bottom of rangefinder and numbered dash at the top - the number above the dash will indicate rough distance to the target in hundreds of meters.

### NV Grid
NV grid contains only a subset of day grid, specifically the reticle chevron and four vertical lines in the center; these elements maintain the same size and positioning as on day grid.
<br>While NV grid does not provision for ranging subreticles, it's zero can still be adjusted and is translated when switching between NV and day channels - so, the zeroing set on day channel will be maintained on NV channel and vice versa.


## Additional Features
### Adjustable Grid
Grid is required to be adjusted mechanically to zero the weapon.

### Illumination
Day grid can be illuminated for use in low visibility conditions, NV grid is permanently illuminated.

## Notes
Used on pre-1986 BMP-2 production, which fits within CWR timeframe (1982-1985).

# BPK-2-42

Revised BPK-1-42 featuring improved magnification and minor grid changes.
<br>Used on post-1986 BMP-2 production.

## Specifications
| Property / Channel | Day | NV (II Gen) |
| ---- | --- | -- |
| Magnification | 6x | 5.5x |
| FOV | 10* | 6*40' |
| Grid Illumination | Toggled (Red) | Enabled (Green) |

## Grid
### Day
<img src="https://github.com/user-attachments/assets/4775dbc0-7eef-4207-9e87-a3606d03d1c3" alt="BPK-2-42" width="512" height="512"/>

<br>Dimensions:<br><br>
<img src="https://github.com/user-attachments/assets/00e17fc2-d07c-4400-9fc0-38d61ec647af" alt="BPK-2-42 Dimensions" width="512" height="512"/>

### NV
Same as 1-42, NV grid is subset of day grid:

<img src="https://github.com/user-attachments/assets/75c593ee-78ca-42d6-8004-4e30311ddf75" alt="BPK-2-42 NV" width="512" height="512"/>

<br>Dimensions:<br><br>
<img src="https://github.com/user-attachments/assets/9a2bfdf0-a9c3-448b-a5b6-2343dd1ff679" alt="BPK-2-42 NV Dimensions" width="512" height="512"/>

## Usage
### Day Grid
See [BPK-1-42 Day Grid](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Gunner#day-grid-2); operation of 2-42 is largely unchanged save for rangefinding grid and altered scale step on ranging subgrids.
<br>
<br>
Rangefinding grid was adapted for targets that are 2.2 meters high, otherwise it's used in exactly the same manner as it's 1-42 counterpart.


### NV Grid
See [BPK-1-42 NV Grid](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Gunner#nv-grid-2).

## Features
### Adjustable Grid
Grid is required to be adjusted mechanically to zero the weapon.

### Illumination
Day grid can be illuminated for use in low visibility conditions, NV grid is permanently illuminated.

## Notes
Mainline revision, fitting within CUP timeframe for BMP-2s.
<br>These optics also featured backup reticle, consisting of 6 vertical lines in the first row and just one at the second - it was not normally used, and was intended to act as failsafe in case primary collimator failed:

![BPK 2-42 Backup Reticle](https://github.com/user-attachments/assets/da2393e6-c53e-4118-9b50-351b5100f493)


# PGOK-9

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# PP-61AM
Early KPVT/PKT turret optics.

## Specifications
| Property / Channel | Day |
| ---- | --- |
| Magnification | 2.6x |
| FOV | 23* |
| Grid Illumination | Toggled (Orange Yellow) |

## Grid
### Day
<img src="https://github.com/user-attachments/assets/3ee8f369-b062-43bd-9c06-4f43a1763524" alt="PP-61AM" width="512" height="512"/>

## Usage
### Day Grid
Day grid is pretty simple and consists of three primary elements - chevron reticle, angle correction grid flanking the reticle, and KPVT+PKT ranging grids.
<br>
<br>
Top of the chevron represents zero for both KPVT and PKT machineguns; distance between top of the vertical line forming the ranging grid and top of the chevron is fixed at 2 milliradians, allowing gunner to calculate distance to the target if it's height is known.
<br>See [here](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Commander#angle-grid) for an example problem and solution.
<br>
<br>
Angle correction grid is intended to be used to lead moving targets; distance between neighboring lines is set as 2 milliradians, hence the grid can also be leveraged to calculate distance to the target with known width.
<br>
<br>
Finally, ranging grid is featured for both KPVT HMG and PKT MG carried in the turret.
<br>Subgrid on the left is intended to be used with both standard KPVT ammo types, and ranges from 400 to 2000 meters; intervals between neighboring horizontal lines denote 200-meter distance increments.
<br>Subgrid on the right is intended to be used with coaxial PKT MG, and ranges from 300 to 1500 meters; first horizontal line denotes 300 meters, last - 1500, and the rest are placed in intervals marking 200-meter distance increments. 
<br>
<br>Aiming point for the gunner is, intuitively, the intersection of horizontal line denoting desired distance for chosen weapon and vertical line forming grid center.

## Additional Features
### Illumination
Day grid can be illuminated for use in low visibility conditions.

## Notes
Standard optics for all early KPVT cupola-type turrets up until BTR-80.

### Production changes
#### Early types
Early BRDM-2s have had PP-61A installed, which compared to 61AM depicted here had a slightly different reticle section:
<br>![image](https://github.com/user-attachments/assets/641bf09c-b4f1-4a10-99c7-20e292897f00)
<br>Otherwise it seemed to be generally similar to 61AM; all manuals since 1978 mention 61AM as only optics installed in KPVT turret.

### Late types
Sometime between 1988 and 1989 BRDMs started to receive 61AM revision with slightly changed angle correction grid - with every odd line being half as tall as it's neighbor in order to improve grid readability, as seen here:
<br>![image](https://github.com/user-attachments/assets/1af806b3-30fc-4acb-8044-c77478d71f8c)
<br>I could not find any sources on how large the series were, and whether this was applied for 61AMs intended for BTRs.

# PP-61B
Simplified PP-61AM for PKT-only cupola turrets.

## Specifications
| Property / Channel | Day |
| ---- | --- |
| Magnification | 2.6x |
| FOV | 23* |
| Grid Illumination | Toggled (Orange Yellow) |

## Grid
### Day
<img src="https://github.com/user-attachments/assets/c987e26a-2962-48bc-94f3-9d0e6df9df51" alt="PP-61B" width="512" height="512"/>

## Usage
### Day Grid
Same as [PP-61AM](https://github.com/lambdatiger/COUP/wiki/EAST-%E2%80%90-Optics-%E2%80%90-Gunner#day-grid-4), with the exception that KPTV ranging grid is excluded.

## Additional Features
### Illumination
Day grid can be illuminated for use in low visibility conditions.

## Notes
Intended for MT-LB cupola turrets.

# TShK-66

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# TSh2B-32P

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# TShS-32PVM

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# TPN-1-22-11

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# TPN1-49-23

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# ZU-23, Reticle

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# ZSU-23-4, AA (Backup) Reticle

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO

# ZSU-23-4, Ground Target Reticle

## Specifications
TODO

## Grid
TODO

## Features
TODO

## Notes
TODO
