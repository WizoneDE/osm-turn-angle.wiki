# Installation

*Deutsch: [Installieren](Installieren)*

The extension is not in the Chrome Web Store. You load it as an unpacked extension.

## Install

1. Open the [latest release](https://github.com/WizoneDE/osm-turn-angle/releases/latest)
   and download *Source code (zip)*. Unpack it.
2. Open `chrome://extensions` and switch on **Developer mode** (top right).
3. Click **Load unpacked** and choose the unpacked folder, the one that contains
   `manifest.json`. On Windows, **Extract All** creates a second folder of the same name
   inside the first; choose the inner one, or Chrome reports that the manifest file is
   missing.
4. Open [openstreetmap.org](https://www.openstreetmap.org), click **Edit** (iD) and reload
   the page once.

## Update

1. Download the new *Source code (zip)* and unpack it over the old folder (or into a new
   folder that you load instead).
2. In `chrome://extensions`, click the reload arrow on the extension's card.
3. Reload the iD tab.

## Requirements

- A current Chrome or another Chromium browser with Manifest V3 (Edge, Brave …).
- The iD editor on `openstreetmap.org` / `www.openstreetmap.org`. Other sites are not
  touched.

## First steps

1. Zoom in to about level 16 or more and select **one** road.
2. Each junction in view gets a letter, each road continuing there a circle with the angle.
   The [panel](Map-and-Panel#the-panel) lists the same turns with the road names.
3. Choose a router in the panel to compare it with the standard.
4. Open **Legend** in the panel to see the ranges of the chosen router and all marks.
