# Water Glint Shader (WebGL2)

A tiny, framework-free demo that renders **sunlight sparkles (“glints”) on rippling water** using a **WebGL2 fragment shader**.

If you’ve never used shaders before: think of this as a small program that runs on your GPU for **every pixel** on the screen. Instead of drawing shapes, it computes a color for each pixel based on math + time.

## What’s in this repo

- **`index.html`**: a full-screen `<canvas>`
- **`script.js`**: WebGL2 setup + the GLSL shader code

## How it works (high level)

The look is built from a few layered ideas:

- **Ripples**: a multi-octave “FBM” noise function generates a moving height field (fake waves).
- **Normals**: the shader samples height at nearby points to estimate a surface normal (the direction the water “faces”).
- **Sun glints**: bright sparkles appear where the surface normal reflects the sun direction toward the camera (specular highlight).
- **Palette**: a teal/turquoise/cyan palette is blended by wave height + subtle noise to keep it organic.

The key uniforms passed from JavaScript are:

- **`u_time`**: drives animation
- **`u_resolution`**: keeps the shader crisp at any window size / device pixel ratio
- **`u_motionScale`**: set to 0 when `prefers-reduced-motion` is enabled (freezes animation)

## Run locally

You can open `index.html` directly, but some browsers are picky about WebGL + local file URLs.
Serving it locally is the most reliable:

```bash
cd water-glint-shader
python -m http.server 5173
```

Then open:

`http://localhost:5173/`

## “Install” / use it in your own project

This repo is intentionally dependency-free. “Installing” just means copying the files you need.

### Option A: Copy-paste into any website (simplest)

1. Copy `script.js` into your project (or keep it as-is).
2. Copy the `<canvas id="c">` and `<script src="./script.js">` from `index.html`.
3. Make sure the canvas fills the viewport (the CSS in `index.html` already does this).

### Option B: Import it as a module (Vite / bundlers)

1. Rename `script.js` → `waterGlint.js`
2. Export a `mountWaterGlint(canvas)` function from it
3. In your app:

```js
import { mountWaterGlint } from "./waterGlint";

mountWaterGlint(document.querySelector("canvas"));
```

(This repo keeps it as a drop-in script to stay beginner-friendly, but the WebGL code is structured so it’s easy to wrap.)

### Option C: Use it inside React / Next.js

- Create a component that renders a `<canvas ref={...} />`
- Call the WebGL init code inside a `useEffect`
- Reuse the same shader strings and resize loop

If you already have a canvas-based background effect, you can usually just swap in the fragment shader and uniforms.

## Requirements

- A browser that supports **WebGL2** (most modern desktop + mobile browsers do)
- GPU acceleration enabled


