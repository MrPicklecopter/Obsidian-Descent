# Obsidian Descent

Standalone browser build prepared from the audited project-files(6).zip export.

## Play

The game entry point is index.html. Game code, procedural graphics, physics, styles, fonts and music are embedded in that file. A WebGL2-capable browser is required. Click Descend and press a controller button if gamepad access needs activation.

Move with WASD, arrow keys, the touch stick or controller left stick/D-pad. Slash with Space, left mouse, touch Slash or A/Cross. Dash with Shift, right mouse, touch Dash, B/Circle or RB/R1. Start or Escape opens the menu. Left stick and D-pad navigate menu buttons. A/Cross selects.

Runs live in memory. Reloading starts a new session.

## GitHub Pages

Use Settings → Pages → Deploy from a branch → main → /(root), then Save. The entry file is at the publishing root, and .nojekyll selects static-file publishing. The expected project URL is https://mrpicklecopter.github.io/Obsidian-Descent/.

## Verification

The deployment build passed a local test under /Obsidian-Descent/, including startup with five enemies and forced WebGL context loss, restoration and resume. That test recorded zero external asset requests and zero uncaught browser errors.

Source export SHA-256 is 99159e1f372957ce68f6eaa99ab5ac9d34ccf0ec9f60b365e711b019ad0edfef.

## Known audit findings

The current v6 source has three confirmed issues. The local leaderboard can remain over a restarted run. Audio sliders require pointer input because menu navigation skips range inputs. Multi-source audio cues can exceed the intended 16-voice budget. Physical controller behavior, device performance and audio quality need owner verification.

## Notices

See THIRD_PARTY_NOTICES.md and licenses/ for bundled dependency and font notices.
