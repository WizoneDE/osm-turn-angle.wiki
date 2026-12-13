# Entwicklung

*English: [Development](Development)*

## Wie es funktioniert

iD hält die Daten jedes gezeichneten Ways an dessen SVG-Linie. Dort liest die Erweiterung Tags
und Geometrie, die Abbiegeverbote aus iDs eigenem Datenmodell, das sie nur liest. Keine
Anfragen, keine Änderung an iDs Daten.

| Datei | Zweck |
|---|---|
| `content.js` | Läuft in der iD-Seite: findet Kreuzungen, misst Winkel, zeichnet Kreise, Übersicht und Legende. |
| `settings.js` | Voreinstellungen, Grenzwerte der Router mit Quellen, Prüfung der Einstellungen. |
| `bridge.js` | Reicht Einstellungen und Grenzwerte aus Chromes Speicher an `content.js` weiter. |
| `popup.html`, `popup.js` | Das Einstellungs-Popup. |
| `_locales/` | Name und Beschreibung auf Englisch und Deutsch. |
| `dev/test.js` | Tests für Grenzwerte, Messung, Zufahrt und Abbiegeverbote. |
| `dev/icon/`, `dev/build-icons.js` | Icon-Vorlagen und das Skript, das die PNG-Dateien schreibt. |

Es gibt keinen Build-Schritt und zur Laufzeit keine Abhängigkeiten.

## Tests

```
node dev/test.js
```

## Vergleich mit echten Servern

Am 2026-12-13 in Montabaur:

- **OSRM** (Demo-Server, 51 Kreuzungen): 159 von 161 Richtungen höchstens 10° auseinander, die
  anderen 19° und 27°. Der Server rundet die Richtungen, genauer geht der Vergleich nicht.
- **Valhalla** (öffentlicher Server, 47 Abbiegungen): alle Richtungsklassen gleich, 44 von 47
  Richtungen höchstens 1° auseinander.
- **GraphHopper** und **OsmAnd**: nur nach dem Quellcode, nicht mit einem Server verglichen.

## Grenzwerte ändern

Die Grenzwerte stehen in `settings.js`; `content.js` hat eine Kopie als Rückfall, und der Test
prüft, dass beide gleich sind.
