# Crewlo asset origins

Crewlo's studio artwork was authored procedurally for this redesign. No image-generation output, stock images, franchise likenesses, or externally downloaded art is used in the active studio. The separate support buttons use the Buy Me a Coffee brand kit supplied by the maintainer; those third-party brand assets are not Crewlo artwork or relicensed under the source's MIT license.

The earlier clay refinement added twelve original sculpt recipes to the three initial designs. All fifteen preserve the same lighting and proportions, with distinct hair, facial details, clothing shapes, and accessories. Portraits and scene characters use exactly the same recipe source. Existing saved character IDs are unchanged. These additions use the same MIT license as `clayArt.ts`.

| Asset | Source | License |
| --- | --- | --- |
| Original voxel characters, shared portraits, block furniture, architecture and decoration | `scene/studio/voxelArt.ts`, `voxelWorld.ts`, `VoxelStage.ts` | MIT, original procedural artwork; no Minecraft assets or affiliation |
| Legacy Crewlo clay figurines and portrait variations | `src/renderer/src/scene/studio/clayArt.ts` | MIT, same as project source |
| Studio architecture, furniture, plants, sketch artwork | `src/renderer/src/scene/studio/studioArt.ts` | MIT, same as project source |
| Crewlo C mark | `src/renderer/src/assets/crewlo-mark.svg` | MIT, original vector artwork |
| Buy Me a Coffee button and cup | `docs/crewlo/brand/buy-me-a-coffee/`; supplied `bmcbrand` kit | Third-party brand assets; unchanged originals, separate from the MIT source artwork. See the adjacent README. |
| Desktop packaging icons | `build/crewlo.png`, `.ico`, `.icns`; generated from the C mark by `tools/generate-crewlo-icons.cjs` | MIT, same original artwork |
| Inter, JetBrains Mono, legacy Press Start 2P | Existing bundled fonts | SIL OFL 1.1; original notices retained in `assets/fonts/LICENSE.txt` |
| Legacy office maps and tilesets | Existing upstream assets, retained for compatibility/reference | Separate LimeZu Complete Version license; see `LICENSE-ASSETS` and `assets/ATTRIBUTION.md` |

The new active studio does not import the legacy office map or character rendering system. Compatibility character IDs still address persisted rosters. The original MIT copyright notice in LICENSE has not been changed. Credits for LimeZu and upstream contributors remain in Crewlo’s Settings and README.

Screenshots in this directory were captured from local Electron windows. Populated scenes use explicitly labeled test fixtures, with no provider execution or fabricated live work.

The [promotional demo kit](demo/README.md) contains real Electron UI captures with a persistent scripted-demo label: two GIFs, an 18-second MP4, static posters, and captions. Agent events and Telegram pairing are simulated, the QR points to example.com, and no live provider or real message delivery is claimed. Recordings use the original MIT Crewlo artwork and no external music or stock footage. `tools/crewlo-promo-capture.cjs` reproduces them in an isolated profile.

The public landing page uses original CSS block-world scenery, voxel-style borders and simple inline channel symbols. It contains no Minecraft/Mojang textures, logos or game assets and claims no affiliation. Press Start 2P and Inter are copied unchanged from the existing bundled fonts into `docs/crewlo/fonts/`; their complete SIL OFL notices travel with them in [fonts/LICENSE.txt](fonts/LICENSE.txt). Telegram and WhatsApp setup images are labeled scripted or local-test captures, not evidence of live provider delivery.

## Regenerating the packaging icons

`src/renderer/src/assets/crewlo-mark.svg` is the source of truth for the Crewlo
C mark. Do not hand-edit `docs/crewlo/favicon.svg` or the icon files under
`build/`: they are generated from that SVG by
[`tools/generate-crewlo-icons.cjs`](../../tools/generate-crewlo-icons.cjs). The
mark has a square 64×64 `viewBox`; keep it square because the generator
rasterizes it into a 1024×1024 canvas.

### Prerequisites and command

- Node.js 22.22+ and npm, as described in [CONTRIBUTING.md](../../CONTRIBUTING.md).
- Dependencies installed with `npm ci`. This provides the local Electron used by
  the script; it does not need a globally installed Electron.
- A desktop session or virtual display. The script opens a hidden
  `BrowserWindow` to rasterize the SVG through a canvas.

Run from the repository root:

```sh
npx electron tools/generate-crewlo-icons.cjs
```

On headless Linux, run the same command under Xvfb:

```sh
xvfb-run -a npx electron tools/generate-crewlo-icons.cjs
```

