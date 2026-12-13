# Angles and routers

*Deutsch: [Winkel und Router](Winkel-und-Router)*

## Limits

Deviation from straight on, the same to the left and to the right:

| | straight on | slight | left / right | sharp | U-turn |
|---|---|---|---|---|---|
| **Standard** | to 11° | to 45° | to 160° | – | above |
| [OSRM](https://github.com/Project-OSRM/osrm-backend/blob/master/include/guidance/turn_instruction.hpp) | to 20° | to 40° | to 120° | below 180° | 180° |
| [GraphHopper](https://github.com/graphhopper/graphhopper/blob/master/core/src/main/java/com/graphhopper/routing/InstructionsHelper.java) | to 11.5° | to 45.8° | to 103.1° | above | same road only |
| [Valhalla](https://github.com/valhalla/valhalla/blob/master/src/baldr/turn.cc) | to 10° | to 44° | to 135° | to 159° | from 160° |
| [OsmAnd](https://github.com/osmandapp/OsmAnd/blob/master/OsmAnd-java/src/main/java/net/osmand/router/RouteResultPreparation.java) | to 5° | to 45° | to 120° | to 150° | above |

Read from the source code on 2026-12-13. Later changes in the routers are not included.

**Standard** is not a router. It is the middle value of OSRM, GraphHopper and Valhalla, with
the U-turn limit of Valhalla, and serves as a common reference.

**OsmAnd** announces “slight” only at forks, otherwise straight on up to 45°.

## How the direction is measured

In a curve it matters how far ahead a router looks. The extension reproduces this too:

| | Direction of a road at the junction |
|---|---|
| **Standard** | to the next point at least 3 m away |
| **OSRM** | own rules, depending on the shape of the road, its lanes and class |
| **GraphHopper** | to the next point of the slightly simplified line |
| **Valhalla** | 15 to 24 m ahead depending on the road class, in whole degrees |
| **OsmAnd** | to the first point at least 10 m away |

OSRM also leaves out roads closed to cars. Where only such a road joins, there is no junction
for OSRM and nothing would be announced.

## What is not reproduced

The extension compares angle and limit. Routers then apply further rules: they merge the
carriageways of a dual carriageway, say “keep left”, or leave out an instruction where the
road simply goes on. A real announcement can therefore differ.
