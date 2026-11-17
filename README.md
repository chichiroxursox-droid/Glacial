# GLACIAL

A scroll-driven Arctic visual piece: 723 frames of AI-generated video scrubbed by scroll, with a Three.js particle layer and a monospace HUD on top.

**Live:** https://glacialv1.netlify.app/

## Why it exists

To push the frame-scrub technique further by layering real-time 3D over pre-rendered video.

## How it works

- **Footage.** Four keyframe images (nano-banana) became three Kling 3.0 image-to-video clips, both through the kie.ai API. The clips were stitched with ffmpeg and extracted to 723 JPEGs. Generation ran outside this repo; only the frames are committed.
- **Playback.** `js/app.js` loads the first 10 frames for a fast first paint, then the rest behind a progress loader. ScrollTrigger maps scroll progress to a frame index, which is drawn to a canvas with cover-fit and device-pixel-ratio scaling.
- **3D overlay.** `js/overlays.js` adds a transparent Three.js canvas with snow, dust and sparkle particle systems that fade per scene, plus mouse parallax.
- **HUD.** Coordinates, manifesto lines and labels fade in and out at fixed scroll ranges.

## Stack

Vanilla HTML, CSS and JS. Lenis, GSAP ScrollTrigger and Three.js r147 from CDNs. No build step.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Status and known limits

- All ~185 MB of frames load before scrolling unlocks, so it is slow on weak connections.
- The sound toggle points at `audio/ambient.mp3`, which isn't in the repo (and 404s on the live site), so there is no audio.
- A loop-back cross-fade (`drawFrameBlended`) is written but not wired up.

## Credits

The frame-scrub pipeline (video, to ffmpeg frames, to canvas on scroll) follows Nate Herk's video-to-website workflow, which I first used on [Luminary](https://github.com/chichiroxursox-droid/Luminary). The visual direction was inspired by the Igloo Inc website. Built with Claude Code.
