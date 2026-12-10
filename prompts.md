# Implementation Prompt

Build a 2D roller coaster simulator where users draw a track, run a car along it, and observe live speed and vertical g-force.

## Settled requirements

- The app is both a track-design sandbox and a real-time physics visualization.
- Display normal g-force: the track's normal force on the car divided by the car's weight, as a multiple of standard gravity.
- Stop and mark the run if normal g-force drops below 0 g. Mark values above 3 g and continue the run.
- Use a bright, playful amusement-park style, with colorful readings, lively motion, and clear visuals that keep the physics easy to understand.
- For the Stage 2 preview, calculate speed and signed normal g-force along the reachable track from rest, assuming no friction or air resistance. Show the top speed and peak normal g-force without animating the car.
- For Stage 3, animate the car along the reachable track and provide start, pause/resume, and ride reset controls. Lock track editing during a run or pause.
- Stop and mark the run if normal g-force drops below 0 g. Mark readings above 3 g and continue; allow multiple high-g markers.
- Users edit the track before a run. Lock the track while the car is running.
- Let users set the starting crest height from 0 to 100 m; reject values outside that range.
- Show a large 2D track canvas with start and end markers and draggable control points.
- Draw a smooth curve through the control points and update it when points move.
- Height increases upward in the canvas coordinate system.
- Provide start, pause/resume, and reset controls.
- On narrow windows, stack charts and readings below the track canvas.

## Still to decide

- Whether users can add and delete track control points.
- Charts and remaining output details from `spec.md` are planned for the next stage.

Use `spec.md` as the source of detailed product requirements. Update this prompt as decisions are made. Do not implement behavior that conflicts with a settled requirement.
