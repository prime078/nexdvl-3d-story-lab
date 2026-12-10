NEXDVL 3D Story Lab
A cloud-first, browser-based 3D storytelling prototype built with Three.js.
What is included
Procedural reusable cartoon character (no downloaded character model)
Idle, walk, run, sleep, look-around and surprise animation states
Studio, bedroom and city-block environment presets
Responsive Android-friendly control panel
GitHub Pages deployment workflow
GitHub Actions workflow for a short MP4 render test using Chromium + FFmpeg
Important rendering notes
The live preview renders WebGL in the browser. The MP4 workflow runs a headless Chromium browser on a GitHub-hosted runner and captures frames before encoding them with FFmpeg.
The initial silent render workflow is intentionally capped at 60 seconds for testing and outputs a clean full-frame 1280×720 MP4. It is not yet a production-ready 8–10 minute renderer. First verify the character, animation continuity, rendering speed, artifact size and audio pipeline. Longer episodes require scene chunking, deterministic timeline control, audio mixing and render-time testing.
GitHub Actions standard runners are free for public repositories, but runner capacity, job limits, artifact storage and platform policies still apply. Do not add a payment method or enable paid usage for this project.
Setup from an Android browser
Create a public GitHub repository named nexdvl-3d-story-lab.
Upload all files from this project ZIP to the repository root.
Open Settings → Pages and select GitHub Actions as the build and deployment source.
Open the Actions tab and run Deploy NEXDVL 3D Story Lab.
After deployment, open the Pages URL on your Android browser.
Render a preview
Open Actions.
Select Render 3D Preview MP4.
Choose Run workflow and leave the duration at 10 seconds for the first test.
Open the completed workflow run and download the nexdvl-preview-mp4 artifact.
Run locally (optional; not required for the cloud workflow)
npm install
npm run dev
Next milestones
Approve character proportions and silhouette.
Improve rigging, foot contact, facial expressions and animation blending.
Build reusable bedroom, street, home and interior sets.
Add timeline-driven scene sequencing and subtitle tracks.
Add narration/audio mixing and longer scene-by-scene rendering. The current MP4 test has no audio.
Test 1080p output and longer render jobs.
