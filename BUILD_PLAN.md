# Build Plan

<!-- remaining-tally -->
**Remaining:** AGENT 4 · AUTO 0 · HUMAN 0 · ADB 0 · **4 open**
<!-- /remaining-tally -->
> Done work: [COMPLETED_TASKS.md](COMPLETED_TASKS.md). Feature protocol: [docs/FEATURE_MODULES.md](docs/FEATURE_MODULES.md).

**Status:** 🔲 open · ✅ done · ❌ blocked · **Owners:** AGENT · HUMAN · ADB · AUTO

Sequential [AGENT] first, then Parallel. After each AGENT step: python3 scripts/agent-run.py watch-agent-gates --once --autofix --scope auto.

> **Sprint 2+ Golden Path 1–11** archived in COMPLETED_TASKS.md (signing, F-Droid MODULE, R8 budget, UnifiedPush, crash-inbox, Settings chrome, feedback deep link, resume, emulator/ADR skills, OpenSSF, sanitize).

---

## Child Repo Playbook

### Sprint 2+ — Incremental Features

<!-- parallel_exception: board empty after outer-crop + WIP restore archive -->

> Natal chart disk widget archived in COMPLETED_TASKS.md. Template catch-up from agent-project-bootstrap v1.4.0 on chore/template-catchup-v1.4.0.

> **Sprint 2+ alarms-first UX-1…17** archived in COMPLETED_TASKS.md.

> **Sprint 2+ Human & device** archived in COMPLETED_TASKS.md (phoneScreenshots, 60s/90s/TalkBack/share, Dependabot #21).

> **Sprint 2+ Incremental Features — outer crop + WIP restore** archived in COMPLETED_TASKS.md.

> **Product base = published v1.10.0** (origin/main,
ersionCode ≥ 10109). Do not continue feature work on the parked 1.7.0 WIP branch (park/wip-1.7.0-features). On tree (uncommitted until ship): larm-tone-tts, clock-2d-noon-up, sky-occasions, wear-watchface, Chart agent (docs/features/birth-agent.md), Daily 2D outer-clip fix. Dropped: duplicate org.astroalarm.natal calculator/UI (published stro.birth Chart is canonical).

### Sequential

_(none open)_

### Parallel

| Task | Owner | Scope |
|------|-------|-------|
| — | — | _(none open)_ |
#### Human & device (after automation)

_(none open)_

### Sprint News — News Bot follow-ups

<!-- parallel_exception: independent news follow-ups; run sequentially -->

1. 🔲 [AGENT] Bump Compose BOM 2026.09.00 → 2026.11.01 (Compose 1.13 / Material3 1.5.0; needs Kotlin 2.2+ and compileSdk 37.1, check AGP) and fix Slider/RangeSlider call sites (`onValueChange` now required) — scope: examples/android/ (news P2, 2026-11-19) https://developer.android.com/blog/posts/jetpack-compose-november-2026-release
2. 🔲 [AGENT] Bump the Gradle wrapper 9.8.0 → 9.9.2 and commit the regenerated wrapper jar and distributionSha256Sum (4 High security fixes: SFTP host keys, snapshot dependency verification, TestKit temp dir, daemon registry, also gets the 9.9.1 Critical version-catalog fix) — scope: examples/android/gradle/wrapper/ (news P2, 2026-11-20) https://docs.gradle.org/9.9.2/release-notes.html
3. 🔲 [AGENT] Bake higher-detail equirectangular planet textures from the public USGS/NASA/OpenPlanetaryMap sources catalogued in GeoLibre's planetary basemaps (https://github.com/opengeos/GeoLibre, https://geolibre.app/demos/) and wire them into EarthGlobeRenderer / PlanetTextures, with a low-res bundled fallback and an APK size budget — do not depend on GeoLibre or tiles.geolibre.app at runtime. Prefer USGS Astrogeology simple-cylindrical mosaics (already equirectangular for SphereProjection): WMS https://planetarymaps.usgs.gov/cgi-bin/mapserv (map=/maps/{body}/{body}_simp_cyl.map; layers include MESSENGER_Color, MAGELLAN_color, GALILEO_VOYAGER, SSI_color, Titan_ISS_Controlled_Mosaic, NEWHORIZONS_PLUTO_MOSAIC, NEWHORIZONS_CHARON_MOSAIC) or Astropedia downloads https://astrogeology.usgs.gov/search. Moon/Mars also have OpenPlanetaryMap TMS originals (reproject to equirectangular; do not use the GeoLibre CORS proxy): Moon hillshaded albedo https://s3.amazonaws.com/opmbuilder/301_moon/tiles/w/hillshaded-albedo/{z}/{x}/{y}.png, Mars Viking MDIM2.1 http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/viking_mdim21_global/{z}/{x}/{y}.png, MOLA color/gray/hillshade on the same S3 hosts (TMS, Y-flipped). First pass: replace the ~120-byte placeholder maps for Mercury, Venus, and Mars at the existing 1024×512 JPEG budget used by earth_daymap.jpg / moon_map.jpg; keep NASA Blue Marble and SVS LROC Moon unless a clearly better public-domain mosaic fits the budget (aim to add ≤ ~1.5 MB total). Optional same-pipeline follow-on: Io, Europa, Ganymede, Callisto, Titan, Pluto, Charon. Jupiter/Saturn/Uranus/Neptune are not in the GeoLibre set — leave placeholders or add separate public-domain NASA mosaics only if documented. Licenses: AstroAlarm is MIT; GeoLibre is MIT (catalog only); NASA/USGS mosaics are U.S. government works (public domain) — credit NASA/JPL/USGS/JHU APL/SwRI/etc. per https://www.usgs.gov/information-policies-and-instructions/copyrights-and-credits; attribute OpenPlanetaryMap when using OPM tiles. Update examples/android/THIRD_PARTY_ASSETS.md. Existing colored-disk fallback in EarthGlobeRenderer stays if a texture is missing — scope: examples/android/app/src/main/res/drawable-nodpi/, examples/android/app/src/main/java/org/astroalarm/widget/{PlanetTextures,EarthGlobeRenderer}.kt, examples/android/THIRD_PARTY_ASSETS.md (feature P3, 2026-12-01)
4. 🔲 [AGENT] Bump the Gradle wrapper 9.9.1 → 9.9.4 and commit the regenerated wrapper jar and distributionSha256Sum (Critical Kotlin DSL plugin-accessor code injection, High includeModule regex filter; supersedes the open 9.9.2/8.14.8 wrapper row) — scope: examples/android (news P1, 2026-12-11) https://docs.gradle.org/9.9.4/release-notes.html

### Open PRs (synced)

> Auto-managed. Do not hand-edit rows inside the markers.

<!-- open-prs-sync:begin -->
_No open Dependabot or Release Please PRs._
<!-- open-prs-sync:end -->

### Local agent (This Computer)

Standing queue for This Computer. Rows: `🔲 [AGENT][LOCAL] … — scope: path`.

<!-- local-agent-lane:begin -->
_No local agent items._
<!-- local-agent-lane:end -->

### Cloud agent (Cursor Cloud)

Standing queue for Cursor Cloud. Rows: `🔲 [AGENT][CLOUD] … — scope: path`.

<!-- cloud-agent-lane:begin -->
_No cloud agent items._
<!-- cloud-agent-lane:end -->

### Template gaps (synced)

> Auto-managed. Do not hand-edit inside the markers.

<!-- template-gaps-sync:begin -->
_No template gaps._
<!-- template-gaps-sync:end -->

