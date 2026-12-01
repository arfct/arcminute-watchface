# Arcminute

A watchface with an analog dial whose rim sweeps through the screen at the
current hour, configurable colors, and two dial styles (classic and large
numerals). Two implementations share this repo:

- `pebble/` — original Pebble version (C + Clay JS config)
- `wear/` — Wear OS version (Watch Face Format, code-free)

## Pebble (`pebble/`)

Run all Pebble commands from the `pebble/` directory.

| Task | Command |
|------|---------|
| Build | `pebble build` |
| Run on gabbro emulator | `pebble build && pebble install --emulator gabbro && pebble logs` |
| Screenshot all emulators | `npm run screenshots` |
| Install on phone | `npm run install-phone` |

### Emulators

Target platforms: `aplite`, `basalt`, `chalk`, `diorite`, `emery`, `gabbro`

To run a specific emulator:
```
pebble install --emulator <platform>
pebble logs --emulator <platform>
pebble screenshot <output.png> --emulator <platform>
```

The SDK is installed per-user, not vendored. To set it up from scratch:
```
brew install uv && uv tool install --python 3.13 pebble-tool && pebble sdk install 4.33.1
```
`gabbro` needs 4.17 or newer; 4.9.169 predates it. The tool lands in
`~/.local/bin`, the SDK in `~/Library/Application Support/Pebble SDK/SDKs/`.

If an emulator gets stuck at boot, wipe its flash:
```
pebble kill
rm ~/Library/Application\ Support/Pebble\ SDK/SDKs/4.33.1/<platform>/qemu_spi_flash.bin
```

### Configuration

Settings are sent from the phone JS layer to the watch via `Pebble.sendAppMessage`. Persisted on the watch at these keys:

| Key | Message key | Persist key | Description |
|-----|-------------|-------------|-------------|
| `BG_HEX` | 10000 | 5 | Background color |
| `FACE_HEX` | 10001 | 6 | Face color |
| `HAND_HEX` | 10002 | 7 | Hand color |
| `FACE_CLEAR` | 10003 | 8 | Transparent face toggle |
| `DIAL_STYLE` | 10004 | 9 | 0 = classic, 1 = large numerals |
| `THICK_HAND` | 10005 | 10 | Draws the hand one pixel wider |
| `SHOW_MINUTE` | 10006 | 11 | Shows the minute past the hand tip, in the classic numeral font |

To send a setting to a running emulator:
```
pebble send-app-message --emulator <platform> --int <message_key>=<value>
```

Send each key as its own message. Passing multiple `--int` flags in a single
`send-app-message` call only delivers one of them (the others are silently
dropped). To change several settings, issue one command per key.

Example — enable large numerals on all emulators:
```
for platform in aplite basalt chalk diorite emery gabbro; do
  pebble send-app-message --emulator $platform --int 10004=1
done
```

To force a default setting for a build (e.g. screenshots), temporarily change the fallback value in `pebble/src/c/arcminute.c` where persist keys are read on init, then revert after.

### Publishing

**There are two separate Pebble app stores, and this app is listed on both
with different state.** They share the UUID but have different app ids,
different titles and different live versions. Do not assume one reflects the
other — an earlier version of this file conflated them.

| | RePebble (Core Devices) | Rebble (community) |
|---|---|---|
| Dashboard | https://developer.repebble.com/dashboard | `dev-portal.rebble.io` |
| API host | `appstore-api.repebble.com` | `appstore-api.rebble.io` |
| App id | `72fb25c0fe5544428d71d221` | `68937d18f7ca35000951da1b` |
| Title | "Arcminute" (was "Chronology") | "Arcminute" (was "Chronology 2") |
| Live version (2026-11-30) | **2.6.0** | **2.6.0** |

RePebble carries the full release history (2.0 → 2.6.0). Rebble was stranded
at 2.0 — four platforms, `INVERT_COLORS` as its only setting — until 2.5.0
brought it level on 2026-09-07. Store *metadata* on both sites claims platform
support independently of what the binary targets, so never trust it.

