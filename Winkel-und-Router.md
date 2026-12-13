# Winkel und Router

*English: [Angles and routers](Angles-and-Routers)*

## Grenzwerte

Abweichung von geradeaus, nach links und rechts gleich:

| | geradeaus | leicht | links / rechts | scharf | wenden |
|---|---|---|---|---|---|
| **Standard** | bis 11° | bis 45° | bis 160° | – | darüber |
| [OSRM](https://github.com/Project-OSRM/osrm-backend/blob/master/include/guidance/turn_instruction.hpp) | bis 20° | bis 40° | bis 120° | unter 180° | 180° |
| [GraphHopper](https://github.com/graphhopper/graphhopper/blob/master/core/src/main/java/com/graphhopper/routing/InstructionsHelper.java) | bis 11,5° | bis 45,8° | bis 103,1° | darüber | nur gleicher Weg |
| [Valhalla](https://github.com/valhalla/valhalla/blob/master/src/baldr/turn.cc) | bis 10° | bis 44° | bis 135° | bis 159° | ab 160° |
| [OsmAnd](https://github.com/osmandapp/OsmAnd/blob/master/OsmAnd-java/src/main/java/net/osmand/router/RouteResultPreparation.java) | bis 5° | bis 45° | bis 120° | bis 150° | darüber |

Am 2026-12-13 aus dem Quellcode gelesen. Spätere Änderungen der Router sind nicht enthalten.

**Standard** ist kein Router, sondern der mittlere Wert von OSRM, GraphHopper und Valhalla mit
der Wendegrenze von Valhalla. Er dient als gemeinsamer Vergleich.

**OsmAnd** sagt „leicht“ nur an Gabelungen an, sonst bis 45° geradeaus.

## Wie die Richtung gemessen wird

In einer Kurve kommt es darauf an, wie weit ein Router vorausschaut. Auch das ist nachgebildet:

| | Richtung einer Straße an der Kreuzung |
|---|---|
| **Standard** | bis zum nächsten Punkt ab 3 m |
| **OSRM** | eigene Regeln, je nach Form der Straße, Spuren und Straßenklasse |
| **GraphHopper** | bis zum nächsten Punkt der leicht vereinfachten Linie |
| **Valhalla** | 15 bis 24 m voraus, je nach Straßenklasse, in ganzen Grad |
| **OsmAnd** | bis zum ersten Punkt ab 10 m |

OSRM lässt außerdem für Autos gesperrte Wege weg. Mündet nur so ein Weg ein, ist dort für OSRM
keine Kreuzung, und es gäbe keine Ansage.

## Was nicht nachgebildet ist

Die Erweiterung vergleicht Winkel und Grenzwert. Router wenden danach weitere Regeln an: Sie
fassen getrennte Fahrbahnen zusammen, sagen „links halten“ oder lassen eine Ansage weg, wo die
Straße einfach weitergeht. Eine echte Ansage kann deshalb abweichen.
