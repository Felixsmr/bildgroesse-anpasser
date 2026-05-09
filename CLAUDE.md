# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## User

The user's name is Felix.

## Project

Single-file browser app (`index.html`) — no build step, no dependencies, no package manager. Open directly in Chrome or Edge (Firefox/Safari lack the File System Access API).

## Architecture

Everything lives in `index.html`: HTML markup, CSS (dark theme, `#0f1117` background), and vanilla JS in one `<script>` block.

**Data model:** `selectedFiles` is an array of `{ file: File, keyword: string, thumbnailUrl: string }` objects. It is rebuilt on every drop/select; old thumbnail object URLs are revoked before replacement.

**Processing pipeline per image:**
1. `processImage(file)` — loads File into an `Image` element via object URL
2. `compressTo50kb(img)` — center-crops to 3:2 via `calcCrop()`, then iterates dimension + quality rounds
3. `stepDownCanvas(img, sx, sy, sw, sh, targetW, targetH)` — multi-step downscale (max 50 % per step, `imageSmoothingQuality = 'high'`) to avoid single-step pixelation
4. `canvasToBlob(canvas, type, quality)` — promise wrapper around `canvas.toBlob()`

**Compression logic (`compressTo50kb`):**
- Target range: `MIN_BYTES` (50 000) – `MAX_BYTES` (100 000)
- `QUALITIES = [0.92, 0.85, 0.75, 0.60, 0.45]` tried in order; stops at the first result in range
- If a quality step would drop below `MIN_BYTES`, returns the previous (higher-quality) blob instead
- Minimum canvas dimensions: `900×600 px` (3:2) — never scales below this to preserve quality
- Dimension reduction between rounds: ×0.8, clamped to minimum

**Output filename:** `slugify(keyword) + '-produkte-und-leistungen.jpg'`
- `slugify()` lowercases, converts German umlauts (ä→ae, ö→oe, ü→ue, ß→ss), strips non-alphanumeric, collapses spaces/hyphens to `-`

**File saving:** File System Access API (`showDirectoryPicker` → `getFileHandle` → `createWritable`). Chrome/Edge only.

## Key constraints

- **Convert button** stays disabled until every image has a non-empty keyword that produces a non-empty slug, AND a destination folder is selected.
- `updateConvertBtn()` calls `slugify()` directly for validation — keep these in sync if either changes.
- Thumbnail object URLs created in `handleFiles()` must be revoked before `selectedFiles` is replaced (memory leak prevention).
- The staircase downscaling in `stepDownCanvas` is the main quality guard — do not replace with a single `drawImage` call.

## Git / GitHub

Remote: `https://github.com/Felixsmr/bildgroesse-anpasser` (branch `master`)

A PostToolUse hook in `.claude/settings.local.json` auto-commits and pushes `index.html` to `origin/master` after every Edit or Write. Commit messages are timestamped (`auto: yyyy-MM-dd HH:mm`).

**Rule:** After every change to any file in this repository, stage and push it to `origin/master` immediately. Do not batch changes — push after each file edit.

## Image Processing if working on the image-resizer app again\n\n## Image Processing
- For image resize/quality work: use multi-step downscaling (not single-step) and enforce reasonable minimum dimensions to prevent pixelation