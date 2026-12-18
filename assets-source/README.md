# DVV Assets Source — Pipeline Guide

## Quick Start: Adding Content

**Just drag & drop files into the right folder:**

```
assets-source/{building}/{location}/{phase}/
```

Example: Drop exterior photos of the hotel into:
```
hotel-california/location-01_exterior/present/
```

## Folder Structure

| Building | Locations | Total Slots |
|----------|-----------|-------------|
| hotel-california | 4 (exterior, lobby, guest-floor, rooftop) | 12 |
| california-theatre | 4 (exterior, auditorium, stage, balcony) | 12 |
| theatre-annex | 3 (exterior, gallery-space, upper-floor) | 9 |
| castle-rock-inn | 3 (exterior, main-room, kitchen) | 9 |
| energy-station | 1 (exterior) | 3 |
| **Total** | **15** | **45** |

**To rename a location:** Just rename the folder. Update `asset-manifest.json` to match.

**To add a location:** Create a new folder with `past/`, `present/`, `future/` subfolders.

## Phase Guide

| Phase | What Goes Here | Sources |
|-------|---------------|---------|
| `past/` | Historical imagery | Archival photos, newspaper scans, museum images, old postcards |
| `present/` | Current-state imagery | Your camera JPEGs, Matterport screenshots, phone photos |
| `future/` | Vision/concept imagery | Concept art, mood boards, reference images for Marble |

## Three Conversion Pipelines

### Path A: Photos → Marble → Splat (Primary)
1. Drop curated photos into the right phase folder
2. Import into WorldLabs Marble (multi-image input)
3. Edit/expand the world in Marble (chisel mode, click-and-expand)
4. Export as gaussian splat (`.ply` or `.splat`)
5. Place export in same location folder under `marble-output/`

### Path B: Matterport → Matterpak → GLB → Splat
1. Download Matterpak bundle from Matterport cloud
2. Convert to GLB format
3. Run through GLB→splat converter app
4. Place output in location folder under `splat/`

### Path C: Matterport Screenshots → Marble → Splat
1. Take thorough screenshots from Matterport walkthrough
   - Multiple angles per room
   - Capture overlapping views for better Marble reconstruction
   - Include wide shots and detail shots
2. Drop screenshots into `present/` folder
3. Follow Path A from step 2

## Naming Conventions

**Source files:** `{type}_{sequence}.{ext}`
- `exterior_001.jpg`, `exterior_002.jpg`
- `interior_wide_001.jpg`
- `archival_newspaper_001.png`
- `concept_lobby_001.jpg`

**Marble outputs:** `marble_{location}_{phase}.{ext}`

**Splat exports:** `splat_{location}_{phase}.ply`

## Matterport Screenshot Tips

- Use the **dollhouse view** for overall exterior captures
- Use **inside view** and rotate slowly for interior coverage
- Take **8-12 screenshots per room** from different angles
- Capture **doorways and transitions** between spaces
- Include **ceiling and floor** details
- Screenshot at the **highest resolution** your screen allows

## Status Tracking

Update `asset-manifest.json` as you progress:
- `not-started` → `gathering` → `in-marble` → `exported` → `integrated`
