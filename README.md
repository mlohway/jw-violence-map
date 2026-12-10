# Violence and persecution against Jehovah's Witnesses — incident maps

Two map pages that share one look:

- `index.html`: United States, 1935–1950 (data: `data.json`, boundaries: `states.json`)
- `germany.html`: Germany, 1933–1950 (data: `germany.json`, boundaries: `germany_map.json`)

## Publishing on GitHub Pages

1. Put all files in the root of a repository (or in a `docs/` folder).
2. Settings → Pages → Build and deployment → "Deploy from a branch", then pick the branch and folder.
3. The site opens on `index.html`; the tabs in the blue bar switch between the two maps.

The pages load their data with `fetch()`, so open them through a web server (GitHub Pages or `python3 -m http.server`), not by double-clicking the file.

Base map for Germany: Ourednik, A., *historical-basemaps* (world_1938, world_1930 for Danzig, world_1945 for the Soviet zone), github.com/aourednik/historical-basemaps.
