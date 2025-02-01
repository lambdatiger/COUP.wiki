This page aims to outline general implementation details and describe reasoning behind proposed inclusion of weapon-specific scope grid system.

## Premise
In order to use certain weapons, gunner could be required to switch to different optics or change their sight mode; be that due to the fact it's physically separate weapon mount (i.e. turret roof Konkurs mounts on BMPs), or that sight itself supports it (TOW/Stinger mode for Bradleys).

It is not exactly modelled well in Arma, with one notable example being RHS, so most of vanilla and mod vehicles typically reuse primary sight grids for all available weapons.

Gameplay-wise this would introduce several benefits:
- Gunner will have additional indicator besides game UI that high-value weapon is selected
- As optics overhaul will introduce additional information onto sight grids, this will help better manage visual load for weapons that don't necessarily require it
- Finally, available optics properties - magnification, modes, deadzones, etc. - could be managed per-weapon as opposed to entire turret's weapon set at once

## Existing solutions
RHS includes support for weapon-specific optics by including such optics as separate sight modes; i.e. for BMP-2 gunner, mode "pool" looks like the following:
> BPK-1-42 (Day) -> 9Sh119 -> BPK-1-42 (NV)

Sight mode selected influences which weapons are available; day and night modes allow gunner to use the cannon and coaxial MG, 9Sh119 mode allows to use Konkurs ATGM.

The disadvantage of this approach, in my opinion, is that player loses direct control of currently selected weapon - your primary tool as a gunner of interacting with game world; not to mention that if you just intend to switch cannon sight mode, you will have to go through another UI transition first for weapon you don't need in this particular scenario.

Extrapolating this to more abstract use cases, if, say, specific vehicle's weapon would support several additional sight modes (i.e. day and night modes for ATGM grid) they would have to exist in sight mode pool for an entire turret:
> Gun (Day) > Gun (NV) > Missile (Day) > Missile (Night)

which would further increase transition time between modes for a specific weapon along with player's frustration.


## Proposition
Taking all of the above into account, I would like to propose to introduce similar but more weapon-centric sight mode switching system.

Base constraints:
- Gunner can cycle through all available weapons in the turret at any point, no matter which scope mode is active 
  - This also nicely aligns to vanilla and CUP way of handling turret weapons
- Night and thermal sight vision settings are expected to be moved into separate sight modes where it's applicable
  - While this is general convention chosen for COUP, it will have additional effect on this proposition: weapon-specific sight modes might need to replicate vision settings into sight submodes of their own where it's required.


Let's take previously mentioned BMP-2 as an example to show the basic principle behind this system:

![Sight-FSM](https://github.com/user-attachments/assets/6929f13d-8547-4651-ad68-b84dab3c5f90)


Every weapon category has it's own sight mode "subpool" defined; switching to a weapon outside of the current category also triggers switching to appropriate sight mode that's closest to currently selected (in order of priority, vision setting > zoom setting > other).

Arma turrets seem to only support flat sight mode lists - which is very likely _the_ issue RHS team ran into - so this system will have to be implemented via scripting.


## Technical design
To be discussed, however some starter topics:
- General execution mode of the system
  - Activate sight mode handling on vehicle-attached [`GetIn`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#GetIn) or player-attached [`SeatSwitchedMan`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#SeatSwitchedMan) events; then handle [`WeaponChanged`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#WeaponChanged) and [`OpticsModeChanged`](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers#OpticsModeChanged) events for player inside gunner/commander seats.
    - Lots of events to handle; some of them work only on vehicle, while others on player unit which could cause inconsistencies esp. with vehicle events and locality
    - Ideally should be handled by system local to the gunner or commander player

  - Leverage CBA state machine framework
    - Seems to be the way to go, but limited visibility on potential issues with it due to lack of usage experience.
    - Triggered on and off by vehicle, executed local to player?

- Sight mode transition definitions
  - Dynamic (script-based on `isKindOf` checks for weapon types, and current sight mode evaluation) or static (config-defined)?

## Limitations and considerations
Outside of inevitable limitations that would be introduced by technical execution of the system, some can already be spotted from design and procedure perspective:

- Higher development overhead per scope
  - Splitting sight mode pool per weapon would also mean that sight vision modes would have to be replicated across the board
    - i.e. if both cannon and ATGM grids support NV mode, we end up requiring 4 modes (Cannon Day, Cannon NV, ATGM Day, ATGM NV) instead of 2 (Single grid, Day and NV)
  - If static sight mode transition rules would be selected for implementation they will need to be described in config too.


- Potential disorientation on weapon switching
  - Ensure that players won't get flashbanged by NV-only mode on weapon switch, or big magnification difference; would need to be evaluated on per combination basis


- Script and mod compatibility
  - Special care needs to be taken that this system will not break - or at least would fail gracefully - for cases when mods subclass affected vehicles or new weapons are added to their turrets via scripting.


## Content affected
This change is expected to affect vehicles such as BMP-1P, BMP-2, _BMP-3, BTR-90 (unconfirmed)_, M2A3 Bradley and M6 Linebacker.

More of western vehicles are expected to be added as COUP continues to be developed.