#### Publishing from CI (RePebble only)

`.github/workflows/pebble-publish.yml`, adapted from
[coredevices/pebble-apps](https://github.com/coredevices/pebble-apps), publishes
to RePebble on every push to `main` that touches `pebble/`, whenever
`pebble/package.json`'s `version` is not in the store yet. RePebble refuses this
repo's GitHub OIDC token (401), so the workflow signs in with two repo secrets
taken from `pebble login` on the account that owns the listing:
`REPEBBLE_REFRESH_TOKEN` and `REPEBBLE_FIREBASE_API_KEY`, the `refresh_token`
and `firebase_api_key` fields of `~/Library/Application Support/Pebble
SDK/oauth_firebase/firebase_oauth_storage.json`. Each run trades them at
`securetoken.googleapis.com` for a one-hour ID token. The refresh token acts for
that whole developer account; if publishing starts failing at sign-in, log in
again and reset the secret with
`plutil -extract refresh_token raw -o - <file> | tr -d '\n' | gh secret set REPEBBLE_REFRESH_TOKEN`.
A change to `pebble/` that leaves the version unchanged
fails the run instead of publishing. Release notes are the `## <version>`
section of `pebble/CHANGELOG.md` when that file exists, else the subject of the
last commit that touched `pebble/package.json`. `pebble-check.yml` builds every
pull request that touches `pebble/` and warns about a missing bump. Rebble is
still published by hand from its dev portal.

Shared facts: App UUID `6ed35b3b-813b-402c-b3ed-c7d0146f70ec`, author Artifact.
The UUID must match for a release to update the existing listing instead of
creating a duplicate, and a release is only accepted if its version is greater
than every already-published release **on that store**.

Inspect what is actually live on either store — the id lookup only works on
Rebble, so use the UUID lookup for RePebble:
```
curl -s https://appstore-api.repebble.com/api/v1/apps/uuid/6ed35b3b-813b-402c-b3ed-c7d0146f70ec
curl -s https://appstore-api.rebble.io/api/v1/apps/id/68937d18f7ca35000951da1b
```
then download the `pbw_file` URL from `latest_release` and read its
`appinfo.json` — store metadata is not a reliable guide to what the binary
actually targets.

#### Store screenshots

Store device names map to SDK codenames like this (RePebble shows device names,
Rebble shows codenames):

| Codename | Store name | Screenshot size |
|---|---|---|
| aplite | Pebble Classic | 144×168 |
| basalt | Pebble Time | 144×168 |
| chalk | Pebble Time Round | 180×180 |
| diorite | Pebble 2 | 144×168 |
| emery | Pebble Time 2 | 200×228 |
| flint | **Pebble 2 Duo** | 144×168 |
| gabbro | **Pebble Round 2** | 260×260 |

Banners are 720×320 on both. The default dial style is large numerals, so the
first screenshot on every platform should be the large-numeral capture in
`store/screenshots/` — those files are already large-numeral; the stores had
older small-numeral shots uploaded ahead of them.

- **RePebble** is add-and-delete only with no reordering; the share card is
  regenerated from whichever screenshot is first.
- **Rebble** has five fixed slots per platform and refuses to delete the last
  one, so upload the replacement *before* deleting the old shot. Deletes are
  immediate and bypass "Update & Publish". The icon buttons (‹ trash ›) are
  unlabeled — the delete dialog previews the image, so check it before
  confirming.
- `npm run screenshots` does not cover flint. Capture it separately:
  `pebble install --emulator flint && pebble screenshot store/screenshots/screenshot_flint.png --emulator flint --no-open`.

### Code structure

- `pebble/src/c/arcminute.c` — main watchface logic (drawing, config handling)
- `pebble/src/pkjs/index.js` — phone-side JS, sends config messages to watch
- `pebble/src/pkjs/config.js` — Clay config schema for the settings UI
- `pebble/resources/fonts/` — custom digit fonts

## Wear OS (`wear/wff/`)

The Wear OS version is Watch Face Format (WFF) only. An earlier Kotlin
androidx.wear.watchface flavor lived at `wear/app/` and was removed in
2026-08 (see git history) because devices that launch with Wear OS 5+ and
the Play Store only accept WFF for new watch faces.

Run all Gradle commands from the `wear/` directory.

**Match the AVD to the build flavor.** `format4` needs Wear OS 6 (API 36)
or newer; `format3` runs on Wear OS 5.1 (API 35, the
`system-images;android-35-ext15;android-wear;arm64-v8a` image) and later.
An older runtime refuses the package (`INSTALL_FAILED_OLDER_SDK`). The
long-standing `chronology_wear` AVD is API 34 and can render neither; it is
still useful for checking the format-1 history in git. Small screens are
worth a pass: a 384x384, 320 dpi AVD on the 5.1 image stands in for the
original Pixel Watch. Create a current one at 1080x1080 for store-quality
screenshots:
```
sdkmanager "system-images;android-36;android-wear;arm64-v8a"
avdmanager create avd -n arcminute_wear -k "system-images;android-36;android-wear;arm64-v8a" -d wearos_large_round
~/Library/Android/sdk/emulator/emulator -avd arcminute_wear -no-window -no-audio &
```
To open the style editor: long-press the watchface, tap the pencil.

## Watch Face Format details

Two builds of one face, as Gradle flavors in `wear/wff/build.gradle.kts`:

| Flavor | WFF | minSdk | Runs on | Ambient |
|---|---|---|---|---|
| `format3` | 3 | 35 | Wear OS 5.1+ | switches instantly |
| `format4` | 4 | 36 | Wear OS 6+ | animated transitions |

The face's only format-4 feature is the transition timing on `Variant`
(`startOffset`, `duration`, `interpolation`). The generator writes the
format-4 document to `src/main/res/raw/` and a copy with those attributes
stripped to `src/format3/res/raw/`, which the flavor's resources override.
Each flavor sets the manifest's format property through the `wffVersion`
placeholder and its own `minSdk`; the two must move together, because Play
filters by `minSdk` and a mismatch offers the face to watches that cannot
render it. Before using any other format-4 feature, gate it out of the
format-3 copy or raise that flavor. Version 5 needs
Wear OS 7 and adds nothing this face uses — its features are blend modes,
multi-line text metrics, `Stroke` joins and nested `ListOption` settings.
Code-free APK: the whole watchface is
`wear/wff/src/main/res/raw/watchface.xml` (plus its format-3 copy), generated by
`wear/wff/tools/generate_watchface.py`. **Edit the generator and re-run it;
never hand-edit the XML.**

| Task | Command (from `wear/`) |
|------|------------------------|
| Regenerate XML | `python3 wff/tools/generate_watchface.py` |
| Build | `./gradlew :wff:assembleDebug` (both flavors) |
| Install | `adb install -r wff/build/outputs/apk/format4/debug/wff-format4-debug.apk` (or `format3/…/wff-format3-debug.apk`) |

Activate on an emulator/device (WFF faces are addressed by package, not
component):
```
adb shell am broadcast -a com.google.android.wearable.app.DEBUG_SURFACE --es operation set-watchface --es watchFaceId com.artifact.arcminute.wff
```

Validate the XML with Google's official validator (build it once from
https://github.com/google/watchface, `third_party/wff`):
```
java -jar wff-validator.jar 1 wff/src/main/res/raw/watchface.xml
```

Gotchas learned the hard way:

- **Text content inside `<Font>` must be inline with no surrounding
  whitespace.** A newline before the digits renders as an empty first line
  and the actual text is clipped away silently — no log output.
- `<Compare expression="...">` inside `<Condition>` must be exactly the bare
  `name` of an `<Expression>` in the same Condition (no brackets), and those
  names must be unique across the whole document.
- **Color attributes take one configuration reference or one literal — no
  expressions.** `colorAttributeType` is the pattern
  `\[[A-Z0-9]+(\.\w+)*\]|#([A-Fa-f0-9]{6,8})`, so a color cannot be chosen
  with a ternary. Anything genuinely color-conditional has to become two
  branches of a `BooleanConfiguration`, which doubles whatever it wraps —
  prefer a transparent color option, as the background does below.
- `ListConfiguration` and `BooleanConfiguration` each have two forms: a
  declaration in `<UserConfigurations>`, and a container in the scene whose
  `<ListOption>` / `<BooleanOption>` holds **exactly one** child element.
- **Every setting is a `ListConfiguration`; the face has no booleans.** The
  editor puts all booleans on one shared toggles page, and on a Pixel Watch
  5 (Wear OS 7) that page draws every switch cut off at the right edge of
  the round screen, even with two rows (the Wear OS 6 emulator draws them
  whole). Each list gets its own crown-turn page instead, like the colors.
  Lists appear in declaration order after the color pages, with the
  complications page after them.
- Complication slots are outlined in the editor from their bounding shape,
  and content outside that shape is clipped. Arcminute's complication
  orbits the screen center, so it uses a full-circle `BoundingArc` over that
  ring — a screen-sized `BoundingOval` outlines the bezel and marks nothing.
  `ComplicationSlot` must be a direct child of `Scene` and takes no
  `Transform`, so the bound cannot follow the content.
- **`BoundingArc` `width`/`height` are the outer diameter**, with
  `thickness` growing inward, and **`endAngle="360"` collapses the bounds**
  to a wrong rect in the upper left that clips most content; use `359.9`.
  Both were measured on the Wear OS 6 emulator from `adb shell dumpsys
  activity service DeclarativeWatchFaceRuntime` (`complicationSlotBounds`).
- **`supportedTypes` order is a preference.** When a provider is picked, the
  system gives the slot the first listed type that provider offers, and
  keeps it until the provider is picked again. With `SHORT_TEXT` listed
  first, Battery arrived as text; with `RANGED_VALUE` first, as a gauge.
- **The editor hit-tests each slot's bounding rect, and the last-declared
  containing rect wins.** A ring's rect depends only on its outer radius, so
  two orbiting slots at similar radii cannot both be selected for editing.
  That is why the face has one slot.
- 24h labels use `floor()` where C truncates toward zero, differing only at
  the 6-hour tie point.

Configuration model (mirrors pebble's `BG_HEX` / `FACE_HEX` / `FACE_CLEAR` /
`HAND_HEX`, inverted). The **face is the single source of color**: its
`ColorOption` carries `fill text minor`, filling the dial disc and every
mark drawn on it, so marks are always readable on the face whatever the
background does. The **background** is a plain fill painted over a
face-colored scene, and its default option is `#00000000` — fully
transparent, so the face color shows through and the screen reads as one
surface. That reproduces pebble's `FACE_CLEAR` with no toggle and no
conditional colors, which is why the dial is emitted once (~75 KB) rather
than twice. Choosing a real background color paints over the ground and the
disc rim becomes visible.

The face disc is drawn `8 * SCALE` past the marker ring, as in
`my_face_draw` (`bounds.size.w / 2 + 8`), so the rim sits just outside the
ticks; the dial group is widened by that much at each edge to avoid
clipping it.

### Ambient

Ambient is always dark and is **not** a user setting. The `darkAmbient`
toggle was removed in 1.2.0: the face disc covers the screen, so leaving it
lit put every color but black over Play's [15% illuminated-pixel
guidance](https://developer.android.com/docs/quality-guidelines/wear-app-quality#wff).

`Variant` carries only numeric values — it can swap `alpha`, never a color —
so ambient is an alpha crossfade, not a recolor. A second dial in fixed
light colors is unavoidable; marks drawn in a light face's dark text would
vanish against the black.

Two things make it cheap:

- The `Scene` `backgroundColor` is `#000000`, not the face color, because
  it is not transformable. The face color is painted by a full-screen
  `Rectangle` instead, which *can* fade out. Left on the `Scene` it would
  keep lighting the crescent the dial disc does not reach, all night.
- Every interactive layer (the ground and the color dial) carries
  `<Variant mode="AMBIENT" target="alpha" value="0" />` on its group, so the
  runtime drops the whole subtree instead of drawing it under a veil. The
  fade goes on the layer, never on each part inside it; before 1.2.0 there
  were 51 alpha Variants, one per part, and the interactive dial was drawn
  in ambient and then painted over.
- The complication stays up in ambient. Its monochrome icon crossfades from
  the face text color to a white copy, as the dial does, and the base-of-hand
  hub crossfades from the face color to black. A full-color icon is drawn
  unchanged. Everything inside it sits in a canvas-sized group carrying the
  core scale, so it draws back with the dial and stays on the hand line.

### Verifying a WFF change

The Gradle build does **not** check WFF schemas — it will happily package XML
that Play rejects or the watch refuses to load. Use Google's own tools from
[google/watchface](https://github.com/google/watchface/releases):

```bash
java -jar wff-validator.jar 4 wear/wff/src/main/res/raw/watchface.xml
java -jar wff-validator.jar 3 wear/wff/src/format3/res/raw/watchface.xml
java -jar memory-footprint.jar --watch-face wear/wff/build/outputs/bundle/format4Release/wff-format4-release.aab --schema-version 4 --report
```

Limits are 10 MB ambient / 100 MB active. As of 1.3.0 both flavors measure
**4.81 MB ambient, 2.38 MB active**. Ambient rose from 1.63 MB in 1.2.0
because the complication now stays up in ambient (it was 5.62 MB at v1).

To check ambient power, measure the lit-pixel ratio against Play's 15% bar.
Ambient only shows its true cost with a **non-black face color**, so set
`defaultValue="red"` on `faceColor` in the generator temporarily, uninstall
first (a changed `defaultValue` does not apply to an installed face), then let
the screen idle and capture:

```bash
adb shell settings put system screen_off_timeout 5000   # then wait ~12s
adb shell dumpsys display | grep -m1 mScreenState        # want DOZE
adb exec-out screencap -p > ambient.png
```

Count with PIL: `sum(1 for p in pixels if max(p) > 40) / len(pixels)`. Red
face measures 79.8% interactive and 11.4% ambient.

There is no adb broadcast that forces ambient — `DEBUG_SURFACE` and
`DEBUG_SYSUI` reject every ambient operation, and the side button opens the
launcher. Idling into `DOZE` via `screen_off_timeout` is the way.

To see the transition itself, `adb shell screenrecord` then extract frames.
The whole cascade lasts ~230 ms, so sample at 60fps or you get one hard cut.

### Ambient transitions (format4 only)

The `format3` flavor drops every attribute in this table, so on Wear OS 5.1
each layer jumps straight to its ambient value.

`duration` and `startOffset` are fractions of the window the system allows
for a mode change, and **the runtime discards both if they sum past 1.0**.
Each `Variant` has one curve serving both directions, so the cascade plays
forward on wake and in reverse going idle:

| Layer | Target | startOffset | duration | interpolation |
|---|---|---|---|---|
| **Core scale** | `scaleX`/`scaleY` → `0.95` | 0 | 0.75 | `EASE_OUT` |
| Ground (face + background) | `alpha` → 0 | 0 | 0.5 | `EASE_OUT` |
| Color dial | `alpha` → 0 | 0.1 | 0.5 | `EASE_OUT` |
| Light (ambient) dial | `alpha` → 255 | 0.25 | 0.6 | `EASE_IN_OUT` |
| Complication (face-tinted icon, hub) | `alpha` → 0 | 0.1 | 0.5 | `EASE_OUT` |
| Complication (white icon, black hub) | `alpha` → 255 | 0.25 | 0.6 | `EASE_IN_OUT` |
| Rim vignette | `alpha` → 255 | 0.25 | 0.6 | `EASE_IN_OUT` |

Name them for the object, not a direction: each runs one way going idle and
back on wake, on the same curve. The core move is the 5% scale-down (10%
was tried first and read as too much); it spans the whole window underneath,
so the fades read as detail on one gesture rather than separate events. The staggering is the point for the
rest: a shared window cross-fades every layer through a muddy half-lit
midpoint, whereas offsetting them lets the dark lift before the color
arrives, and puts color under the marks before the light copy has finished
dissolving off the top.

**Scaling has to pivot on the screen center, not the group center.** A dial
group's own center sits ~513px off-screen, so `pivotX/pivotY = 0.5` swings
the visible rim away instead of shrinking it. `pivotX`/`pivotY` are
transformable, so `PIVOT_X`/`PIVOT_Y` express the screen center as a
fraction of the group's box and track the hour with it. Measured on-device,
the numeral bounding box scales 0.947 x 0.949 against the 0.950 target (and
0.894 x 0.899 against 0.900 when it was set to 10%).

**The hand carries no Variant of its own.** It keeps full color and full
length in ambient. An earlier version scaled it about its group pivot (the
dial center), which retracted the tip from the rim and left a gap; scaling
the composition instead carries the hand with the dial so the tip stays on
the marks. It needs two nested groups — the outer scales about the screen
center, the inner still rotates about the dial center — because one pivot
cannot serve both. Both boxes are `DIAL_SIZE`, so the inner cannot be
clipped by the outer.

### The ambient rim vignette

A `RadialGradient` in the last `PartDraw` ramps the outer 10% of the screen
width to pure black in ambient, so the dial does not end on a hard lit edge
against the bezel. It is drawn in screen coordinates outside the scaling
groups, so it stays pinned to the rim while the composition draws back
from it.

> **The two runtimes disagree about `positions`.** Wear OS 7 (Pixel Watch 5)
> **ignores** it and distributes stops evenly; the Wear OS 6 emulator honors
> it. The same four-stop file rendered a 10px rim on the emulator and a 75px
> wash across a third of the radius on the watch. So lay the stops out to be
> evenly spaced **by construction** and emit `positions` to match — then both
> readings give the same picture. `VIGNETTE_WIDTH` needs a value of the form
> `1/(2*(n-1))`; the generator asserts it.

> **The `Fill`'s own color must be OPAQUE.** `<Fill color="#00000000">` with
> a gradient inside renders **nothing at all** — silently, and the validator
> accepts it. The transparency belongs in the gradient stops, not the Fill.
> The tell is that even an absurd test ramp (black from half radius) changes
> nothing on screen.

Max brightness by radius, measured in ambient on a Pixel Watch 5 (426px,
radius 213, so the ramp should begin at 170):

| radius | 160 | 170 | 180 | 190 | 200 |
|---|---|---|---|---|---|
| Awake | 255 | 255 | 255 | 255 | 255 |
| Ambient | 217 | 217 | 164 | 114 | 53 |

### Measuring ambient on a device

The panel dims the whole AOD frame by ~0.85 (white 255 → 217), which is the
device, not the watch face. If you are checking whether something is being
faded, compare its ratio against a neutral's.

That ratio is also the only reliable way to tell an AOD capture from an
awake one: **`mScreenState` and what `screencap` returns are not in sync**,
so polling for `DOZE` and then capturing usually yields an awake frame.
Burst-capture instead and pick by peak brightness (~217 = AOD, 255 = awake).

Do not measure scale with a fixed-column probe — the dial rotates between
captures, so the same column samples different features. Use the numeral
bounding box, which is rotation-invariant.

A real watch drops adb the instant it sleeps, truncating captures and
killing `screenrecord` mid-file. Use an emulator for capture mechanics; it
holds the connection and `screen_off_timeout` forces DOZE on demand. Do
**not** trust it for gradients — see the `positions` note above.

### Wireless debugging on a real watch

`wear/tools/deploy-watch.sh` builds, installs, activates and hangs up.

> **`adb disconnect` does not stick.** adb runs its own mDNS discovery and
> **auto-connects** to anything advertising `_adb-tls-connect` — the device
> reappears under its service name (`adb-<serial>-<hash>._adb-tls-connect._tcp`)
> rather than as `host:port`, which is the tell. `ADB_MDNS_AUTO_CONNECT=0`
> is what actually stops it; the script exports it.

The connect port is **not stable**: it changes whenever Wireless debugging is
toggled on the watch (seen go 42765 → 45989). Pairing survives, so no new
code is needed, but the port has to be rediscovered — hence the mDNS lookup.
The *pairing* port rotates separately and its code is single-use, so a code
is only good for the dialog that is currently open.

To stop the watch advertising at all (and stop the "Wireless debugging
connected" notification landing on the face, where it intercepts the
long-press that opens the style editor), turn Wireless debugging off in
Developer options. It also turns itself off on reboot.

Testing note: a config `defaultValue` does **not** apply to a watch face
whose style is already stored, so changing a default and reinstalling shows
the old value. Uninstall first when testing defaults.

### Play Store release

Store assets and listing copy live in `store/play/` (validated with the
play-store-assets skill's `validate.py`). Release builds are signed with
the upload key in `wear/upload-keystore.jks` + `wear/keystore.properties`
(both gitignored — back them up outside the repo; Play App Signing can
reset a lost upload key).

```
./gradlew :wff:bundleRelease        # one AAB per flavor (wff/build/outputs/bundle/format{3,4}Release/)
```

Notes:
- A WFF package with minSdk >= 33 must contain NO dex files; release uses
  `isMinifyEnabled = true` so R8 strips the empty generated classes.
  bundleRelease fails with "cannot have dex files" if this regresses.
- Publish to the **Production** track with its form-factor selector set to
  "Wear OS only" — a separate track from the default phones/tablets one,
  which rejects a watch-only bundle outright.
- Store listing edits (screenshots, icon) sit in a "Draft changes" state
  until you click Next → Save. Draft assets do not count toward the Wear OS
  form-factor checklist, which silently blocks the Wear opt-in and therefore
  all public availability. If the checklist looks stuck, open the listing and
  check whether it says "Draft changes" instead of "Changes ready to send for
  review".
- Pre-check the Play watch face memory gate with google/watchface's
  `memory-footprint.jar --watch-face <aab> --schema-version <3|4>`, once per
  flavor.
- The `chronology_wear` AVD is configured at 1080x1080 (native) for
  store-quality screenshots. Screenshots must be flattened to RGB —
  `screencap -p` emits RGBA and Play rejects alpha.
- **Every release uploads both bundles** to the `wear:production` track
  (`fastlane supply --aab_paths <format3>,<format4>`; full command in
  `store/play/first-release-runbook.md`). Play serves each watch the highest
  versionCode it can install, so bump both flavors' `versionCode` for every
  upload and keep `format4` the higher. Each code needs its own
  `changelogs/<code>.txt`, at most 500 characters.

### Code structure

- `wear/wff/tools/generate_watchface.py` — the whole watchface: geometry, palettes, config schema; emits `main/res/raw/watchface.xml`, `format3/res/raw/watchface.xml` and `main/res/values/config_strings.xml`
- `wear/wff/src/main/res/` — generated XML plus manifest, preview, font
- `wear/wff/src/format3/res/raw/` — the generated format-3 copy

Rendering uses gabbro (260 px) as the reference coordinate space: all pixel
constants are gabbro values scaled by `screenMinDim / 260`.
`pebble/src/c/arcminute.c` is the source of truth for geometry.
