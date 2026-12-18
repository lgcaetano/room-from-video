# Room from video

[Explore the room](https://lgcaetano.github.io/room-from-video/)

An interactive model of a single office reconstructed from a 12.73-second phone recording. Camera poses and a shared layout were fitted to annotated landmarks. The furniture, walls and lighting were modeled procedurally, with Blender Cycles lighting baked into the web model.

- **Walk** with WASD or the arrow keys. Drag to look around. Tap a clear spot on the floor or the map to move.
- **Cutaway** shows the layout from outside. Orbit by dragging and use the plan control for a top view.
- **Renders** contains five path-traced views.
- **Compare** pairs six frames from the recording with the reconstructed views. Reference frames are blurred and the original notes on the glass have been replaced.

The download button saves a self-contained GLB. Physical scale, hidden surfaces and the skyline are approximate. Walk and Cutaway use Three.js and require WebGL 2.

This repository contains the static site. Serve the root directory over HTTP for local testing.
