# Installieren

*English: [Installation](Installation)*

Die Erweiterung ist nicht im Chrome Web Store. Sie wird als entpackte Erweiterung geladen.

## Installieren

1. Das [neueste Release](https://github.com/WizoneDE/osm-turn-angle/releases/latest)
   öffnen und *Source code (zip)* herunterladen. Entpacken.
2. `chrome://extensions` öffnen und oben rechts den **Entwicklermodus** einschalten.
3. **Entpackte Erweiterung laden** und den entpackten Ordner wählen (der mit
   `manifest.json`). Unter Windows legt **Alle extrahieren** darin einen zweiten,
   gleichnamigen Ordner an; den inneren wählen, sonst meldet Chrome, die Manifest-Datei
   fehle.
4. [openstreetmap.org](https://www.openstreetmap.org) öffnen, **Bearbeiten** (iD) klicken
   und die Seite einmal neu laden.

## Aktualisieren

1. Das neue *Source code (zip)* herunterladen und über den alten Ordner entpacken (oder in
   einen neuen Ordner, den du stattdessen lädst).
2. In `chrome://extensions` auf der Karte der Erweiterung den Pfeil zum Neuladen klicken.
3. Den iD-Tab neu laden.

## Voraussetzungen

- Ein aktuelles Chrome oder ein anderer Chromium-Browser mit Manifest V3 (Edge, Brave …).
- Der Editor iD auf `openstreetmap.org` / `www.openstreetmap.org`. Andere Seiten bleiben
  unberührt.

## Erste Schritte

1. Etwa auf Zoomstufe 16 oder mehr hineinzoomen und **eine** Straße auswählen.
2. Jede Kreuzung im Bild bekommt einen Buchstaben, jede dort weiterführende Straße einen
   Kreis mit dem Winkel. Die [Übersicht](Karte-und-Uebersicht#die-übersicht) listet
   dieselben Richtungen mit den Straßennamen.
3. In der Übersicht einen Router wählen, um ihn mit dem Standard zu vergleichen.
4. In der Übersicht **Legende** aufklappen: Sie zeigt die Bereiche des gewählten Routers
   und alle Zeichen.
