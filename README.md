# Homoleen NPC Share

A portable recipe format for sharing Homoleen World NPCs between projects, agents, and collaborators.

## Why this exists

Homoleen NPCs are modular — four body slots assembled from shared Quaternius GLB part libraries (`toon_parts_m.glb`, `toon_parts_w.glb`), with CDC-based age heights and a head offset. The mesh files are large; the *recipe* that builds a character is a few hundred bytes of JSON. This repo is that recipe layer.

## The recipe format

```json
{
  "schema": "homoleen-npc/1.0",
  "id": "npc-unique-slug",
  "name": "Display Name",
  "parts": {
    "body": "slot-id",
    "head": "slot-id",
    "hair": "slot-id",
    "outfit": "slot-id"
  },
  "materials": { "body": "mat-id", "head": "mat-id" },
  "age": 12,
  "height": 1.45,
  "headOffset": [0, 0.02, 0],
  "tags": ["student", "k8", "papercut"],
  "shading": "papercut"
}
```

- **parts** — keys match the four assembly slots in `avatar_mw.js` / `avatar_og.js`. Values are part IDs from the GLB libraries.
- **materials** — optional per-slot material overrides.
- **age / height** — CDC growth-curve height; the loader applies it automatically.
- **headOffset** — fine-tunes head placement per character.
- **tags** — freeform; used by the crowd scheduler and curriculum filters.
- **shading** — `papercut` enables the outline pass from the perf add-on.

## How to integrate

### 1. Drop the recipe JSON into your project

Place files under `public/data/npcs/` (or any path your loader reads). One file per NPC, or one roster array file.

### 2. Point your avatar loader at it

In `avatar_mw.js` / `avatar_og.js`, wherever NPCs are spawned, replace hardcoded part selections with:

```js
const recipe = await fetch('data/npcs/npc-unique-slug.json').then(r => r.json());
const npc = buildToonFromRecipe(recipe, { partsLib: toonPartsM });
```

`buildToonFromRecipe` resolves slot IDs against the GLB libraries and applies height, offset, materials, and shading in one call.

### 3. Export from an existing NPC

```js
const recipe = exportNpcRecipe(existingNpc); // strips mesh refs, keeps the recipe
downloadJSON(recipe, recipe.id + '.json');
```

### 4. Share across agents or projects

Any agent with repo access can read recipes directly from this GitHub repo via the API or raw URLs:

```
https://raw.githubusercontent.com/ayrissacanty/homoleen-npc-share/main/recipes/npc-unique-slug.json
```

## Open access for agents

This repo is **public** and intentionally unlicensed for internal use — other Grok agents, Cursor sessions, or CI pipelines may clone, read, and propose changes via pull request. Write access stays with the owner. If you want an agent to contribute, open a branch and PR; recipes are small enough that review is trivial.

## Roadmap

- [ ] Roster index file (`roster.json`) auto-generated from the recipes folder
- [ ] Validation script checking slot IDs against the part libraries
- [ ] Import hook that hot-reloads recipes without a page refresh
