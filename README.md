# Md Ehtesham — portfolio

Static GitHub Pages site. Serve this directory with any static HTTP server, for example
`python -m http.server 5248 --bind 127.0.0.1`. All asset paths are relative.
No build or external CDN is required for visitors.

The photograph was adapted with studio lighting and a hoodie. It is a transparent
WebP layer. CSS supplies the fallback.
Project illustrations are original SVGs.

To rebuild the checked-in browser module after editing scene-source.js, use Node.js
and run these commands in the repository directory:

```sh
npm install --no-save --package-lock=false three@0.187.0 esbuild@0.28.2
npx esbuild scene-source.js --bundle --format=esm --minify --outfile=assets/scene.js
```

Font and Three.js license files are under assets. Keep the original Resume.pdf and
profile.jpg when deploying. Confirm the contact details in the PDF before publication.

The browser loads assets/portrait.glb, a lighter version of the Blender bust.
It has nine objects and 109,632 triangles. Keep angles.webp and ehtesham.webp
beside it. The web export references these maps via EXT_texture_webp.
Only load the scene over HTTP. Reduced motion, data saving and WebGL errors
leave the static portrait visible.

The GLB stores the unrigged mesh. The site applies the portrait shaders,
eye and eyelid controls, breathing and the spine rig at runtime. Edit
portrait-source.js, expression.js or spine.js and rebuild the browser bundle.
Drag the face or use the arrow keys, Home and End. Tap or press Escape to reset.

The portrait is a static WebP. Only the decorative shapes use WebGL.
