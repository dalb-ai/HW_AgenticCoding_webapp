# Agent Instructions

## Project guidance

- Read `spec.md` before changing the app. Treat it as the source of truth for product behavior.
- Use `prompts.md` as a concise implementation summary, and keep it aligned with settled decisions in `spec.md`.
- The app is currently a dependency-free, single-page project in `index.html`. Keep it that way unless the user approves a framework, dependencies, or a larger file restructure.
- Preserve the agreed physics and interaction behavior: the cart stays constrained to the track, negative normal g-force is marked as a warning, values above 3 g are marked, and hills above the starting height are caught by the pre-run check.
- Preserve the playful, readable visual style, responsive layout, vertical supports, and three-car train unless the user asks to change them.

## How to work

- Make changes in stages. Before beginning a new stage or adding scope the user has not requested, describe the proposed work and get approval.
- When the user directly requests a change, implement it without asking them to approve the same change again.
- Prefer small, focused edits that fit the existing app. Avoid adding dependencies for features that can be implemented with the current HTML, CSS, SVG, and JavaScript.
- Do not run tests unless the user asks. If you do run checks, state what you ran and what passed. Be clear when browser behavior has not been verified.
- After a change, summarize the files changed and any behavior or limitations the user should know about.
