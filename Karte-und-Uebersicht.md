# Karte und Übersicht

*English: [Map and panel](Map-and-Panel)*

## Kreise auf der Karte

Die Zahl ist die Abweichung von geradeaus: 0° ist geradeaus, 90° ein rechter Winkel.

| Links | Rechts | Bedeutung |
|---|---|---|
| <img src="images/slight-left.svg" width="28" alt="leicht links"> | <img src="images/slight-right.svg" width="28" alt="leicht rechts"> | leicht links / leicht rechts |
| <img src="images/left.svg" width="28" alt="links"> | <img src="images/right.svg" width="28" alt="rechts"> | links / rechts |
| <img src="images/sharp-left.svg" width="28" alt="scharf links"> | <img src="images/sharp-right.svg" width="28" alt="scharf rechts"> | scharf links / scharf rechts |

| Kreis | Bedeutung |
|---|---|
| <img src="images/straight.svg" width="28" alt="geradeaus"> | geradeaus |
| <img src="images/uturn.svg" width="28" alt="wenden"> | wenden |
| <img src="images/near.svg" width="28" alt="unsicher"> | höchstens 0,5° von einer Grenze entfernt: Richtung unsicher, der Pfeil zeigt die gemessene |
| **A**, **B** … | die Kreuzung, wie in der Übersicht |

Welcher Winkel zu welcher Richtung gehört, hängt vom Router ab, siehe
[Winkel und Router](Winkel-und-Router).

## Halbtransparente Kreise

Halbtransparent heißt: **mit dem Auto nicht erlaubt, also fürs Routing nicht gültig.** Der
Kreis steht nur zur Information da. Den Grund nennt die Übersicht hinter „⊘“:

| Grund | Wann |
|---|---|
| Einbahnstraße | Einbahnstraße in Gegenrichtung |
| Zufahrt gesperrt | `access`, `vehicle`, `motor_vehicle` oder `motorcar` (auch `:forward` / `:backward`) ist `no`, `private`, `agricultural`, `forestry` …; ein `busway` ohne Freigabe für Autos |
| Abbiegeverbot | eine Abbiege-Relation mit dieser Kreuzung als `via` verbietet die Richtung (`no_…`) oder schreibt eine andere vor (`only_…`) |

Der speziellste Schlüssel entscheidet: `access=no` mit `motor_vehicle=yes` ist offen.
`destination`, `customers` und `delivery` bleiben normal, weil manche Fahrten erlaubt sind.
Verbote, die Autos ausnehmen oder nur für andere Fahrzeuge gelten, zählen nicht.

Nicht ausgewertet: zeitlich begrenzte Verbote (`:conditional`) und Abbiegeverbote über
einen Zwischenweg.

## Die Übersicht

- Eine Zeile je Richtung, gruppiert nach Kreuzung. **Standard** steht immer da; ein
  gewählter Router bekommt eine eigene Spalte. Gelbe Schrift: Der Router urteilt anders als
  der Standard.
- **⇄** kehrt die Fahrtrichtung an Kreuzungen im Verlauf der gewählten Straße um.
- **≈** Die Straße ist nur teilweise geladen, der Winkel also ungenau. Karte verschieben, um
  mehr zu laden.
- **Legende** zeigt die Bereiche des gewählten Routers als Winkelkreis und erklärt alle
  Zeichen.
- Die Übersicht lässt sich verschieben und einklappen.

## Einstellungen

Das Symbol in der Symbolleiste öffnet sie; Änderungen gelten sofort in allen offenen iD-Tabs.

| Einstellung | Wirkung |
|---|---|
| Abbiegewinkel anzeigen | Alles ein oder aus |
| Übersicht auf der Karte | Die Übersicht |
| Richtung neben den Kreis schreiben | Text wie „leicht links“ auf der Karte |
| Auch Fuß-, Radwege und Pfade | Zeigt auch Wege (anfangs aus) |
| Winkelgrenzen von | Standard, OSRM, GraphHopper, Valhalla oder OsmAnd |
| Sprache | Deutsch oder Englisch |
