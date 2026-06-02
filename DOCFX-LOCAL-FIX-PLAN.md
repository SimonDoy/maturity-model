# DocFX Local Build and Navigation Fix Plan

## Goal
Restore a reliable local DocFX experience and reduce build warnings by fixing navigation, content links, and configuration drift.

## Current Baseline
- Local `docfx` build succeeds from repo root but reports warnings.
- Local `docfx --serve` can fail due to port 8080 already in use.
- Root TOC links are invalid.
- Home page link points to a non-existent path.
- Articles TOC contains duplicated sections.
- Includes are being discovered in overlapping ways, producing duplicate warnings.

## Phase 1: Stabilize Local Dev Loop
### Changes
1. Standardize local commands and working directory expectations.
2. Use a non-default port for local serve when needed.

### Verification
- Build command:
  - `docfx docs/docfx.json`
- Serve command:
  - `docfx docs/docfx.json --serve --port 8081`
- Expected outcome:
  - Build completes.
  - Site serves without port conflicts.

## Phase 2: Fix Root Navigation and Home Link
### Changes
1. Update `docs/toc.yml` so entries point to valid files.
2. Update `docs/index.md` link to point to the intro page under `articles`.

### Verification
- Run build and confirm TOC invalid-link warnings for root nav are removed.

## Phase 3: Clean Articles TOC Structure
### Changes
1. Remove duplicated TOC block in `docs/articles/toc.yml`.
2. Ensure TOC hierarchy is valid and non-redundant.

### Verification
- Run build and confirm no TOC structure-related warnings.

## Phase 4: Resolve Duplicate Content Discovery
### Changes
1. Adjust `docs/docfx.json` content/resource patterns to avoid duplicate include discovery.
2. Keep only intentional include and media inputs.

### Verification
- Run build and confirm duplicate file warnings are eliminated.

## Phase 5: Fix Broken Content Links
### Changes
1. Address broken links reported by DocFX warnings (starting with high-visibility pages).
2. Fix stale media and article references or remove obsolete links.

### Verification
- Run build and compare warning count before/after.
- Target outcome: meaningful reduction in warnings, ideally zero for active content.

## Phase 6: Document and Guardrail
### Changes
1. Update README with canonical local build/serve commands.
2. Add a short troubleshooting note for port conflicts and working directory issues.

### Verification
- A new contributor can run local build and serve by following README only.

## Implementation Order
1. Phase 2 (root nav + home link)
2. Phase 3 (articles TOC duplication)
3. Phase 4 (config overlap)
4. Phase 5 (broken links)
5. Phase 6 (README guidance)

## Definition of Done
- Local build command succeeds consistently from repo root.
- Local serve works on an available port.
- Root navigation and home links are valid.
- Duplicated TOC/config issues are removed.
- Warning count is significantly reduced and documented.
