# Decoding HTML entities in add-on metadata

This fork of [NuvioMedia/NuvioDesktop](https://github.com/NuvioMedia/NuvioDesktop) documents one fix: Nuvio displayed
HTML-escaped text from add-ons literally, so a cast card read **"Ed O&amp;apos;…"** instead of **"Ed O'Neill"**. For the
app itself (downloads, build instructions, license), see the [upstream repository](https://github.com/NuvioMedia/NuvioDesktop).

- **Fix commit:** [`b0da7093b`](https://github.com/SrthkS/NuvioDesktop/commit/b0da7093b) on branch
  [`fix/decode-html-entities-addon-meta`](https://github.com/SrthkS/NuvioDesktop/tree/fix/decode-html-entities-addon-meta)
- **Presentation:** [html-entity-decoding.pptx](.contrib/html-entity-decoding/html-entity-decoding.pptx) (8 slides with
  speaker notes; the slides are also shown [below](#presentation))
- **Detailed docs:** [spec](.contrib/html-entity-decoding/SPEC.md) ·
  [test report](.contrib/html-entity-decoding/TEST-REPORT.md) ·
  [PR description](.contrib/html-entity-decoding/PR-DESCRIPTION.md)

## The bug

Some add-ons (often ones built on IMDb data) send HTML-escaped strings in their meta and catalog JSON, for example
`"Ed O&apos;Neill"`. Nuvio stored and displayed those strings exactly as received.

- **Where it showed:** the details screen cast row, plus titles, descriptions, genres, episode titles and catalog cards
  (`Tom &amp; Jerry`).
- **When it showed:** whenever TMDB enrichment did not replace the add-on data: TMDB credits off, no TMDB match, empty
  credits, or the enrichment timeout. A card with initials and no photo is the giveaway, because TMDB cast always has
  photos.
- **Side effect:** two add-on cast sources holding `Ed O'Neill` and `Ed O&apos;Neill` did not de-duplicate, so one person
  could appear twice.

## Root cause

| Step | What happens |
|---|---|
| 1. Add-on `/meta` JSON | The string holds the nine literal characters `&apos;`, an HTML escape applied upstream |
| 2. `MetaDetailsParser` | Every field is read with `string()`, which returns the raw value |
| 3. TMDB enrichment | Replaces the cast only when TMDB returns people (`enrichment.people.ifEmpty { cast }`) |
| 4. `CastItem` | No photo, so it shows initials and a one-line, ellipsized name: "Ed O&amp;apos;…" |

This is **HTML escaping, not a charset problem**. The bytes are valid UTF-8 and decode correctly; a charset bug would
look like `Ã©`. Changing response charsets would not help, so the text has to be entity-decoded after JSON parsing.

## The fix

A new common-Kotlin helper, applied to display text only:

```kotlin
// composeApp/src/commonMain/kotlin/com/nuvio/app/core/format/HtmlEntities.kt
fun String.decodeHtmlEntities(): String
```

- **Fast path:** if the string has no `&`, it returns the same instance and allocates nothing.
- **Single pass:** decoded output is never scanned again, so `&amp;apos;` becomes `&apos;`, not `'`.
- **Named and numeric references:** 45 named entities (`&amp;` `&lt;` `&gt;` `&quot;` `&apos;` `&nbsp;`, typographic
  quotes and dashes, common accented letters) plus decimal and hex references across all of Unicode.
- **`&nbsp;` becomes a normal space**, so initials and de-duplication work on names.
- **Malformed input is left alone:** unknown names, a missing `;`, a lone `&` ("Fast & Furious"), invalid or surrogate
  code points, and over-long numeric references.
- **Common stdlib only:** no `java.*`, so the same code builds for desktop JVM, Android and iOS (Kotlin/Native).

The parsers gain a `text()` accessor that decodes, while `string()` stays raw for ids and URLs. Decoding happens at read
time, so de-duplication sees decoded names. CSV lists are split before decoding, so `&#44;` cannot split a name.

### What is decoded, and what stays byte-exact

| Decoded (display text) | Kept raw |
|---|---|
| Title, description, genres | Ids and keys: `id`, `imdb_id`, `type` |
| Country, awards, language | Image URLs: `poster`, `background`, `logo`, cast `photo` |
| Director, writer, cast names and roles | Link URLs and every stream field |
| Link names, episode titles and overviews, trailer names | Release info, runtime, rating |
| Catalog card name and description | Embedded stream names and descriptions (possible follow-up) |

In a URL, `&amp;` can be meaningful, so URLs must stay byte-exact. Tests pin every raw field.

## Files changed

| File (under `composeApp/src/`) | Change |
|---|---|
| `commonMain/.../core/format/HtmlEntities.kt` | **New.** The helper |
| `commonMain/.../features/details/MetaDetailsParser.kt` | `text()` accessor; decodes the display fields listed above |
| `commonMain/.../features/home/HomeCatalogParser.kt` | Decodes catalog `name` and `description` |
| `commonTest/.../core/format/HtmlEntitiesTest.kt` | **New.** 18 tests |
| `commonTest/.../features/details/MetaDetailsParserTest.kt` | New parser cases (27 tests in the class) |
| `commonTest/.../features/home/HomeCatalogParserTest.kt` | New catalog cases (9 tests in the class) |

No UI code, dependencies, build scripts or platform-specific source sets changed.

## Testing

Run on Windows 11 with JDK 27 and the Gradle 9.4.1 wrapper:

```powershell
.\gradlew.bat :composeApp:desktopTest --tests "com.nuvio.app.core.format.HtmlEntitiesTest" --tests "com.nuvio.app.features.details.MetaDetailsParserTest" --tests "com.nuvio.app.features.home.HomeCatalogParserTest" -x :composeApp:buildWindowsPlayerBridge
```

| Platform | Result |
|---|---|
| Desktop JVM (Windows, macOS, Linux), changed classes | **54/54 pass** |
| Desktop JVM, full suite | 2,252 of 2,273 pass, 15 skipped. The 6 failures exist without this change (Windows file locking, Linux path handling, native player teardown, and one test-order-dependent test) |
| Android host (Robolectric) | Not run: no Android SDK on the test machine |
| iOS simulator (Kotlin/Native) | Not run: needs macOS and Xcode |

Full details, including the edge cases added during review, are in the [test report](.contrib/html-entity-decoding/TEST-REPORT.md).

## Known edges and follow-ups

**Accepted trade-offs**
- A title meant to show `&amp;` literally now shows `&`.
- Double-encoded text (`&amp;apos;`) decodes once and stays visible as `&apos;`.
- Decoded names merge with plain ones, so a cast list can get shorter.

**Possible follow-ups**
- Catalog genres in `HomeCatalogParser` are still raw and can show on the home hero.
- Embedded stream names and descriptions are still raw.
- The subtitle cue parsers could reuse the helper and lose their `&amp;lt;` double-decode.

## Presentation

Download: [html-entity-decoding.pptx](.contrib/html-entity-decoding/html-entity-decoding.pptx)

![Title slide](.contrib/html-entity-decoding/slides/slide-1.png)
![Escaped add-on text reached the screen](.contrib/html-entity-decoding/slides/slide-2.png)
![The raw string travels from JSON to the card](.contrib/html-entity-decoding/slides/slide-3.png)
![One helper, applied to display text only](.contrib/html-entity-decoding/slides/slide-4.png)
![What is decoded, and what stays byte-exact](.contrib/html-entity-decoding/slides/slide-5.png)
![All 54 target tests pass on desktop](.contrib/html-entity-decoding/slides/slide-6.png)
![Known edges and follow-ups](.contrib/html-entity-decoding/slides/slide-7.png)
![Before merging](.contrib/html-entity-decoding/slides/slide-8.png)