The script needs no network access, provider account, signing certificate or
notarization credential. It uses paths relative to its own location, writes the
files below and exits.

| Generated path | What it is | Used by |
| --- | --- | --- |
| `docs/crewlo/favicon.svg` | Byte-for-byte copy of the source SVG | README logo and website favicon |
| `build/crewlo.png` | 1024×1024 RGBA PNG | Linux packaging icon and input to `tools/generate-installer-art.py` for the NSIS header/sidebar |
| `build/crewlo.ico` | Six independent 32-bpp PNG frames: 16, 32, 48, 64, 128 and 256 px (256 px is stored as dimension `0` in the ICO directory) | Windows app, shortcuts, taskbar and NSIS installer/uninstaller icons |
| `build/crewlo.icns` | One `ic10` representation containing a 1024×1024 PNG | macOS app icon |

[`electron-builder.yml`](../../electron-builder.yml) reads these paths
(`mac.icon`, `win.icon`, `nsis.installerIcon`, `nsis.uninstallerIcon` and
`linux.icon`). The ICO deliberately ships native small sizes instead of asking
Windows to shrink a single 256 px frame.

### Inspecting the generated diff before committing

Start from a clean tree, run the generator, then confirm that the SVG copy is
identical and that only the expected files changed:

```sh
git status --short
git diff --no-index -- src/renderer/src/assets/crewlo-mark.svg docs/crewlo/favicon.svg
git diff --stat -- build/crewlo.png build/crewlo.ico build/crewlo.icns
```

No output from `git diff --no-index` means the favicon copy matches the source.
Git reports the PNG/ICO/ICNS files as binary, so open `build/crewlo.png` to
review the rendered mark and extract the ICO frames for inspection:

```sh
node - <<'NODE'
const fs = require('node:fs');
const ico = fs.readFileSync('build/crewlo.ico');
const count = ico.readUInt16LE(4);
for (let i = 0; i < count; i += 1) {
  const entry = 6 + i * 16;
  const size = ico[entry] || 256;
  const length = ico.readUInt32LE(entry + 8);
  const start = ico.readUInt32LE(entry + 12);
  fs.writeFileSync(`/tmp/crewlo-${size}.png`, ico.subarray(start, start + length));
  console.log(`${size}x${size}: ${length} bytes`);
}
NODE
```

Open the extracted `/tmp/crewlo-*.png` files at their actual size or with a
nearest-neighbour zoom. The expected diff is your source SVG edit plus the four
generated files above; stop and restore anything else before committing.

### Visual checks

For Windows, the ICO contains separate frames, so check each size rather than
scaling one image:

- At 16 and 32 px, the C and the rounded dark square should stay legible, with
  no clipped corners, stray transparent fringe or halo.
- Check 48, 64 and 128 px in Explorer's larger views and in the taskbar or
  Alt-Tab switcher.
- Check the 256 px frame in Explorer's extra-large view and on the NSIS
  installer/uninstaller icons.

Explorer, Finder, taskbar and installer rendering are manual checks. The script
does not launch those tools, so a Linux-only validation cannot claim them.

For macOS and the PNG output:

- `build/crewlo.png` stays 1024×1024 RGBA.
- `build/crewlo.icns` contains only one `ic10` frame, a 1024×1024 PNG. It does
  not emit the usual 16–512 px representations; macOS derives smaller sizes
  from this image. Inspect it in Finder at small icon sizes and in Get Info, and
  check the 1024 px PNG at 100%. Do not describe the result as a full
  multi-resolution iconset.
- On macOS, these optional checks show the emitted dimensions:

```sh
sips -g pixelWidth -g pixelHeight build/crewlo.png
iconutil -c iconset build/crewlo.icns -o /tmp/crewlo.iconset
ls -l /tmp/crewlo.iconset
```

### Licensing, attribution and signing

The SVG and all four generated icons are original Crewlo artwork under the
project's MIT license. Keep [LICENSE](../../LICENSE),
[LICENSE-ASSETS](../../LICENSE-ASSETS) and the attribution above intact, and do
not replace the mark with third-party or brand-kit art. The Buy Me a Coffee
assets listed above are separate third-party material and are not produced by
this script.

Icon generation only writes media files. It does not sign or notarize an
installer: Windows preview builds remain unsigned, and macOS signing or
notarization is a separate release step handled by `build/notarize.cjs` when
`APPLE_*` credentials are present. See [build/SIGNING.md](../../build/SIGNING.md).
