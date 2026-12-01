# Akeshma 115kV/13.8kV S/S: substation build simulator

An interactive 3D/2D simulator that follows a 115/13.8kV gas-insulated (GIS) substation from empty land to energization, in 12 construction stages.

**Live:** https://akeshma.github.io/substation-simulator/

## What it shows

- 3D site model with a construction timeline (survey, earthworks, grounding, foundations, buildings, steel, HV equipment, MV and auxiliaries, protection and SCADA, testing, energization)
- 2D site plan and switching single-line diagram, synced to the timeline
- Guided tours of the GIS hall, control building and 13.8kV switchgear building
- GIS bay cutaways (line bay, transformer bay, bus coupler) with gas compartments, switching states and current path
- Grounding grid view with an earth fault study: grid resistance, GPR map, touch and step checks (simplified IEEE 80)
- Transformer details: inside a 67 MVA transformer (cooling, on-load tap changer) and the 13.8kV cable link to the switchgear building
- 13.8kV building tour with a card for every panel type
- Click any item for its role, typical ratings and commissioning tests
- Step-by-step energization sequence

## Notes

This is an educational tool for engineers in training. Ratings and test values are typical figures based on IEC and IEEE practice; they are not taken from any utility specification. A real project follows its own specifications, data schedules and approved procedures. Durations are illustrative.

Built with [three.js](https://threejs.org/) (r128). Single file, no build step: open `index.html` in a browser.
