# resQ crew

Search-and-rescue mission-control interface focused on the VIT Chennai running ground.

## Dashboard

- A light, readable street-map basemap with 3D building extrusions beneath the map labels.
- A fixed map camera; aircraft, flight path, survivor locations and telemetry panels form the interactive overlay.
- An automatic 150-second mission sequence. The aircraft begins on the ground, follows a compact route around the running ground, and returns to the launch point.
- Eleven people represented as five map locations: one grouped location containing seven people and four scattered individual locations.
- Click a location in the register or on the map to inspect its coordinates. Use the map controls to show or hide the flight path and person markers.

## Run

Open `index.html` in a modern browser. An internet connection is required for the MapLibre library, fonts and OpenFreeMap vector tiles.

## Data integrity

The aircraft movement, flight instruments, sensor readings and survivor detections are illustrative values for the presentation. They are not live telemetry and are not currently connected to the physical aircraft or sensors. Do not use this interface for real-world flight control or rescue dispatch without verified telemetry, validated coordinates and operational safety checks.

The map is centered on the mapped VIT Running Ground location. Confirm the authorized flight boundary and actual target coordinates before any field operation.
