# Development

*Deutsch: [Entwicklung](Entwicklung)*

## How it works

iD keeps the data of every drawn way on its SVG line. The extension reads tags and geometry
there, and turn restrictions from iD's own data model, which it only reads. No requests, no
change to iD's data.

| File | Purpose |
|---|---|
| `content.js` | Runs inside the iD page: finds junctions, measures angles, draws circles, panel and legend. |
| `settings.js` | Defaults, the limits of the routers with their sources, the settings check. |
| `bridge.js` | Passes settings and limits from Chrome's storage to `content.js`. |
| `popup.html`, `popup.js` | The settings popup. |
| `_locales/` | Name and description in English and German. |
| `dev/test.js` | Tests for limits, measuring, access and turn restrictions. |
| `dev/icon/`, `dev/build-icons.js` | Icon artwork and the script that writes the PNG files. |

There is no build step and there are no dependencies at run time.

## Tests

```
node dev/test.js
```

## Compared with real servers

On 2026-12-13, in Montabaur (Germany):

- **OSRM** (demo server, 51 junctions): 159 of 161 directions within 10°, the others 19° and
  27° off. The server rounds directions, so a closer comparison is not possible.
- **Valhalla** (public server, 47 turns): all turns equal, 44 of 47 directions within 1°.
- **GraphHopper** and **OsmAnd**: from the source code only, not compared with a server.

## Changing limits

The limits are in `settings.js`; `content.js` holds a copy as a fallback, and the test checks
that both are equal.
