# XMVora 0.15.0 / website v4 verification

## Client
- Final `./gradlew build --offline`: PASS, 1m33s.
- Disposable development-client harness: 16 PASS, 0 FAIL.
- Checks: plain names, styled username, colored rank prefix exclusion, legacy color/reset, matching scoreboard team, opposing team, shared melee/ranged filters, matching name colors across teams, BowAimbot, AimAssist, direct-hit cancellation, and disabled-module behavior.
- Actual local singleplayer screenshots captured: Navigator, Teams, ChestESP, MobESP, Trajectories, AutoArmor, Fullbright, AutoMine.
- Final remapped JAR: xmvora metadata/version checked, Teams class present, disposable test mod excluded.
- No separate final production-JAR gameplay session or live multiplayer-server test. Client-visible team/name data only; not an area-damage shield.

## Website
- Playwright Chromium desktop 1440x1000 and phone 390x844: PASS.
- English pages, centered title, eight expandable in-game images, same-page module/command/extra catalog, search/category/empty state/load-more checked.
- Compatibility supported/unsupported outcomes checked. Local links and matching downloadable JAR SHA-256 checked.
- No horizontal overflow, JavaScript errors, or external network requests during tests.
- No promise of zero lag on every device; images are compressed/lazy-loaded, the catalog is deferred and rendered in small batches, and there are no continuous animations or third-party libraries.
- features.html redirects to index.html#catalog; there is no separate feature/command catalog.
- No public deployment performed.

## Suggested next additions (NOT implemented by this release)
1. Explicit per-player allow/protect overrides, with visible reason for teammate matches.
2. A team-detection diagnostic panel showing scoreboard versus name-color evidence.
3. A per-server module policy/profile screen with safe default presets.
4. Keybind conflict warnings and a compact active-keybind overlay.
5. A screenshot privacy toggle hiding chat, coordinates and player names.
