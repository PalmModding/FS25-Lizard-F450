# Lizard F450 — FS25 ModHub submission steps (PC + console)

## Honest status of this package
This is a **starter structure**, not a finished drivable mod yet:
- Included: `modDesc.xml`, vehicle XML config, store/mod/brand icons, l10n, folders.
- Missing: the 3D model `i3d/lizardF450.i3d` (+ `.i3d.shapes`) and its textures.
  That model has to be built/imported in **GIANTS Editor** and every
  `node="..."` index in `xml/lizardF450.xml` matched to the model.
- Icons here are drawn placeholders. Before submitting, replace them with
  renders/screenshots of the actual finished truck in game (ModHub rejects
  AI-generated icons/screenshots and placeholder art).

## Console rules that decide PC-only vs console
1. **No custom scripts** — this package has none. Keep it that way.
2. **Licensed brands only on console.** This mod uses **Lizard**, the
   base-game fantasy brand, with no real-world truck branding, logos or
   decals - that is the console-safe route. Keep every texture/decal free
   of real brand names. Console release still needs GIANTS ModHub testing
   and approval - nobody can promise it before their test.
3. No custom shaders; use base-game shaders via `$data/...` paths.
4. Console players can only install mods from the in-game ModHub after
   GIANTS testing. There is no way to copy a zip onto a console.

## Build steps
1. Install **GIANTS Editor** (free, from GIANTS Developer Network) and the
   FS25 **TestRunner** tool.
2. Model/import the F450 (your own model or one you have rights to),
   set up collisions, wheels, lights, cameras, attacher joints per
   `i3d/README_i3d.txt`.
3. Export textures as DDS into `textures/`; save the model as
   `i3d/lizardF450.i3d`.
4. Match all `node="..."` indices in `xml/lizardF450.xml` to the i3d.
5. Test on PC: copy `FS25_LizardF450.zip` to
   `Documents/My Games/FarmingSimulator2025/mods/`, enable it in game,
   buy the truck, drive/tow/check lights/cameras. Check `log.txt` for errors.
6. Run **TestRunner** on the exact zip you will submit; fix every error.
7. Replace placeholder icons:
   - `icon_lizardF450.dds` — 256x256, BC1, no mipmaps, template background.
   - `textures/store_lizardF450.dds` — 512x512, BC3/BC7, no mipmaps, transparent.
   - `textures/brand_lizard.dds` — 512x256, BC3/BC7, no mipmaps, transparent
     (Lizard text only; no real-world logos).
8. Take at least 3 in-game screenshots (one working/towing), English text only,
   no watermarks/logos/version numbers.
9. Delete the README placeholder files in `i3d/` and `sounds/` and this
   `docs/` folder from the submission zip (unused files fail testing).
10. Zip contents at the root of the zip (modDesc.xml at top level, not inside
    an extra folder). Zip name must start with `FS25_`.
11. Submit at the ModHub upload page on farming-simulator.com with title,
    description, screenshots and category. GIANTS tests PC first, then
    console if compliant. Fix feedback and resubmit as a new version.

## Versioning
Bump `<version>` in `modDesc.xml` (e.g. 0.1.0.0 -> 1.0.0.0 for release)
and add a changelog entry in the description for every update.
