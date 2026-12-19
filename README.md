# Volumetric Raymarching Studio

WebGL SDF metaballs, raymarched per pixel in a fragment shader. There's no mesh anywhere — the scene is a signed distance function (a smooth-min blend of spheres over a ground plane), and every pixel marches a ray through that field until it lands on a surface. Normals, soft shadows, fresnel rim light, and a cheap volumetric glow are all computed in the same shader.

Play: https://shimrana00-ux.github.io/volumetric-raymarching/

![Volumetric Raymarching Studio demo](demo.svg)

## Playing with it

- **Drag** to orbit around the blobs (it keeps spinning with inertia when you let go, and slowly auto-rotates until you first grab it)
- **Scroll** to zoom in and out

## Controls

- **Blobs** — 3 to 12 orbiting metaballs, plus the breathing hero blob in the middle
- **Melt** — the smooth-min blend radius; low values keep spheres separate, high values melt everything into one lava-like mass that also fuses with the floor
- **Motion** — animation speed, all the way down to a frozen sculpture
- **Glow** — strength of the volumetric halo accumulated along each ray
- **Finish** — four color treatments, from sunset amber to liquid chrome

Rendering is capped below full device resolution on purpose — raymarching every retina pixel is wasteful, and the soft look suits the scene.

## Running it locally

Open `index.html` in any browser with WebGL. Single file, no dependencies.

Built by Shimran Alam.
