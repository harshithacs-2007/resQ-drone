# resQ crew

A GPS-style search-and-rescue mission dashboard.

## Dashboard

- Fixed, top-down hybrid map: Esri satellite imagery beneath a flat OpenStreetMap road-and-place overlay, with Esri transport/place references.
- The map camera remains static. The aircraft, flight path, survivor positions and mission panels are layered above the map.
- The embedded place label over the running-ground tile is masked with a matching satellite-image patch; map attribution remains visible.
- The aircraft starts at the launch point, flies a compact search loop in the mapped area, and returns to its launch point during a 150-second sequence.
- Five people are shown as separate markers at one shared location near launch. Four additional people appear on nearby pathway positions after the scan.
- The map control and side panel count update together: 00 initially, 05 after 60 seconds, and 09 after 78 seconds.
- The dashboard includes selectable normal, Raspberry Pi link-failure and sensor-failure presentation states.

## Run

Open `index.html` in a modern browser. An internet connection is required for satellite imagery, map tiles and fonts.

## Data integrity

The aircraft movement, flight instruments, sensor readings, failure states and survivor detections are illustrative mission-replay values. They are not live telemetry and are not connected to the physical aircraft or sensors. Do not use this interface for real-world flight control or rescue dispatch without verified telemetry, validated coordinates and operational safety checks.
