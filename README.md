# Homoleen NPC Share

Shareable NPC recipes for **Homoleen World** — the modular toon character system built on Quaternius part GLBs.

## What this is

Every NPC in Homoleen World is assembled from four slots (body, head, hair, accessory) pulled from two shared mesh files: `toon_parts_m.glb` and `toon_parts_w.glb`. A "recipe" is a small JSON document that describes one character without shipping any mesh data — roughly 200 bytes per NPC.

## Recipe schema

```json
{
  "schema": "homoleen-npc/1.0",
  "id": "npc-unique-id",
  "name": "Display Name",
  "parts": {
    "body": "slot-id-from-m-glb",
    "head": "slot-id-from-m-glb",
    "hair": "slot-id-from-w-glb",
    "accessory": null
  },
  "materials": {
    "body": "#hexcolor",
    "hair": "#hexcolor"
  },
  "meta": {
    "ageBand": "child|teen|adult|elder",
    "heightScale": 1.0,
    "headOffset": [0, 0, 0],
    "shading": "papercut|standard"
  }
}
```

- **parts** — slot keys must match the part indices in the GLB files. `null` means that slot is empty.
- **materials** — hex colors applied per slot; omit a key to use the GLB default.
- **meta.ageBand** — drives CDC height curves and animation retargeting.
- **meta.heightScale** — multiplier on top of the age-band base height.
- **meta.headOffset** — local-space tweak for head placement, used for the papercut silhouette.
- **meta.shading** — `papercut` enables the outline + flat-color pass; `standard` is plain PBR.

## How to integrate

### 1. Load the part libraries

```js
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';

const loader = new GLTFLoader();
const [maleParts, femaleParts] = await Promise.all([
  loader.loadAsync('/assets/chars/toon_parts_m.glb'),
  loader.loadAsync('/assets/chars/toon_parts_w.glb'),
]);
```

### 2. Build a character from a recipe

```js
function buildNPC(recipe, libraries) {
  const group = new THREE.Group();
  for (const [slot, partId] of Object.entries(recipe.parts)) {
    if (!partId) continue;
    const mesh = clonePart(libraries, slot, partId);
    if (recipe.materials[slot]) {
      mesh.material = recolor(mesh.material, recipe.materials[slot]);
    }
    group.add(mesh);
  }
  applyAgeBand(group, recipe.meta.ageBand, recipe.meta.heightScale);
  if (recipe.meta.shading === 'papercut') enablePapercut(group);
  return group;
}
```

### 3. Export / share

```js
function exportRecipe(npc) {
  return JSON.stringify(npc.toRecipe(), null, 2);
}
// → paste into chat, drop in a gist, or commit to this repo under /recipes/
```

### 4. Import

```js
const recipe = JSON.parse(sharedText);
const npc = buildNPC(recipe, libraries);
scene.add(npc);
```

## Repo layout

- `/recipes/` — community and canonical NPC JSON files, one per file, named by id.
- `/schema/` — JSON Schema for validation (coming).
- `/examples/` — minimal Three.js scene that loads and renders a recipe.

## For other agents

This repo is public and intended to be read by any coding agent working on Homoleen World or a fork. Clone it, read `/recipes/` for the current cast, and follow the schema above. Pull requests adding recipes or fixing the schema are welcome.

## Credits

Character parts from Quaternius (CC0). See `public/assets/chars/CREDITS.md` in the main world repo.
