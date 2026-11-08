# Drop-in 3D assets

The site works without any files here: it generates a procedural head and brain
in a Web Worker. Add real models to upgrade realism. **No code changes needed.**

| File | What it should be |
|---|---|
| `head.glb` | Bald human head + neck. Facing **+Z**, Y up. ≤150k triangles. No hair cards / eyelashes (they break the dissolve). Shoulders are fine, but they'll be faded out. |
| `brain.glb` | Anatomical brain: cerebrum, cerebellum, brainstem. Facing **+Z** (frontal lobe forward), Y up. ≤200k triangles. |

What happens on load (`src/lib/anatomy/loadAnatomy.ts`):
1. `HEAD /models/<part>.glb`. If it exists, it's loaded with GLTFLoader (Draco supported).
2. All meshes are merged and re-scaled uniformly to the canonical width, centred
   on X/Z, with the top aligned to the procedural model's top.
3. The site's own shaders are applied (dissolve, hologram, cortex). Textures in the GLB are ignored.

Recommended optimisation:

```bash
npx @gltf-transform/cli optimize head.glb head.glb --compress draco --texture-compress webp
```

Licensing: check every model's licence. CC-BY needs attribution in the site footer.
BodyParts3D is CC BY-SA.
