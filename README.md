# XMVora website v4

English showcase with centered XMVora branding. Screenshots, modules, commands, extras, Teams explanation and FAQ are on index.html. Downloads and installation have a dedicated downloads.html. features.html only redirects to the homepage catalog.

Serve with `python -m http.server 8090 --bind 0.0.0.0` from this directory. No dependencies, external fonts, analytics, CDN scripts or build step. Open http://localhost:8090/ in a browser. File viewers that block local assets are not supported as a full website preview.

The GitHub Pages workflow is included for optional deployment. No repository/domain or public deployment has been created.

Catalog: exported from the actual 0.15.0 development client, 150 modules + 50 commands + 17 other tools. Loaded near the catalog viewport; only 24 rows initially render. Screenshots use compressed WebP and native lazy loading. Mob artwork is original inline-vector-style SVG, not official textures.

Downloads contain the built JAR, matching buildable source, GPL and attribution notice. Always distribute the matching source alongside the binary.
