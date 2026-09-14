# Zelin Guan - Interactive Locker Portfolio

Website: https://zelinguan.com/

## GitHub Pages version - 2026-09-14

The latest locker website is published by GitHub Actions from the validated static build, not from the legacy pegboard source folders.

- zelin-pages-build.zip: validated static website including all media except the long video.
- zelin-portfolio-long-news.zip: long news video restored by the publishing workflow.
- zelin-portfolio-source.zip: current source and static build configuration.
- zelin-portfolio-media.zip: magazine pages, short news, social screenshots and podcast.

To edit and rebuild: extract the three zelin-portfolio ZIP files into the same empty directory. Install Node.js 22.13 or newer, run npm ci, then npm run build:pages. Output is dist-static. For local preview use npx vite --config vite.static.config.ts.

The app, public and package files expanded at the repository root are legacy files. The current source is in zelin-portfolio-source.zip. The workflow does not build the legacy files.

Features: five independently opening doors, handle interaction, 3D depth occlusion, flipbook magazine, two news videos, social gallery and podcast. Environment lighting is bundled locally.
