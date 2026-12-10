# Roller Coaster Track Simulator

## Purpose

Let a user draw a 2D roller coaster track, run a car along it, and observe the car's speed and vertical g-force in real time.

## Core experience

1. Before the run, the user edits a track on a 2D canvas by dragging its control points. The track is locked while the car is running.
2. The user sets the car's starting height and starts the simulation.
3. The car moves along the track while live speed and g-force readings update.
4. The user can pause, resume, or reset the run and inspect any failure markers.

## Track editor

- Show a large track canvas with visible start and end markers and draggable track control points.
- Use a smooth curve through the edited points. Updating a point updates the curve and ride calculations.
- Show the track and car in a consistent 2D coordinate system, with height increasing upward.
- Provide a starting crest height in the range 0–100 m and simulation controls (start, pause/resume, reset). Reject values outside this range.
- Keep the interface usable at narrower window sizes; charts and readings may stack below the canvas.

## Simulation and physics

- Treat the car as a point mass constrained to the track.
- Assume the car starts from rest at the selected starting height. Ignore friction and air resistance.
- Calculate speed from conservation of energy:

  `v = sqrt(2 * g * (h0 - h))`

  where `h0` is the starting height, `h` is the car's current height, and `g` is gravitational acceleration. The simulation must handle points above the starting height without producing an invalid square root; the initial implementation can stop the car at the highest reachable point.
- Calculate normal force from the local track slope, signed curvature, and speed. Display normal g-force as the normal force divided by the car's weight, in multiples of standard gravity (g). The implementation must document its sign convention and verify the result on a straight section, a crest, and a valley.
- Advance the car along the curve using the calculated speed, so its position and displayed readings stay synchronized.

## Outputs

- Animated car following the track.
- Live speed reading, displayed in m/s.
- Live normal g-force reading, displayed as a multiple of g.
- Charts below the track canvas showing speed and normal g-force over track position for the current run.
- Failure markers placed on the track and corresponding chart locations.

## Failure behavior

- Mark locations where the calculated normal force is negative; this means the track cannot keep the car in contact under the point-mass model.
- Mark locations where the absolute vertical g-force exceeds a configurable limit. Use 3 g as the initial default; make the limit visible to the user.
- Explain each marker with a short label or tooltip. These markers are simulation feedback, not a ride score.

## Look and feel

- Clean, readable interface centered on a large 2D track canvas.
- Put live numeric readings near the canvas and the charts below it.
- Make draggable points, start/end markers, the car, and failure markers visually distinct.
- Keep controls and labels understandable without requiring the user to know the equations.

## Validation

- Check speed against the energy equation at known height differences.
- Check normal g-force on a straight track, at the bottom of a valley, and at the top of a crest with known radius and speed.
- Confirm that negative normal force and the configured g-force limit produce markers at the correct track locations.

## Out of scope

- Friction and air resistance.
- Motorized lift hills or powered sections.
- Full 360-degree loops.
- Gamified scoring for thrill or excitement.

## Open decisions

- Should the user be able to add and delete control points, or only move a fixed set?
- Track editing is limited to before a run; the track is locked during simulation.
- Should the g-force limit be adjustable, or is a fixed 3 g limit enough for the first version?
- Should charts use track position, elapsed time, or allow switching between both?
