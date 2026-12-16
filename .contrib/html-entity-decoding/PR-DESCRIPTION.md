# PR description: decode HTML entities in add-on metadata text

Paste everything below the line into the pull request. Before submitting, fill in the items marked **TODO**: the
issue link, a before/after screenshot, and the policy checkboxes (only you can confirm those).

Suggested title: `fix: decode HTML entities in add-on meta and catalog text`

---

## Summary

Some add-ons send HTML-escaped text in their meta and catalog JSON, for example `"Ed O&apos;Neill"`. Nuvio showed that
text exactly as received, so the details screen cast row read "Ed O&apos;…". This PR adds a small common-Kotlin helper,
`String.decodeHtmlEntities()`, and applies it in `MetaDetailsParser` and `HomeCatalogParser` to display-text fields only.
Ids, URLs and machine values are left byte-exact.

## PR type

- [x] Reproducible bug fix
- [ ] UI glitch/bug fix
- [ ] Behavior bug/regression fix
- [ ] Small maintenance only, with no UI or behavior change
- [ ] Docs accuracy fix
- [ ] Translation/localization only
- [ ] Approved larger or directional change

## Why

The JSON is valid UTF-8; the string really contains the characters `&apos;`, an HTML escape applied upstream (often by
IMDb-derived add-ons). It is not a charset problem, so it has to be decoded after JSON parsing.

The raw text is visible whenever TMDB enrichment does not replace the add-on data: TMDB credits turned off, no TMDB match,
empty credits, or the enrichment timeout. In the cast row one person could also appear twice, because two add-on cast sources holding "Ed O'Neill" and
"Ed O&apos;Neill" did not de-duplicate. Titles, descriptions, genres, episode titles and catalog cards are
affected the same way (`Tom &amp; Jerry`).

## Desktop scope

Desktop shared code. The helper and both parsers live in `commonMain`, which the desktop JVM target (Windows, macOS,
Linux) compiles, and no desktop-specific source set parses add-on metadata, so the fix has to go in shared code. Android
and iOS pick up the same fix because they share these parsers.

## Issue or approval

**TODO:** `Fixes #<issue>`, or explain why there is no issue.

## UI / behavior impact

- [ ] No UI change
- [ ] No behavior change
- [x] UI changed only to fix a documented glitch/bug
- [x] Behavior changed only to fix a documented bug/regression
- [ ] UI change has explicit maintainer approval
- [ ] Behavior change has explicit maintainer approval

No Compose/UI code changed. The displayed text is corrected, and decoded names now de-duplicate against their plain forms
(the cast list can get shorter).

## Policy check

**TODO:** tick these yourself after checking each one.

- [ ] I have read and understood `CONTRIBUTING.md`.
- [ ] This PR is small, focused, and limited to one problem.
- [ ] This PR is scoped to the desktop app, desktop packaging, desktop documentation, or shared code required for desktop behavior.
- [ ] This PR is not cosmetic-only.
- [ ] Any UI change fixes a linked glitch/bug and includes visual proof, or this PR has no UI change.
- [ ] Any behavior change fixes a linked bug/regression or has explicit approval, or this PR has no behavior change.
- [ ] This PR does not bundle unrelated refactors, cleanups, formatting, or drive-by changes.
- [ ] This PR does not add dependencies, architecture changes, migrations, or product-direction changes without explicit approval.
- [ ] I listed the testing performed below.

## Changes

| File (under `composeApp/src/`) | Change |
|---|---|
| `commonMain/.../core/format/HtmlEntities.kt` | **New.** `String.decodeHtmlEntities()`: single pass, fast path when there is no `&`, 45 named entities plus decimal and hex references, malformed references left as they are |
| `commonMain/.../features/details/MetaDetailsParser.kt` | New `text()` accessor for display fields. Decodes name, description, genres, country, awards, language, director, writer, cast names and roles, link names, episode titles and overviews, trailer names |
| `commonMain/.../features/home/HomeCatalogParser.kt` | Decodes preview `name` and `description` |
| `commonTest/.../core/format/HtmlEntitiesTest.kt` | **New.** 18 tests |
| `commonTest/.../features/details/MetaDetailsParserTest.kt` | New parser cases (27 tests in the class) |
| `commonTest/.../features/home/HomeCatalogParserTest.kt` | New catalog cases (9 tests in the class) |

How the helper behaves:

- **Single pass.** Decoded output is never scanned again, so `&amp;apos;` becomes `&apos;`, not `'`.
- **`&nbsp;` becomes a regular space**, so initials and de-duplication work on names.
- **Left as they are:** unknown names, a missing `;`, a lone `&` ("Fast & Furious"), invalid or surrogate code points,
  and over-long numeric references.
- **Common stdlib only.** No `java.*`, so it builds for Kotlin/Native.
- CSV lists are split before decoding, so `&#44;` cannot split a name.

## Scope boundaries

Not changed on purpose:

- Ids, keys and URLs (`id`, `imdb_id`, `poster`, `background`, `logo`, cast `photo`, `links[].url`, stream fields).
  `&amp;` can be meaningful in a URL.
- Machine values (`releaseInfo`, `released`, `runtime`, `imdbRating`, trailer `site`/`type`).
- Embedded stream `name`/`description` in `videos[].streams`. A test pins them as raw.
- Catalog `genres` in `HomeCatalogParser` (possible follow-up).
- Media-server mappers (Plex, Jellyfin/Emby, Silo) and the subtitle cue parsers.
- No UI polish, dependency, build-script or platform source-set changes.

## Testing

Windows 11 (build 26300), JDK 27, Gradle 9.4.1 wrapper:

```
gradlew.bat :composeApp:desktopTest --tests "com.nuvio.app.core.format.HtmlEntitiesTest" --tests "com.nuvio.app.features.details.MetaDetailsParserTest" --tests "com.nuvio.app.features.home.HomeCatalogParserTest" -x :composeApp:buildWindowsPlayerBridge
```

- **Target classes: 54/54 pass** on desktop JVM.
- **Full `desktopTest`:** 2,252 passed, 6 failed, 15 skipped out of 2,273. None of the 6 involve this change: 5 fail on
  Windows without it (file locking, Linux path handling, native player teardown) and
  `ServerCatalogTest.catalogDetailsSettingUsesCompatibleIdsOnly` depends on test order and passes alone.
- `compileCommonMainKotlinMetadata` reports 18 errors that existed before this change, all in unrelated JVM-only files.
  None are in the changed files.
- **Not run:** Android host tests (no Android SDK on this machine) and iOS (`iosSimulatorArm64Test` needs macOS).

**TODO:** manual check. Turn off TMDB enrichment, open a title whose add-on cast contains `&apos;`, and confirm the card
reads "Ed O'Neill" with initials "EO". Also check a catalog card with `&amp;` in its title.

## Screenshots / Video

**TODO:** before/after screenshot of the cast row ("Ed O&apos;…" → "Ed O'Neill").

## Breaking changes

None.

## Linked issues

**TODO:** issue link, or `No linked issue - <reason>`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
