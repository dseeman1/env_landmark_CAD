# Landmark CAD

Interactive 3D models of landmarks, buildings and street scenes, mostly in New York City and Québec. Each model is a single self-contained HTML file that opens in any modern browser. No install, no build step, no internet connection required.

## Viewing the models

**Online:** if GitHub Pages is enabled for this repo, browse the collection at
https://dseeman1.github.io/env_landmark_CAD/

**Locally:** clone or download the repo and open `index.html` in your browser. It links to every viewer. You can also open any viewer file directly.

```bash
git clone https://github.com/dseeman1/env_landmark_CAD.git
cd env_landmark_CAD
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Note: GitHub's file browser shows the HTML source rather than rendering it, so use Pages or a local copy to see the models.

## The models

### New York City

| Model | File |
|---|---|
| Bryant Park Lamp Standard | `bryant-park-lamp-viewer-v3.html` |
| East River Ferry Drive, Greenpoint | `greenpoint-ferry-drive-v112.html` |
| Kips Bay Setback Building | `kips-bay-building-viewer-v1.html` |
| Long Island City Courthouse | `lic-courthouse-v19.html` |
| Madison Square Garden | `msg-building-v18 (1).html` |
| Madison Square Garden Tower (second Diana, 1893) | `msg-tower-v6-second-diana-1893 (1).html` |
| Upper East Side, New Year's Eve (c. 2010 to 2014) | `ues-nye-viewer-v1.html` |

### Québec

| Model | File |
|---|---|
| Old Post Office & Champlain Monument, Québec City | `quebec_postoffice_viewer_v1.html` |
| Saint-Jacques Steeple and Surroundings, Montréal | `saint-jacques-v2.html` |
| Rue Sainte-Catherine at Night, Montréal | `ste-catherine-night-v2.html` |
| Saint-Matthieu de Beloeil | `church-v7-viewer.html` |

### New England

| Model | File |
|---|---|
| Building 300, Gateway Hills, Nashua NH | `building300_viewer_v3.html` |
| Goessmann Laboratory, Three Eras | `goessmann-v10.html` |

## Controls

Every viewer uses standard orbit controls:

- **Rotate:** left-click and drag (one finger on touch screens)
- **Pan:** right-click and drag (two fingers on touch screens)
- **Zoom:** scroll wheel (pinch on touch screens)

Some viewers add their own options, such as time-of-day or era toggles. Look for on-screen panels and buttons.

## How it's built

- Rendered with [three.js](https://threejs.org/), with the library and all geometry bundled directly into each HTML file.
- Each file stands alone, so any one of them can be copied, emailed or hosted on its own.
- File sizes range from under 1 MB to about 11 MB depending on the level of detail.

## File naming

The version number in each file name (for example `-v19`) is the iteration of that model.

## Adding a model

1. Drop the new viewer HTML file into the repo root.
2. Add a link to it in `index.html` under the right region.
3. Add a row for it in the tables above.
