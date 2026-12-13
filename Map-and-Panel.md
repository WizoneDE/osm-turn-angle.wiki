# Map and panel

*Deutsch: [Karte und Übersicht](Karte-und-Uebersicht)*

## Circles on the map

The number is the deviation from straight on: 0° is straight ahead, 90° a right angle.

| Left | Right | Meaning |
|---|---|---|
| <img src="images/slight-left.svg" width="28" alt="slight left"> | <img src="images/slight-right.svg" width="28" alt="slight right"> | slight left / slight right |
| <img src="images/left.svg" width="28" alt="left"> | <img src="images/right.svg" width="28" alt="right"> | left / right |
| <img src="images/sharp-left.svg" width="28" alt="sharp left"> | <img src="images/sharp-right.svg" width="28" alt="sharp right"> | sharp left / sharp right |

| Circle | Meaning |
|---|---|
| <img src="images/straight.svg" width="28" alt="straight on"> | straight on |
| <img src="images/uturn.svg" width="28" alt="U-turn"> | U-turn |
| <img src="images/near.svg" width="28" alt="uncertain"> | at most 0.5° from a limit: the turn is uncertain, the arrow shows the measured one |
| **A**, **B** … | the junction, as in the panel |

Which angle belongs to which turn depends on the router, see
[Angles and routers](Angles-and-Routers).

## Half transparent circles

Half transparent means: **not allowed for cars, so not valid for routing.** The circle is
shown for information only. The panel gives the reason after “⊘”:

| Reason | When |
|---|---|
| one-way street | the road is one-way against this direction |
| no access | `access`, `vehicle`, `motor_vehicle` or `motorcar` (also `:forward` / `:backward`) is `no`, `private`, `agricultural`, `forestry` …; a `busway` without access for cars |
| turn restriction | a restriction relation with this junction as `via` forbids the turn (`no_…`) or prescribes another one (`only_…`) |

The most specific key decides: `access=no` with `motor_vehicle=yes` is open. `destination`,
`customers` and `delivery` stay normal, because some trips are allowed. Restrictions that
except cars, or that only apply to other vehicles, do not count.

Not evaluated: time-limited bans (`:conditional`) and turn restrictions via another way.

## The panel

- One row per turn, grouped by junction. **Standard** is always listed; a chosen router gets
  its own column. Yellow text: the router disagrees with the standard.
- **⇄** reverses the direction of travel at junctions in the middle of the selected road.
- **≈** the road is only partly loaded, so the angle is inexact. Move the map to load more.
- **Legend** shows the ranges of the chosen router as a dial and explains all marks.
- The panel can be dragged and collapsed.

## Settings

The toolbar icon opens them; changes apply at once in all open iD tabs.

| Setting | Effect |
|---|---|
| Show turn angles | Everything on or off |
| Overview on the map | The panel |
| Write the direction next to the circle | Text such as “slight left” on the map |
| Include footways, cycleways and paths | Also shows paths (off by default) |
| Angle limits of | Standard, OSRM, GraphHopper, Valhalla or OsmAnd |
| Language | German or English |
