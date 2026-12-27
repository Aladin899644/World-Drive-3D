# World Drive 3D

A browser-based 3D map prototype centered on Dhaka, Bangladesh.

## Current prototype
- Interactive pan, zoom, rotate and pitch controls (MapLibre GL JS).
- OpenFreeMap Liberty vector style with 3D building extrusions where OpenStreetMap building data is available.
- Search for places in Dhaka using Nominatim.
- Browser geolocation button.
- Responsive dark control panel for desktop and mobile.

## Run locally
Open `index.html` through a local static web server (recommended) or deploy the repository with GitHub Pages. No build step or API key is required for this prototype.

## Data and limitations
- Map tiles/style: OpenFreeMap.
- Map data: © OpenStreetMap contributors.
- Place search: Nominatim (OpenStreetMap). Please use it responsibly and follow its usage policy.
- This is not a pixel-perfect Google Maps clone and does not include Google's proprietary satellite imagery or photorealistic 3D mesh. Building shapes/heights depend on available OpenStreetMap data; coverage and detail vary by neighborhood.
- The current version is a map prototype, not yet a driving game. Vehicle controls, 3D car assets, road-following and collision physics are future steps.

## Next milestones
1. Validate Dhaka building and road coverage.
2. Add a drivable 3D vehicle and camera modes.
3. Add road-aware movement and collision/physics.
4. Add traffic and expand map coverage.
