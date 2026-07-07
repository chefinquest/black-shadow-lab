# Black Shadow Lab

A browser-based WebGL webcam experiment inspired by “this website only works with the color black.” Bright pixels mostly pass through, while black clothing, hair, corners, and shadows become glassy, chromatic shader material.

## Features

- Live webcam processing with `getUserMedia`
- Fragment shader that gates the effect by luminance, so only dark regions distort
- Five shader modes: **Glass**, **Ink**, **Ribbon**, **Xray**, and **Void**
- Adjustable black threshold, glass bend, shadow smear, chromatic pull, and grain
- Webcam stream stays local in the browser; no uploads, no server
- Synthetic fallback feed if camera permission is blocked
- Static single-file deployment: just open `index.html`

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

Localhost and GitHub Pages are secure contexts for camera access.

## Keyboard shortcuts

- `Space` — start/request camera
- `S` — save PNG

## Notes

This is intentionally a playful homage, not a clone of any specific site. The implementation is standalone HTML/CSS/JS/WebGL.
