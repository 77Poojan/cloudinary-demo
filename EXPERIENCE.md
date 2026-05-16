# Experience with the Cloudinary React AI Starter Kit

Notes from scaffolding and running this demo with `create-cloudinary-react` (v1.0.0-beta.23) and Cursor.

## Setup

**What worked well**

- Headless mode (`--headless --projectName . --cloudName demo --aiTools cursor`) completed in about one minute, including `npm install`.
- Pre-filled `.env` with `VITE_CLOUDINARY_CLOUD_NAME=demo` meant transforms worked immediately without creating a Cloudinary account first.
- The CLI printed clear next steps and listed which AI files were generated (`.cursorrules`, `.cursor/mcp.json`).

**Friction**

- `--help` still launched the interactive wizard; only the full `--headless` flag set skipped prompts.
- Using `--projectName .` produced a package name of `"."` and an HTML title of `"."` — minor polish needed after scaffold.
- Uploads are intentionally disabled until you add your own cloud name and an **unsigned** upload preset; the app handles this gracefully by hiding the upload section and surfacing a setup prompt in the AI prompts list.

**Time to first `npm run dev`:** Under 2 minutes from an empty folder (network permitting).

## AI tooling

**`.cursorrules`**

- The generated rules are extensive (~60KB) and cover the sharp edges that usually break Cloudinary + React projects: correct `@cloudinary/url-gen` import paths, Upload Widget polling (not a single `onload` check), `VITE_` env prefix, and sample `public_id` fallbacks.
- Having canonical overlay/import tables in-repo reduces guesswork when asking Cursor to add transformations or galleries.

**MCP (`.cursor/mcp.json`)**

- Included by default when selecting Cursor during setup. Useful for teams that already use MCP; optional if you only rely on rules.

**In-app AI prompts**

- The starter UI includes clickable prompts (“image gallery with lazy loading”, “video player”, etc.), which is a nice bridge between the demo and extending the app in the IDE.

## SDK ergonomics

**`@cloudinary/url-gen` + `@cloudinary/react`**

- The shared `cld` instance in `src/cloudinary/config.ts` keeps transforms readable: `cld.image(id).resize(...).delivery(...)`.
- `AdvancedImage` with `placeholder()` and `lazyload()` plugins is a clear pattern for delivery optimization without hand-rolling URLs.

**UploadWidget**

- The typed component encapsulates the recommended pattern: script in `index.html`, poll until `createUploadWidget` exists, store widget in a ref, open on button click.
- More boilerplate than a one-line wrapper, but the rules explain *why* (async script race), which helps when debugging.

**Demo cloud**

- `samples/people/bicycle` on the `demo` cloud verified over HTTP (transformed URL returns 200). Good for workshops; switch to your cloud for uploads and private assets.

## Gaps and ideas

| Gap | Suggestion |
|-----|------------|
| Starter targets Vite, not Next.js | Document a `next-cloudinary` path in the CLI post-install message for Next.js users |
| Upload preset optional at scaffold | Offer `--hasUploadPreset` in the default interactive flow with a link to preset docs |
| `projectName .` edge case | Normalize package/title when output directory is `.` |
| Sample assets may be missing on custom clouds | Default gallery could document `samples/cloudinary-icon` as the most portable sample |

## Summary

The React AI Starter Kit delivers a credible demo quickly: working transforms, a production-minded Upload Widget, and AI context that matches Cloudinary’s actual SDK constraints. The main follow-up for a full demo is swapping `demo` for your cloud name and adding an unsigned upload preset — then upload + transform on your own assets works end-to-end.
