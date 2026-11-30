# Katyayni Birthday Website

This is a static HTML/CSS/JavaScript website. It is ready to deploy on Render as a **Static Site**.

## Deploy on Render

1. Upload this complete project folder to a GitHub repository.
2. In Render, choose **New + → Static Site** and connect the repository.
3. Set the root directory to the project folder (or leave it blank if `index.html` is at the repository root).
4. Build command: `echo "No build required"`
5. Publish directory: `.`
6. Click **Create Static Site**.

A `render.yaml` Blueprint is included with the static-site configuration. If using Render Blueprint, connect the repository and let Render read this file.

## Important

- Keep `index.html`, `render.yaml`, `README-RENDER.md`, and the `assets/` folder together.
- The birthday song is stored locally at `assets/muqabil-aa.mp3`; it does not depend on an external music URL.
- The song attempts to start after the correct password is entered. If the browser blocks playback, use the floating **Play song** control.
- The password gate is client-side only and is not secure authentication.
