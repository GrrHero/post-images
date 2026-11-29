# Mesh-pinned callouts

A single-file Three.js demo of labels that stay pinned to a mesh and hide when the surface turns away.

Open `index.html` over http (ES modules will not load from `file://`):

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080/index.html` and drag to rotate.

## How the effect works

1. `pinCallout(direction, title, detail)` raycasts the mesh from the outside and stores the hit point and surface normal in the object's local space.
2. Every frame, `updateCallouts()` transforms that pin back to world space, projects it to the screen, and tests `normal · (camera - point)`.
3. If the facing value is above a threshold (0.32), the label fades in and a leader line is drawn. If the face turns away, the label drops out.

To use this in another scene, keep those two functions, point them at your own object instead of `pivot`, and drop the sample-part builder.

## License

MIT. See `LICENSE`.

Three.js is a dependency loaded from jsDelivr (`three@0.187.0`) and is licensed separately (MIT). The sample part is built from primitives. No third-party models or textures are included.

The public X clip of this effect used the CC0 SciFi Helmet by Michael Pavlovic. This file uses a neutral primitive part so it stays one HTML file with no asset downloads.
