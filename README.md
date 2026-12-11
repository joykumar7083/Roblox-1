# Blocky video render (GitHub Actions)

Renders the full-quality frame sequence for the blocky 3D story short
**"I BECAME THE KING'S JESTER..."** (2523 frames, 720x960, 30fps) on
GitHub-hosted runners, in 12 parallel chunks of 210 frames.

## How it works

- Pushing to `main` (or running the workflow manually) starts
  `.github/workflows/render.yml`.
- Each matrix job renders its frame range with Remotion + Three.js
  (software WebGL via SwiftShader) and uploads the JPEG frames as an artifact.
- The `combine` job downloads all frames, verifies the set is complete
  (0-2522, no gaps), encodes a silent H.264 mp4 with ffmpeg, and publishes it
  to the `kings-jester-render` release (also kept as a workflow artifact).
- The mixed audio track is not in this repo; it is muxed into the silent mp4
  locally afterwards.

## Notes

- `projects/kings-jester/final.json` has `"audio": null` on purpose: the
  sequence render needs no audio file.
- The caption font (Poppins Bold, SIL OFL — see `public/fonts/OFL-Poppins.txt`)
  is downloaded from the google/fonts repo during the workflow instead of
  being committed as a binary.
