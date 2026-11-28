# DeadSet — Living Progress Tracker

This file holds the **working state** of the improvement plan. Any agent (Claude Code, Cursor, or a person) should read it before starting and update it before stopping.

- **Why each item exists:** [`IMPROVEMENT_PLAN.md`](IMPROVEMENT_PLAN.md). It covers the reasoning, feature ideas, and segue-family research. It changes rarely.
- **What's done and what's next:** this file. It changes every session.

---

## How to use this file

1. **Start of session:** read **Current focus** and the newest **Handoff log** entry.
2. **Pick a step:** take the first unchecked `[ ]` step in the current phase. Mark it `[~]` (in progress) and add your tool name, e.g. `[~] (Cursor)`.
3. **Finish a step:** change it to `[x]`, add the short commit hash, and note anything surprising under the step.
4. **End of session:** add a **Handoff log** entry at the top. Say what changed, what's half-done, and what the next agent should do first.
5. **Plan changes:** edit the steps here. Update `IMPROVEMENT_PLAN.md` only if the *reasoning* changed.
6. **Working rules** (one task per turn, tests before commit, ground rules): see [`../AGENTS.md`](../AGENTS.md). Cursor and Claude Code both read it.

Legend: `[ ]` todo · `[~]` in progress · `[x]` done · `[-]` dropped (say why)

---

## Current focus

**Where the code is (read this first):**
- **`main` is the working line** (through 6.1): Phases 0–1, 2 (except C4), 3–4 (except live keys), 5.1–5.7, seed reset, A1–A3, **C1–C3 + C5–C7 + 2.4 + D1–D2**, **6.1**. DB **v12**.
- **H4 and 6.3b merged; audit back (2026-11-24).** 6.3b is a clean behavior-preserving split. H4 changed the quiz layout (Next can be unreachable) and merged past a posted CodeRabbit Major finding. **H5** fixes that plus a new flaky test. Deploy D1 Worker when owner has CF + Ticketmaster key.

**Next up (in order):**
1. **H5** Audit fixes for H4/6.3b (Phase 6, after 6.3b).
2. **HARD STOP after H5** for Claude Code audit. Do **not** start 6.6, A5, C4 or key/Cloudflare work.
3. **Blocked on owner:** A5 / 6.6 package IDs; 4.3 Ticketmaster key + Cloudflare deploy.
4. **C4** Relisten cross-check remains optional — deferred (not blocking).

**Merge rule (owner, 2026-11-23):** merge as soon as the `test` check is green. **Never merge on a red `test` check** (#29 did); re-run flaky jobs until they pass. CodeRabbit is **advisory**: don't wait for it or re-request it. If it has already posted findings when you're ready to merge, fix them first; otherwise merge. Claude Code audits everything at each audit stop (next: after H5) and reads any CodeRabbit comments then.

**Open decisions for the owner**
- [x] **Catalog asset in git.** _Decided (agent, R3):_ keep `catalog.db` **gitignored** (~10MB); regenerate with `./gradlew :tools:importer:run --args=--build-catalog` after `--fetch`. `assembleRelease` fails via `verifyCatalogAsset` when the file is missing. Do not commit the binary unless the owner asks. CI `minifyReleaseWithR8` does not require the asset.
- [x] **Catalog merge on upgrade.** _Decided (agent):_ fresh installs use `createFromAsset`; existing installs keep `user_show_data` via migrations. Future catalog refresh = upsert catalog tables by PK, never touch `user_show_data`.
- [x] **C4 timing.** _Decided (agent):_ defer optional Relisten `--crosscheck` until after C5 catalog.db; network-heavy and not required to ship the corpus.
- [x] **Importer set-type heuristic (C1).** _Decided (agent, reversible):_ 1–2 sets → `SET_1`/`SET_2`; 3+ sets → last is `ENCORE`, earlier `SET_1`…`SET_3` (capped). gdshowsdb has no set labels. Revisit when C5 maps into Room if real encores are mislabeled.
- [ ] **A5 package/app IDs.** What should the Kotlin package and `applicationId` be (e.g. `app.deadset` / `app.deadset.android`)? Don't change them until the owner answers: changing the app ID orphans existing installs.
- [x] **Seeded attendance and reviews.** _Decided (owner, relayed 2026-11-21): reset the six. Done on branch `phase-5-seed-reset`: seeds ship unattended with no review/rating/companions/favorite; existing installs are cleared only where the data still matches the invented fingerprint (`CuratedShows.legacySeedPersonalData`), so user edits survive. Follow-up (owner, 2026-11-21): the other 10 seeds' invented ratings, reviews and favorite songs are blanked too. Cleanup on existing installs now requires rating, favorite, companions and the full invented review to all match exactly, and resets attendance only for the six where it was invented._ Original note: The seed data marks **6 shows as attended** (5 Grateful Dead incl. Soldier Field '95, plus Terrapin Flyer at Martyrs' 2024), each with an invented first-person review, rating and companions. These show up in My Shows, stats and the chase list as if you went. Options: (a) reset all seed shows to unattended with blank reviews, leaving the shows themselves (recommended; your own edits on a device are kept); (b) keep as demo data; (c) tell me which of these you really attended.
- [x] **Phase 2 dataset** (step 2.1). **Resolved: gdshowsdb** (https://github.com/jefmsmit/gdshowsdb). Verified 2026-11-21: `LICENSE.txt` is **MIT** ("Copyright (c) 2013 Jeff Smith"); data is `data/gdshowsdb/YYYY.yaml` (1965–1995) plus `song_refs.yaml`; each song has `:segued: true|false`. Setlists most likely derive from Deadlists (the repo has `deadlists_parser.rb`, but no explicit statement), so credit both. Rejected: setlist.fm (no copying allowed), gratefulstats.com (terms forbid scraping), jerrybase.com / gdsets.com (no license; owner may ask Jerrybase for permission separately). See Phase 2 below.
- [ ] **4.3 API keys.** Owner has applied for a Ticketmaster key (not received). Bandsintown's placeholder `app_id` is rejected (confirmed on device). Code path for the key lands with D1 (proxy, behind a feature flag); Bandsintown stays config-driven and is skipped when unset.

---

## Environment notes (read before running anything)

| Thing | Detail |
|---|---|
| JDK | Not on PATH. Use Android Studio's: `export JAVA_HOME="/c/Program Files/Android/Android Studio/jbr"` (bash) or `$env:JAVA_HOME="C:\Program Files\Android\Android Studio\jbr"` (PowerShell). In Cursor's terminal set it once per shell before any `gradlew` call. |
| Run tests | `./gradlew --offline :app:testDebugUnitTest` (Robolectric, about 20 s once warm). Must pass before every commit. |
| Token economy | Never paste or read whole data files (gdshowsdb YAML, generated DBs, schema JSON) into the chat. Work from small samples, `grep`, and summarized importer output. |
| Full build | `assembleDebug` needs a local `debug.keystore` (git-ignored). One exists on this machine; elsewhere generate it with `keytool -genkeypair -keystore debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -validity 10000 -dname "CN=Android Debug,O=Android,C=US"`. |
| Offline | `--offline` works with cached deps. **New dependencies need network** (e.g. `room-testing`, `navigation-compose`). |
| minSdk 24 | **Don't use `java.time`.** Core library desugaring is off. Use `com.example.data.todayIsoDate()` (`data/DateUtils.kt`) or `SimpleDateFormat`. |
| Python | Not installed. Use the Kotlin/Gradle tools or shell scripts. |
| Emulator | AVD `Medium_Phone_API_37.0`. Start headless: `ANDROID_AVD_HOME='C:\Users\mhbro\.android\avd' "$LOCALAPPDATA/Android/Sdk/emulator/emulator.exe" -avd Medium_Phone_API_37.0 -no-window -no-audio -gpu swiftshader_indirect`. Then `adb install -r app/build/outputs/apk/debug/app-debug.apk`, `adb shell am start -n com.aistudio.deadset.kxwmtp/com.example.MainActivity`, `adb exec-out screencap -p > shot.png`. A local git-ignored `debug.keystore` was generated so `assembleDebug` works. Create one with `"$JAVA_HOME/bin/keytool"` (see README). |
| Do-not-touch | `signingConfigs` blocks in `app/build.gradle.kts` (originally required by AI Studio; CI must generate `debug.keystore` in a step instead of changing them). |
| Git | Work on a branch per step (`phase-N-step-X.Y-<slug>`), open a PR, merge with a merge commit (keeps the hashes cited here valid). `.idea/` is untracked; don't commit it. |
| GitHub CLI | Not on PATH: `"/c/Program Files/GitHub CLI/gh.exe"` (bash) / `& "C:\Program Files\GitHub CLI\gh.exe"` (PowerShell). Logged in as the repo owner. |
| Code review | **CodeRabbit** reviews each PR automatically (status check "CodeRabbit"). **Advisory since 2026-11-23** (owner decision): the free tier (≈ 1 review/hour) kept blocking merges, and Claude Code audits each batch at the audit stops instead. Don't wait for it; "Review rate limited" means it skipped, and that's fine. If it has posted findings before you merge, fix them and reply on each thread. The **`test` check** is the required gate. |
| CI | GitHub Actions workflow `.github/workflows/ci.yml` (step A3): unit tests on push/PR to `main`. |

## Conventions

- Package root is `com.example` (scaffold default; renaming it is A5/6.6, needs owner IDs). App ID is `com.aistudio.deadset.kxwmtp`.
- Every user-visible fact (dates, venues, prices, setlists, reviews, segues) must come from a real source or from the user. **No invented data in seeds.** If sources disagree, mark the item uncertain rather than picking one. Tests enforce no future-dated seeds and no invented personal data on seeds.
- **Lean dependencies.** Prefer the standard library, OkHttp and org.json over adding a library.
- **Cross-platform build tooling.** The owner's machine has no Python; any build tool (e.g. the importer) must be Kotlin/JVM via Gradle and work on Windows and Linux.
- **Credentials** come from `.env`/env vars or `local.properties`, never committed. Don't ship secrets in `BuildConfig` for release (see D1).
- **Migrations** read setlist JSON raw (org.json), never through app model classes; parent-table rebuilds must park child rows first (see 1.5/1.6 notes).
- Seed rows that need to be removed from existing installs go in `CuratedShows.retiredSeedShowIds`. They're deleted only if the user never claimed them.
- Commit messages end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` when Claude authored them.

---

## Phase 0: Stop the bleeding ✅

- [x] Remove Spotify integration; add "Listen on Archive.org" link (`4762086`)
- [x] Delete hard-coded fake tour schedule; Tickets tab shows only API results and drops past dates (`4762086`)
- [x] Remove two invented future-dated Terrapin Flyer seed shows, plus cleanup for existing installs (`4762086`)
- [x] Persist trivia progress and profile (`data/local/UserPrefsStore.kt`, SharedPreferences) (`4762086`)
- [x] Fix Daily Five key (day-of-year → ISO date) and `clearSegueFilter()` tab jump (`4762086`)

---

## Phase 1: Data foundation

Goal: user data survives schema changes; one source of truth for setlists; transitions modelled properly.

- [x] **1.1 Schema baseline.** In `app/build.gradle.kts`, add `ksp { arg("room.schemaLocation", "$projectDir/schemas") }`. Set `exportSchema = true` in `AppDatabase.kt`. Build once at **version 3** so `app/schemas/.../3.json` is generated, then commit it.
  _Done when:_ `3.json` is committed and the DB version is still 3. (_see commit "Export Room schema v3 baseline"_)
  _Note:_ `ShowEntity`/`SongPerformanceEntity` are unchanged since `84e62cb`, so `3.json` (identityHash `2b2e24c2…`, 31 columns, 7 indices) matches the v3 DBs already on devices. Every future entity change must bump `version` and commit the new `N.json`.
- [x] **1.2 Stop destructive migration.** Remove `fallbackToDestructiveMigration()`. Add the `androidx.room:room-testing` dependency (needs network). Add a `MigrationTestHelper` test scaffold (Robolectric or androidTest).
  _Done when:_ the app opens an existing v3 DB with no data loss and the migration test infrastructure runs. (_see commit "Stop destructive migrations"_)
  _How it works now:_
  - `AppDatabase.applyMigrationPolicy()` is the single builder config; the app and the tests both use it.
  - Only versions 1–2 (pre-baseline, schemas unknown) are rebuilt. From v3 on, a missing migration **crashes instead of wiping data**. Checked by temporarily bumping to v4 with no migration: `IllegalStateException`.
  - **Recipe for every future schema change:** bump `AppDatabase.VERSION`, write `Migration(N, N+1)`, add it to `ALL_MIGRATIONS`, run `:app:kspDebugKotlin` to export `N+1.json`, commit it, and add a seeded-data test in `app/src/test/.../data/local/MigrationTest.kt`.
  - Schemas are exposed as **debug** assets (Robolectric can't see `src/test` assets); release APKs don't include them.
- [x] **1.3 Fix seeding foreign-key edge case.** In `ShowRepository.checkAndSeedDatabase()`, the branch where `count > 0` but `perfCount == 0` inserts performances for curated shows that may not exist, which throws `SQLiteConstraintException`. Insert or ignore the curated shows first, or sync only the shows that exist. Add a test. (_see commit "Rebuild song performances from stored shows"_)
  _Also fixed:_ that branch and `restoreCuratedOfflineCatalog()` rebuilt song rows from **seed** setlists, overwriting user segue edits and leaving `setlistJson` and `song_performances` out of sync. Both now rebuild from the stored rows, custom shows included. Tests are in `app/src/test/.../data/repository/SeedingTest.kt`.
- [x] **1.4 `songs` table + name normalization.** Columns: `id`, `canonicalName`, `aliases` (JSON or a child table), `writers`, `debutDate`. Seed canonical names for every song in `CuratedShows`, with aliases such as St. Stephen/Saint Stephen, Lovelight/Turn On Your Love Light, Slipknot!/Slipknot. Add `normalizeSongName()` and route all setlist writes through it.
  _Migration 3→4._ (_see commit "Add songs table and song-name normalization"_)
  _As built:_
  - `data/songs/SongNames.kt`: `songKey()` (case/punctuation/`&`/hyphen/leading-"The" insensitive; doubles as `songs.id`), `SongCatalog` (canonical names + shorthand aliases like GDTRFB, Playin', Lovelight), and `SongResolver`, which the repository **and** the migration share.
  - Tables: `songs(id, canonicalName)`, `song_aliases(aliasKey → songId)`. `song_performances` gains a `songId` FK and index (the table is rebuilt in the migration).
  - Canonical names = the existing seed spellings (e.g. "Saint Stephen"), so nothing visible changed and the old segue filter still works until 1.7. A test enforces that every seed title is already canonical.
  - **Deviation:** `writers`/`debutDate` were left out. They'd ship empty, and those facts need sources (add them with 5.5, in their own migration).
  - Not normalized: free-text fields like `favoriteSong`, and trivia text.
  - Changing a canonical name later needs a migration; `ensureSongCatalog()` uses INSERT IGNORE and won't rename existing rows.
- [x] **1.5 `TransitionType`.** Add an enum (`NONE`, `SEGUE "->"`, `TRANSITION ">"`, `JAM_INTO "~>"`, `TEASE`). Replace `SongEntry.isSegue` / `SongPerformanceEntity.isSegue` with `transitionOut`. The migration maps `isSegue=1 → SEGUE`. Update `SegueIndicatorPill` to cycle through the types and `ShowDetailScreen` to show them.
  _Migration 4→5._ (_see commit "Replace isSegue with TransitionType"_)
  _As built:_
  - `TransitionType { NONE, SEGUE "->", TRANSITION ">", JAM "~>" }` in `Models.kt`, with `next()` (pill cycles Stop → Segue → Transition → Jam) and `connects`. It's stored by enum **name** as TEXT (`song_performances.transitionOut`, JSON `transitionOut`); never rename a constant without a migration.
  - `SongEntry.isConnected` (computed, not serialized) replaces boolean reads in stats, trivia, profile, and the setlist ribbon.
  - **Deviation:** no `TEASE` value. A tease is inside one song, not a junction between two; it gets its own field later. Also `JAM_INTO` is named `JAM`.
  - **Rule learned (applies to every future migration):** migrations must not parse setlists through `Converters`/`SongEntry` (they change over time). Use `rewriteSetlistJson()` (raw org.json) in `Migrations.kt`. `MIGRATION_3_4` was switched to this; the old version would have erased segue tags on v3 installs upgrading to v5. Covered by "a v3 install upgraded all the way keeps its segue tags".
- [x] **1.6 Single source of truth.** Make `song_performances` the canonical setlist store: search, stats, and the trivia generator all read from it. Drop `ShowEntity.setlistJson` (SQLite needs a table rebuild in the migration). Keep `position`, which `toSongEntry()` currently drops.
  _Migration 5→6. Highest-risk step: write the migration test first._
- [x] **1.7 Exact segue query.** Add a DAO query that matches adjacent rows: `a.songId = :from AND b.songId = :to AND b.trackOrder = a.trackOrder + 1 [AND a.transitionOut = 'SEGUE']`. Replace the word-matching segue filter in `DeadSetViewModel.applyFilters`. Add a test showing that "Playing in the Band ➔ Uncle John's Band" no longer matches unrelated shows.
- [x] **1.8 Upcoming is computed, not stored.** Replace reads of `ShowEntity.isUpcoming` with `date > todayIsoDate()`. Drop the column in the 1.6 migration.
- [x] **1.9 Move stats off the main thread.** Run `computeOverallStats` on `Dispatchers.Default` (or as SQL aggregates once 1.6 lands).
  _As built (1.6–1.9 in one PR, all migration 5→6):_
  - **1.6:** `setlistJson` is gone; `song_performances` is the only setlist store. `ShowRepository.saveShow(show, songs)`, `getSetlist(showId)`, `toggleSongTransition(showId, i)`. The ViewModel builds `UiState.songsByShow` from `allShowsWithSongs`; screens get setlists from it (`viewModel.songsFor`). Seeds are `SeedShow(show, songs)`. `Converters` (Moshi JSON) was deleted as dead code. `position` is derived per set in `ShowWithSongs.orderSongs()` (no column). Repair and restore now fill only curated shows that have **no** setlist rows, so edits are never overwritten; a custom show that somehow lost its rows can't be rebuilt (there is no second copy anymore).
  - **Migration gotcha:** rebuilding a parent table (`shows`) means DROP TABLE, which with FKs on would CASCADE-delete child rows. `MIGRATION_5_6` parks `song_performances` in a constraint-free temp table first. Reuse this pattern for any future parent-table rebuild. It also backfills rows from JSON for any show that had JSON but no rows.
  - **1.7:** done in memory (`data/setlist/SegueMatcher.kt`), not as a DAO query: the ViewModel already holds every setlist, and a pure function is easy to test. It matches adjacent songs, in order, with every link connected (any `TransitionType` but NONE), titles resolved through catalog aliases.
  - **1.8:** `ShowEntity.isUpcoming` is an extension property: `date >= today` (a show dated today counts as upcoming). Import `com.example.data.local.isUpcoming`.
  - **1.9:** ViewModel filtering and stats run on `Dispatchers.Default`.

## Phase 1b: Cleanup & safety (from external review, 2026-11-21)

Do these after the working-line PR merges, one per PR (or batch A1–A3).

- [x] **A1 Trim unused dependencies.** (`d9a971a`, PR #6) Removed unused `logging-interceptor`, Firebase BoM, all Firebase library catalog entries, and the `google-services` plugin. Confirmed no `HttpLoggingInterceptor` / Firebase references in `app/src`. `.env.example` uses `YOUR_BANDSINTOWN_APP_ID` sentinel (empty BuildConfig values break javac). `testDebugUnitTest` + `assembleDebug` green.
- [x] **A2 Remove AI Studio leftovers + README.** Deleted tracked `.aistudio/` and `public/` media plus `metadata.json`; added `.aistudio/`, `public/`, `metadata.json` to `.gitignore` (`.idea/` already ignored). README already covered build/JDK/keystore/credits/env vars from the Phase 3–5 docs work; lightly updated Bandsintown env note.
- [x] **A3 GitHub Actions CI.** `.github/workflows/ci.yml`: on push + PR (path-filtered), `concurrency` with cancel-in-progress, JDK 17 Temurin + Gradle cache, generates `debug.keystore` with `keytool` in a step (never committed; `signingConfigs` untouched), runs `:app:testDebugUnitTest`, uploads results with 3-day retention. Release-shrink check deferred to D2.
- [x] **A4 Demo seed data.** Done on the working line: all 16 seeds ship unattended with no invented review/rating/companions/favorite; existing installs are cleaned only where data still matches the invented fingerprint (`CuratedShows.legacySeedPersonalData`).
- [ ] ⏸ **A5 Package + applicationId rename** (= 6.6). **Ask the owner for the IDs first.** Rename `com.example` → owner's package (namespace + directories + Room schema dir name changes with the package!) and `applicationId`. Note: the Room schema folder is named after the DB class's package; move `app/schemas/com.example.data.local.AppDatabase/` accordingly and keep `MigrationTest` green.
- [x] **B1 = 1.6/1.7** (single source of truth + exact segue match). Done in Phase 1. The external review asked for a DAO "song X segued into Y" query; the app uses the in-memory `SegueMatcher` (fine at ~2,400 shows). **Add the DAO query in C6** so importer tests can check segues straight against the built DB.

## Phase 2: Full catalog (gdshowsdb importer)

Source: **gdshowsdb** (MIT) — see Open decisions. Expect ≈2,358 shows, ≈39,774 song performances, ≈16,577 `:segued: true` flags, ≈282 shows with no setlist (figures from the external review; verify with importer output). `:segued:` is yes/no only, so map `true → SEGUE`, `false → NONE` (it can't tell `>` from `->`). Credit gdshowsdb **and** Deadlists in the app.

- [x] **2.1 Choose dataset.** gdshowsdb (see above).
- [x] **C1 / 2.2 `tools/importer` module.** (`d7d1543`) Pure-Kotlin `:shared` holds `songKey` / `SongCatalog` / `SongResolver`; `:app` and `:tools:importer` depend on it. Hand YAML parser (`GdshowsYamlParser`) for gdshowsdb list-of-maps shape (`:sets` → `- :uuid:` → `:songs` → `:name`/`:segued`); skips `---` markers. Cornell fixture + year smoke (1977: 60 shows / 1233 songs / 398 segued). CI paths include `shared/**` and `tools/**`.
  _Note:_ set-type heuristic documented under Open decisions (last of 3+ = ENCORE).
- [x] **C2 Fetch + cache.** (`6756615`) `GdshowsFetcher` (`--fetch` / `--force`) downloads 31 year YAMLs + `song_refs.yaml` into gitignored `tools/importer/cache/`, pins tip SHA via GitHub API, writes committed `tools/importer/provenance.json`. Verified full parse: **2358 shows / 39774 songs / 16577 segued / 282 empty** (matches plan figures). Parser follow-up: same-day keys `YYYY/MM/DD/N:`.
- [x] **C3 Normalize.** (`76ac69a`) `--normalize` parses the cache through `SongResolver`, writes gitignored `out/unmatched.csv` (count, song_key, sample_name). Corpus run: 14746 catalog-matched / 25028 unmatched performances / **399** distinct keys outside the seed-sized `SongCatalog` (expected; C5 will insert corpus songs — aliases still hand-added, never auto-guessed).
- [ ] **C4 Cross-check (optional `--crosscheck` flag).** _Deferred until after C5._ Free Relisten API (no key; ~2,000 calls; cache every response; one request at a time with a delay; honest User-Agent). Compare dates/venues/segues, write `out/discrepancies.csv`, and **mark disagreeing shows uncertain** (a flag column) rather than picking a winner. Archive.org's GratefulDead collection is a second free option; its item identifiers can power a per-show "Listen" link (today's link searches by date).
- [x] **C5 / 2.3 Build `catalog.db` + user-table split.** (`bcd975c`) DB **v11**: `ShowCatalogEntity` / `user_show_data` / `shows_with_user` view; MIGRATION_10_11 + MigrationTest. UI still reads `ShowEntity` (view). `--build-catalog` builds Room-valid SQLite from `schemas/.../11.json` + cache (2358 shows / 438 songs / 39774 perfs; empty `user_show_data`). Asset gitignored (~10MB); `createFromAsset` when present. Merge policy: upsert catalog by id, never touch user tables.
- [x] **C6 Tests.** (`80f8da0`) `ShowDao.showIdsWithAdjacentSongs` (optional SEGUE filter) + `SegueDaoTest`. `CatalogIntegrityTest` builds from cache: 2358 shows / 39774 perfs, no future dates, Cornell 20-song setlist + Scarlet→Fire SEGUE (skips when cache absent).
- [x] **C7 About / credits screen.** (`2bff429`) Profile → About / Credits (`ScreenState.AboutCredits`). `CatalogCredits` lists gdshowsdb (MIT text verified), Deadlists, Archive.org. Relisten omitted (C4 unused). Unit test covers required names + MIT body.
- [x] **2.4 Perf check.** (`5d57b7e`) `CatalogPerfTest`: synthetic 2358×17 corpus — stats ~16ms, familyStats ~382ms, songFlow ~28ms, transitionGraph ~16ms (all under soft budgets; still on Default). Optional Room `createFromAsset` load ~1.4s when `catalog.db` present (skipped in CI). **No SQL aggregates needed yet.** Re-enabled 3.3 Drums/Space glance split via `SetlistAnalytics.structureSegments` (Show Detail).

## Phase 3: Transitions

- [x] **3.1 Segue Families.** Replace `CuratedShows.legendaryTransitions` with a data-driven list (see the table in IMPROVEMENT_PLAN §2.2b). Compute era span and frequency from the catalog; hand-write only the notes. Fact-check the notes.
- [x] **3.2 Song "Ins & Outs" panel.** Show the top incoming and outgoing transitions with percentages, filterable by era.
- [x] **3.3 Set-structure flow view** on Show Detail (Set I | pre-Drums | Drums/Space | post-Space | Encore).
  _As built (3.1–3.3, branch `phase-3-transitions-a`):_
  - `data/setlist/SetlistAnalytics.kt`: `SegueFamilies.all` (10 families), `familyStats()`, `songFlow()`, `notation()`/`notationBySet()`. Pure functions, covered by `SetlistAnalyticsTest`.
  - **Facts policy:** family notes describe only the music (meter, feel, structure). Every date, count and "example show" is computed from the catalog ("3 shows in your catalog · 1977–1980"). The old `legendaryTransitions` and the `LegendarySegue` model, which made historical claims, were deleted.
  - **3.2 deviation:** the Song Flow Explorer is a panel on the Segues tab (chips for the top songs), not a per-song page, because there is no song page yet. It has no era filter yet; add one when a song page exists (5.6 cross-linking).
  - **3.3 deviation:** a "Setlist at a glance" card in standard notation (`Scarlet Begonias -> Fire on the Mountain, Estimated Prophet`), one line per set. The pre-Drums / Drums-Space / post-Space split was skipped: it only works once Drums/Space are reliably present (Phase 2 data).
  - The pill and the ribbon below a song now share one color per transition type (`transitionAccent()`).
  - **Checked on the emulator** (Medium_Phone_API_37.0): Segues tab, flow explorer, family → filtered show list (3 Scarlet > Fire shows), pill cycling on Cornell.
- [x] **3.4 Quiz modes.** "What comes next?" (distractors = real exits from song A), "Complete the suite," "Fill the sandwich," "Name that era," "Build Set Two."
- [x] **3.5 Spaced repetition.** A Leitner box per transition pair, stored in Room.
  _As built (3.4–3.5, branch `phase-3-transitions-b`, DB v6→v7):_
  - New **Segue School** mode (`TriviaGameMode.SEGUE_SCHOOL`, 10 questions) on the Trivia tab. Generators live in `data/setlist/TransitionQuiz.kt`: complete-the-chain (from `SegueFamilies`), most-often-next, fill-the-sandwich, and name-that-era. Each question exists only if it has exactly one defensible answer, and its liner note cites the catalog evidence.
  - **Deviation from plan:** "What comes next?" became "which song does X **most often** flow into", with distractors = songs that **never** followed X. The plan's "distractors = real exits" would have made wrong options also correct. It's skipped when the top exits tie.
  - **Deferred:** "Build Set Two" (drag-to-order) needs a reorder UI; revisit with Phase 6 UI work.
  - **3.5:** `data/review/Leitner.kt` (5 boxes; intervals 0/1/3/7/14 days; a miss goes back to box 1). The `review_cards` table (`MIGRATION_6_7`, additive) is keyed by question id, which is stable per card. The deck orders due cards (weakest first), then new cards, then not-due cards. `DeadSetViewModel.recordCardAnswer()` is called per answer in Segue School only.
  - **Checked on the emulator:** an upgrade from a real v6 DB to v7 opened cleanly; Segue School runs; a wrong answer shows the evidence note. A bug found there and fixed: "Brent Mydland Era era" (now guarded by a test).
- [x] **3.6 Transition graph** (chord or force-directed); tapping an edge filters shows.
  _As built (branch `phase-3-transitions-c`):_ a "Transition map" card on the Segues tab (`ui/components/TransitionGraphCard.kt`), built by `SetlistAnalytics.transitionGraph()`. The 14 most-connected songs sit on a circle, with a curved chord per connected transition (width/opacity = count). **Deviation:** you tap a **song** (not an edge) to highlight its links; tapping thin curves on a phone is unreliable, so the song's transitions are listed below as rows, and tapping a row filters the show list. Labels go beside side nodes and above/below top/bottom nodes. Checked on the emulator.

## Phase 4: Tribute band tracking

- [x] **4.1 `bands` table.** Replace the `TributeBandFilter` enum. Seed Terrapin Flyer (starred default), DSO, JRAD, Melvin Seals & JGB, Bob Weir & Wolf Bros, Dead & Company; let the user add bands.
- [x] **4.2 `events` table + cache.** Store each event's source and last-checked time and show them on the card. Refresh with WorkManager about every 12 hours (new dependency).
- [ ] ⏸ **Needs owner:** **4.3 Credentials.** Owner applied for a Ticketmaster key (pending). Bandsintown app ID optional (skipped when unset). Add setlist.fm for past tribute setlists (D3).
- [x] **4.4 Manual add / paste-link import** for local shows (Terrapin Flyer).
- [x] **4.5 Near me.** Sort by distance from the profile home city, with a radius slider, replacing the hard-coded Midwest state set.
  _As built (4.1, 4.2, 4.4, 4.5, branch `phase-4-tribute-a`, DB v7→v8):_
  - **4.1:** `bands` table (`data/local/ConcertEntities.kt`). It's seeded with 6 real band names; Terrapin Flyer, DSO and JRAD are followed (the bands the app queried before). The Tickets tab has a **Bands** dialog to follow/unfollow and add your own (user-added bands can be deleted; built-ins can only be unfollowed). Terrapin Flyer's chip comes first. `TributeBandFilter`, `searchLiveConcerts`, `filterConcertEvents` and `isMidwest` were removed.
  - **4.2:** `events` cache + `ConcertRepository`. `refresh()` runs when the tab opens or the refresh button is tapped, queries only followed bands, and **replaces the cache only if a source answered**, so a failed refresh never wipes good dates. Past dates are dropped. Each card shows "source · checked N min ago · ~N mi". The empty state says honestly which situation applies (no keys/connection, not following anything, filters too narrow, or no dates listed). Periodic background refresh is left to 4.6 (WorkManager).
  - **4.4:** the show editor has a **Band** field with one-tap chips (Grateful Dead + followed bands). A new show counts as attended only if its date has passed; upcoming ones appear under "Upcoming". **Bug fixed:** editing a show used to rebuild it from scratch, wiping trivia, archive id, tags, companions and favorite song, and turning built-in shows into custom (deletable) ones. `buildEditedShow()` now copies the existing show. Paste-link import is not done (needs a parser per site; low value until 4.3 is decided).
  - **4.5:** venue coordinates come from both APIs. The home city is geocoded on device with Android `Geocoder` (no key). Radius chips: any / ≤100 / ≤250 / ≤500 mi, replacing the Midwest toggle. Events without coordinates show only under "Any distance".
  - **Checked on the emulator:** real v7→v8 upgrade; Chicago geocoded; with no keys the honest empty state appears (Bandsintown rejects the placeholder `app_id`, which confirms 4.3 needs the owner).
- [x] **4.6 Notifications.** New-date alerts for followed bands; day-of reminder.
  _As built (branch `phase-4-tribute-d`):_ an **Alerts** chip on the Tickets tab (off by default; on Android 13+ it asks for notification permission first). When on, `ConcertAlertsWorker` (WorkManager, new dependency `work-runtime-ktx` 2.10.0, every ~12 h, needs network) refreshes followed bands. It notifies about dates that weren't cached before (never on the first sync, so turning alerts on doesn't dump every known date as "new") and sends one "Tonight: …" reminder per day for catalog shows dated today. Rules are pure (`data/alerts/ConcertAlertRules.kt`, tested). Prefs: `UserPrefsStore.alertsEnabled` etc. **Checked on the emulator:** permission prompt shown, the job ran ("Worker result SUCCESS"). A real "new date" notification can't be shown until 4.3 provides a working source.
- [x] **4.7 Song chase list** ("heard 112/180 live") and cross-band stats.
  _As built (branch `phase-4-tribute-b`, DB v8→v9):_ a Song Chase card on the My Shows tab (`ui/components/SongChaseCard.kt`, `data/setlist/ChaseProgress.kt`, `chase_songs` table). Chased songs resolve to canonical songs, so "St Stephen" and "Saint Stephen" count once. Each song shows where you first heard it (any band); unheard songs are listed first. Plus a "Shows by band" card.
  - **Bug fixed:** the "Live Songs Seen" tile used `topSongsAttended.size`, which is capped at 15; it now counts distinct songs heard (80 on the seed data).
  - **Bug found on device and fixed:** "+" used to add any typed text as a new song (e.g. "Mississippi Half"). It's now enabled only for a known title (aliases included); otherwise you pick a suggestion or tap an explicit "Add 'X' as a new song" chip.
- [x] **4.8 DSO recreation link.** Match a tribute setlist to the original GD date and show them side by side.
  _As built (branch `phase-4-tribute-e`, DB v9→v10, additive `shows.recreatesShowId`):_ `RecreationMatcher` aligns a tribute setlist with a GD show (LCS over canonical song keys, so skips and extras don't cascade) and scores the share played in order. Tribute show pages offer "Link as a recreation of <date>" when a catalog show matches at least 60% (needs 5+ songs), and once linked show a side-by-side comparison with a match %. Not yet checked on the emulator.
- [x] **4.9 Live setlist capture + next-song predictor** at shows (uses the Phase 3 transition probabilities).
  _As built (branch `phase-4-tribute-c`):_ a "Track it live" card on Show Detail for shows that haven't happened yet (`ui/components/LiveTrackerCard.kt`). Pick the set; it suggests the 3 likeliest next songs from what followed the last song (same set, any transition) across the catalog, or the set's usual openers when empty (`SetlistAnalytics.predictNext`). Tap a guess or type any song (same known-title/explicit-new rule as the chase list). `ShowRepository.appendSong` inserts at the end of the chosen set. A "Predicted N of M" score is kept for the session. Uses all adjacency, not only connected transitions, because "what's next" includes stops.
  - **Bugs fixed while testing on the emulator:** (1) the Setlists header's **Add Show button was squeezed to zero width** on phones, so you couldn't add a show unless the list was empty. The title column now takes `weight(1f)` and the button is a compact icon button. (2) An **upcoming show couldn't be saved without a setlist**; now only past shows require one. (3) Terrapin Flyer is listed first among the editor's band chips.
- [x] **D1 Keep the Ticketmaster key out of the APK.** (`87fa878`) Worker at `tools/proxy/ticketmaster/` (Discovery path only, secret `TICKETMASTER_API_KEY`, ~30/IP/min). App: `TICKETMASTER_PROXY_URL` → proxy; debug may use direct key; release without proxy = Ticketmaster off. Deploy still needs owner Cloudflare account + real key (4.3).
- [x] **D2 Slim the release build.** (`174fed1`) Release `isMinifyEnabled` + resource shrink; Room/BuildConfig keep rules + OkHttp JSSE `-dontwarn`. Replaced Retrofit/Moshi with OkHttp + `LiveConcertJson` (org.json). Dropped retrofit/moshi from version catalog. CI: generate upload keystore + `:app:minifyReleaseWithR8`.
- [ ] **D3 (note, don't build yet) Past tribute setlists from setlist.fm.** Free non-commercial API key; fetch on demand, show attribution, don't bundle or keep long-term copies (its terms). Tours stay with Ticketmaster/Bandsintown (SeatGeek is another option).

## Phase 5: Almanac (trivia + articles)

- [x] **5.1 Per-question answer history.** Stop repeating questions the user has mastered; show accuracy by category.
  _As built (branch `phase-5-almanac-a`):_ every quiz answer, in every mode, now updates the per-question Leitner state in `review_cards` (previously Segue School only). Classic/Blitz/category decks lead with **unseen** questions, then due/weak ones, then mastered-not-due ones (Segue School keeps due-first for review). The Trivia hub shows "Your accuracy by category" (`AnswerHistory.byCategory`). A test enforces that question ids are unique, since they key the history.
- [x] **5.2 Fact-check pass** (`b25ccc1`) `TriviaQuestion.sourceUrl` required for curated deck (`CuratedTriviaQuestions.kt`); UI Source link. Softened liner notes / cleared unverified `historicTrivia`. Fixed Cornell Registry year **2011** (was 2012). Vault-generated questions stay catalog-sourced (null URL).
- [x] **5.3 New question types.** (`16c31bd`) `TriviaFormat` + `TypedTriviaQuestions.kt` (T/F, order-dates as MC permutations, who-sang, venue→city, lyric paraphrase). Vault also emits venue→city. Format chip in UI; 50/50 disabled when <4 options. All typed items sourced; no quoted lyrics.
- [x] **5.4 Article format.** (`4d2119a`) Markdown + front matter in `assets/almanac/`; hand parser (no YAML/MD libs); list/article screens from Trivia hub; four seed articles (Cornell spotlight, Scarlet→Fire story, Wall of Sound era, Terrapin Flyer profile). Links via Compose `LinkAnnotation`.
  _Decision (reversible):_ Almanac entry stays under Trivia until 6.1 tabs; related-show taps open Show Detail (back then lands on Main, not Almanac).
- [x] **5.5 Article sets.** (`dae83da`) DB **v12** nullable `songs.writers`/`debutDate` + `SongStoryFacts` (dead.net–sourced; debut only when cited). `SongStoryComposer` merges catalog play counts/ins-outs with credits. Expanded MD set: Help→Slip→Franklin's, Winterland NYE '78, keyboard lineage, DSO (+ prior four). Importer schema path → `12.json`. CatalogPerfTest uses `applyMigrationPolicy` for asset upgrades.
  _Decision:_ omit debut dates unless a cited page states first live performance (Fire only for now). Slipknot writers cleared to null in R6 pending owner dead.net check.
- [x] **5.6 Cross-linking.** (`2a4307a`) `AlmanacLinkIndex` (song / show id / MM-dd). Setlist titles open Song Stories; trivia “Read more →” via `relatedArticleId`; Today in Dead History Spotlight button. `AlmanacArticle.returnTo` so back from deep links restores Show Detail / Main.
  _Decision:_ only link when an article exists; cyan setlist titles mark linked songs.
- [x] **5.7 Firebase AI decision.** Either use it for drafts that a person fact-checks, or remove `firebase-ai` / App Check dependencies.
  _Decision:_ removed (commented out in 5.7, then fully dropped in A1) `firebase-ai`, App Check, Firebase BoM and google-services. No code used them. Re-add only if Gemini-assisted drafting is wanted later; any drafted facts would still need a human source check (5.2).

## Phase 2b: Review fixes (Claude Code review of PRs #6–#23, 2026-11-21)

CodeRabbit was rate-limited and reviewed only #11, #18 and #23 of these PRs, so Claude Code reviewed `4604ad0..ada1e20`. One step per PR, as usual. **Wait for CodeRabbit to actually post** (a "Review rate limited" check counts as *not reviewed*; comment `@coderabbitai review` once the limit lifts) before merging.

- [x] **R1 Curated seeds vs. bundled catalog.** (`e2b3198`) `CuratedSeedMerger` matches GD seeds to catalog rows by date + venue; merges archive/trivia/tags via `upsertCatalog` only; always inserts Terrapin Flyer; restore can resurrect unmatched GD seeds; startup does not. Untouched duplicate seed-id rows are dropped when a catalog UUID owns the date. Tests: `CuratedSeedMergerTest`, SeedingTest catalog UUID cases.
  _Decision (reversible):_ unmatched GD seeds are not inserted on `checkAndSeedDatabase` (avoids colliding with a future catalog import); `restoreCuratedOfflineCatalog` still inserts them when no date+venue match exists.
- [x] **R2 Catalog for existing installs.** (`a5b044a`) `CatalogAssetImporter` copies bundled `catalog.db`, upserts shows/songs/aliases, inserts performances only for shows with no setlist yet (skips custom), never touches `user_show_data`. Gated on `UserPrefsStore.importedCatalogVersion` / `BUNDLED_CATALOG_VERSION=1`. Wired before seed repair in ViewModel. Tests: `CatalogAssetImporterTest`.
  _Decision (reversible):_ skip performance replace whenever the show already has any setlist rows (covers user edits without a separate edit fingerprint).
- [x] **R3 Catalog must ship in builds.** (`a1c91e7`) `verifyCatalogAsset` fails `assembleRelease` when `app/src/main/assets/catalog.db` is missing/empty. Asset stays gitignored; regenerate via importer. Open decision updated.
  _Decision (reversible):_ do not commit the ~10MB DB or wire importer into every preBuild until the owner asks; release gate is enough for now.
- [x] **R4 Almanac date links ignore the year.** (`34704ca`) `articleForIsoDate` keys on full `yyyy-MM-dd`; `articleForMonthDay` kept for explicit "on this day" UI. Test: 1981-05-08 gets no Cornell link.
- [x] **R5 Proxy rate limit is a no-op.** (`36c73ca`) `TM_RATE_LIMITER` Workers Rate Limiting binding (~30/min/IP); optional `DEADSET_CLIENT_TOKEN` / `X-DeadSet-Client`; Cache API kept as fallback only. README updated. Also set `compatibility_date` to `2024-11-11` (feeds R7).
- [x] **R6 Verify the Slipknot! credit.** (`7b9e21c`) Set `writers = null` (could not re-fetch dead.net from agent environment; sole Kreutzmann was disputed). Almanac MD note updated. Other five credits left as previously sourced URLs — owner should spot-check dead.net when auditing.
  _Decision:_ null over guessing multi-writer string without a live page check.
- [x] **R7 Wrangler compatibility date.** (`adf4d04`) `compatibility_date` set to `2024-11-11` (done with R5). Added `package.json` pinning `wrangler@3.91.0`; README already documents 3.91+.

## Phase 2c: Audit fixes (Claude Code audit of R1–R7, 2026-11-23)

Claude Code audited `72fbcee..939a4fe` (PRs #26–#32), since only R1 got a real CodeRabbit review. One step per PR; each needs a green `test` check before merging (CodeRabbit is advisory; see "Merge rule").

- [x] **F1 Wrangler pin is too old for the rate-limit binding.** (`b008f43`) Pinned `wrangler@4.36.0`; README says 4.36.0+ / `npm ci`; dry-run shows `TM_RATE_LIMITER`. CR finding fixed in `6592a53`.
- [x] **F2 Seed rows with user data stay duplicated.** (`08d096f`) `ShowDao.consolidateDuplicateSeed` moves seed `user_show_data` onto unclaimed catalog id in one transaction, then deletes the seed row; if catalog is already claimed, leave seed and log. Tests: attended seed → catalog id; both claimed → seed kept.
- [x] **F3 Every launch reverts user edits on curated shows.** (`111446f`) `mergeCatalogFields` fills only blank base fields; tags remain a union. Test: edited `tourName` survives `checkAndSeedDatabase`.
- [x] **F4 Proxy client token would break the app.** (`24eb9f3`) App sends `X-DeadSet-Client` on proxy Ticketmaster calls when `DEADSET_CLIENT_TOKEN` is set; blank/sentinel omits the header. `.env.example` + proxy README.
- [x] **F5 Catalog import isn't atomic and reruns on fresh installs.** (`44b62ac`) Import writes in one `withTransaction`; `freshInstallCatalogCallback` stamps `importedCatalogVersion` on createFromAsset so first launch skips re-upsert. Tests: mid-import exception leaves no partial setlists; callback skips merge.

_Checked and fine:_ R3 release gate, R4 full-date almanac links, R7 `compatibility_date` `2024-11-11`.

**Audit of F1–F5 (Claude Code, 2026-11-23):** F1–F4 are correct. Two small fixes:

- [x] **G1 F5's fresh-install stamp probably never fires.** (`25bef79`) Stamp via `createFromAsset(…, PrepackagedDatabaseCallback.onOpenPrepackagedDatabase)`; dropped `onCreate` callback. Test opens DB through `createFromFile(fixture, callback)` (never calls callback by hand).
- [x] **G2 Restore the Slipknot! writer credit (undo R6).** (`2234558`) `writers = "Kreutzmann"`, `debutDate = null`; almanac MD restored. Source: dead.net/song/slipknot (Music By: Bill Kreutzmann, checked 2026-11-23).

**Audit of G1, G2, 6.2 (Claude Code, 2026-11-23):** G1 and G2 are correct. 6.2 keeps behavior identical (compared line by line with the old `DeadSetViewModel`); 167/167 tests pass on `89a2ca7`. One small test fix before 6.3:

- [x] **H1 Fill the 6.2 test gaps.** (`9e759bd`) Robolectric `ShowsViewModelRobolectricTest` covers filterBySegue (set/clear + ToShowsTab), clearSegueFilter, deleteShow (Back + feedback), setEra. Concerts `addBand` uses `withTimeout` + `first { }`; Chase `addChaseSong` waits on `chaseSongs`. Test-only; no production changes.

## Phase 6: Polish & architecture

- [x] **6.1 Navigation-Compose + 5 tabs.** (`2399b69`) Shows · Live · Segues · Almanac · Me. Enabled `navigation-compose`; `NavHost` + `NavCommand` channel; Almanac = Trivia|Articles panes; Me = My Shows|Stats|Profile panes. Detail routes hide the bottom bar; article overlay still preserves quiz state on tab roots.
  _Decision (reversible):_ string routes (no kotlinx.serialization plugin); Almanac/Me use SecondaryTabRow instead of nested NavHosts for panes.
- [x] **6.2 Split `DeadSetViewModel`** into per-feature ViewModels; add a DI container. (`4c64fb5`) `AppContainer` + Shows/Concerts/Chase/Navigation/Trivia/Profile ViewModels; `DeadSetViewModel` facade keeps MainActivity API. Tests per feature VM + `ShowCatalogFilters`.
- [x] **6.3 Break up large screens** (`TriviaScreen`, `UserProfileScreen`, `StatsScreen`). (`8b2cd8d`)
  Extracted `TriviaPanels`/`TriviaModels`, `UserProfileCards`, `StatsCharts`/`StatsMetrics`; screens already used state+lambdas (not the facade). Facade still used by `MainActivity` — no unused forwards to drop. Test: `StatsMetricsTest` for `songFrequencyProgress`.
  _Audit (Claude Code, 2026-11-23):_ safe (line-by-line compare: only change is the `maxCount <= 0` guard), but this was a **file split only**: every function moved unchanged, and the big ones are still 300–450 lines (`TriviaHubContent` 458, `ActiveQuizContent` 446, `UserProfileScreen` 407, `StatsScreen` 376, `TriviaScreen` 322). Owner decision: do the real split as **6.3b**, after 6.7 adds Compose UI tests to catch regressions.
- [x] **6.4 Backup/export** of user data (JSON via the system file picker). (`7309acb`)
  `BackupManager` (org.json) + Profile Me-pane buttons (`CreateDocument`/`OpenDocument`). Tests: round trip, merge, reject malformed/wrong-format/newer-version, skip unknown show ids. No schema change.
  _Notes (Claude Code):_
  - **Export:** `ACTION_CREATE_DOCUMENT` (system picker, no storage permission), default name `deadset-backup-<todayIsoDate()>.json`. Build JSON with org.json (no new library). Top-level `format: "deadset-backup"`, `version: 1`, `exportedAt`, `appVersion`.
  - **Include all user-owned data:** `user_show_data` rows; custom shows (`isCustomShow = 1`) with their `song_performances` (setlists); `chase_songs`; `review_cards`; followed / user-added `bands`; prefs: profile, trivia progress, alerts on/off. **Exclude** catalog rows, `events` (a cache), and internal prefs (`importedCatalogVersion`, tonight-reminder date).
  - **Import:** `ACTION_OPEN_DOCUMENT`, then validate before writing anything (format, version ≤ supported, required fields); reject a bad file with a clear message and change nothing. Show a confirm dialog with counts ("12 attended shows, 3 custom shows, …") before writing. Merge by key (upsert), never delete existing data. Write in one `withTransaction`. User data for a catalog show id that isn't in the catalog is skipped and counted in the result message; don't invent catalog rows.
  - Put the logic in a plain class (e.g. `data/backup/BackupManager`) so it's unit-testable without the UI. Tests: round trip (export → wipe in-memory DB → import → same data); import into a DB that already has data (merge, nothing lost); malformed / wrong-format / newer-version file rejected with no writes; unknown show ids skipped.
  - No schema change expected. If one is needed, it gets a migration plus a `MigrationTest` case.
  - UI: two entries on the Me → Profile pane ("Back up my data", "Restore from backup"), plus a feedback message with the result. Don't change other screens.
  _Audit (Claude Code, 2026-11-23):_ safe to keep: validation before writes, one transaction, upsert without cascade deletes, safe enum parsing; CI green, 176/176 on a fresh run of `603e7f7`. But restore replaces matching local data with the backup's copy (the dialog says "nothing is deleted"), and alerts restored as "on" aren't scheduled. Fix in H2:
- [x] **H2 Restore fixes (6.4 audit).** (`8e4fb60`) Trivia merge (`mergeTriviaProgress`), review-card prefer, catalog-id collision skip, prefs after Room txn, alerts via `onBackupImported` → `concertsVm.setAlertsEnabled`, 5 MB cap, `rememberSaveable` pending JSON, honest confirm dialog. Tests: overlap, trivia merge, collision, `RestoreAlertsWiringTest`.
- [x] **6.5 Share cards, home-screen widget, accessibility pass.** (`bd8cd3d`)
  Share setlist (Show detail) + trivia score (quiz summary) via `FileProvider` bitmaps; setlist credits gdshowsdb/Deadlists. Widget: plain `AppWidgetProvider` (no Glance — lean deps). A11y: share/back/delete 48dp targets, attendance CD, headings on detail/summary. Tests: `TodayInDeadHistoryTest`, `ShareCardTextTest`.
  _Notes (Claude Code):_ (plan: IMPROVEMENT_PLAN.md "Share cards" / "Home-screen widget")
  - **Share cards:** render a setlist card from Show detail and a trivia-score card from the Almanac results screen to a bitmap, write it to `cacheDir` and share through a `FileProvider` with `ACTION_SEND` (no storage permission). Every fact on a card comes from the app's data; credit "Setlist data: gdshowsdb / Deadlists" in small text on setlist cards. "My year in Dead" can wait.
  - **Widget:** one "Today in Dead History" widget (shows played on today's month-day, from the catalog, using `todayIsoDate()`); tap opens the app. Prefer a plain `AppWidgetProvider` + `RemoteViews` refreshed once a day; if you pick Glance instead, note why (new dependency). If no show matches today, say so; don't fill the gap. _Decision:_ AppWidgetProvider (no new dependency).
  - **Accessibility:** content descriptions on icon-only buttons, 48 dp touch targets, headings marked with `semantics { heading() }`, and no information carried by color alone. Check with Android Studio's accessibility scanner where you can and list what you fixed. _Fixed:_ Share/Back/Delete min 48dp; attendance chip CD; detail date + trivia summary headings; widget contentDescription.
  - Tests: unit-test the "today in history" query and the card text builders (pure functions). No schema change expected.
  _Audit of H2 + 6.5 (Claude Code, 2026-11-24):_ both safe to keep; CI green, CodeRabbit summaries only; fresh run of `e40b8df` 194 tests, 0 failures (1 skipped: `CatalogPerfTest` needs the generated `catalog.db`). H2 matches its notes. Fix in H3:
- [x] **H3 Widget, share-card and restore-dialog fixes (H2/6.5 audit).** (`4e66adb`) No schema change.
  - **Widget shows only catalog shows.** `TodayInDeadHistoryWidget` reads `getAllShowsOnce()` (the whole `shows_with_user` view, custom shows included), so a user's tribute gig (e.g. a Terrapin Flyer show) appears as "date · venue" under "Today in Dead History". Add a DAO query that returns only `isCustomShow = 0` rows whose month-day matches (`substr(date, 6, 5) = :monthDay`), ordered by date, and use it; keep `showsOnMonthDay` for tests or drop it.
  - **Widget runs off the main thread.** `onUpdate` uses `runBlocking` on the main thread and loads every show. Use `goAsync()` plus a coroutine on `Dispatchers.IO` (call `finish()` in `finally`), with the SQL query above.
  - **Widget shows today's date, not the date it was placed.** `updatePeriodMillis = 86400000` refreshes 24 h after placement, so it can show yesterday's shows most of the day. Set an inexact `AlarmManager` alarm (`setAndAllowWhileIdle` or plain `set`, no exact-alarm permission) for just after local midnight that broadcasts `APPWIDGET_UPDATE` to the widget's ids and re-arms itself, and also refresh all widgets when the app starts (e.g. from `MainActivity.onCreate` or `Application`). Keep `updatePeriodMillis` as a fallback.
  - **Setlist card credit only on catalog shows.** `buildSetlistShareLines` adds "Setlist data: gdshowsdb / Deadlists" to custom shows too, crediting a user-entered setlist to gdshowsdb. Credit only when `!show.isCustomShow`; custom shows get no data credit (the band line already comes from the user's entry).
  - **Restore dialog: keep the pending backup in the ViewModel, not saved state.** `rememberSaveable` holds the raw JSON (up to 5 MB) in the saved-instance bundle (~1 MB limit), so rotating or leaving the app with the dialog open can crash with `TransactionTooLargeException`. Hold the parsed `BackupDocument` + preview in `ProfileViewModel` (a `StateFlow<PendingRestore?>`), set it after a successful parse, clear it on Restore/Cancel. That also survives rotation.
  - **Minor:**
    - Share cards: wrap long lines to the card width (measure with `Paint.measureText`, break at spaces) instead of clipping; delete old files in `cacheDir/share_cards` before writing a new one.
    - Backup read: stop reading once more than `BACKUP_MAX_BYTES` have been read (bounded loop), so a huge file never loads fully into memory.
    - Restore result: count review cards actually taken from the backup (not ones where the local copy was kept), and say "kept N newer cards on this phone" when N > 0.
  - **Tests:** the DAO query returns catalog shows for the month-day and excludes custom shows (Robolectric/in-memory Room); `buildSetlistShareLines` has the credit for a catalog show and not for a custom show; line wrapping keeps every word (pure function); the bounded read rejects input one byte over the limit; restore feedback counts kept vs restored cards; `ProfileViewModel` pending-restore state is set on parse and cleared on confirm/cancel.
- [ ] **6.6 Rename namespace and applicationId.** Same as A5 (owner IDs needed). `.idea/` goes into `.gitignore` in A2.
- [x] **6.7 Test coverage:** ViewModel and filter tests, MockWebServer for the APIs, Compose UI tests for the main flows. (`eab4e3b`, CR fix `b0308c5`)
  _As built:_
  - **MockWebServer** (test-only `okhttp-mockwebserver`): `LiveConcertApiClientMockWebServerTest` — Bandsintown + Ticketmaster proxy success/empty/HTTP error/malformed. Optional constructor base-URL overrides on `LiveConcertApiClient` (defaults unchanged). **setlist.fm client not built yet (D3)** — note only.
  - **Compose UI tests:** superseded by **H4** real-screen mounts (stand-ins deleted). MockWebServer + a11y from 6.7 remain.
  - **Accessibility (finish 6.5 pass):** headings on Shows / Live / Segues / Trivia / Profile / Stats titles; 48 dp min targets on add-show, refresh, trivia back, show-card map/calendar.
  - No production behavior changes beyond a11y sizing/headings + injectable concert base URLs for tests (H4 later extracted restore dialog + quiz explanation placement).
  _Audit (Claude Code, 2026-11-24):_ MockWebServer + a11y good; stand-in Compose tests and flaky restore-confirm fixed in **H4**.
- [x] **H4 Real-screen Compose UI tests (6.7 audit).** (`1fc6427`)
  _As built:_
  - Stand-in Compose tests deleted; all mounts are real screens/panels (`UserProfileScreen`, `ShowDetailScreen`, `ShowsListScreen`, `LiveConcertsScreen`, `TriviaHubContent`, `TriviaScreen`, `StatsScreen`, `RestoreConfirmDialog`).
  - Helpers: `pauseInfiniteAnimations` / `advanceUi` / `scrollListToTag` / `clickTag`. List tags: `user_profile_list`, `trivia_hub_list`, `stats_list`.
  - `RestoreConfirmDialog` extracted from `MainActivity` (same wording); dialog tests assert replace-copy + counts + callbacks. Flaky VM confirm uses `confirmRestoreAwait` in `ProfileViewModelTest`.
  - Quiz explanation + Next moved out of `ActiveQuizContent`'s `LazyColumn` (virtualization hid them under Robolectric); options use `Surface(onClick=…)`. Full suite `--rerun-tasks` ×3 green locally.
  _Audit (Claude Code, 2026-11-24):_ tests now mount real screens and the dialog extraction is faithful. **But** the quiz-layout change is a production behavior change the step ruled out: explanation + Next are pinned below the list with no scroll, so a long liner note, large font or short screen can push Next off-screen and strand the quiz; the reveal animation was dropped and list bottom padding went 88→16 dp. CodeRabbit posted this as **Major** 6 s before merge and it was not fixed (merge-rule breach). Its Minor finding is also valid: no test calls `confirmPendingRestore()` any more. A UTF-8 BOM was added to `TriviaPanels.kt`. Fixed in **H5**.
- [x] **6.3b Real split of the large composables** (`b7bf859`). No UI or behavior changes; H4 Compose tests pass unchanged.
  _Line counts (entrypoint functions):_
  | Entrypoint | Before | After |
  |---|---:|---:|
  | TriviaHubContent | 458 | 76 |
  | ActiveQuizContent | 457 | 98 |
  | UserProfileScreen | 461 | 86 |
  | StatsScreen | 380 | 98 |
  | TriviaScreen | 322 | 144 |
  _Extracted into_ TriviaPanels / UserProfileCards / StatsCharts section composables (rank/filters/badges, quiz status/question/lifelines/options/explanation, profile list/top bar/empty/actions, stats top bar/era/song/openers cards).
  _Audit (Claude Code, 2026-11-24):_ behavior-preserving. Normalized line compare of all six files before/after leaves only moved parameters and hoisted-state callbacks; quiz answer/lifeline/finish logic matches the old code step for step; no test files touched. Still over 150 lines but outside 6.3b's five targets (pre-existing, informational only): `EraSongFrequencyBarChartCard` 273, `QuizSummaryContent` 260, `VisualAttendanceCounterSummaryCard` 241, `EraFrequencyVerticalBarChart` 196, `BackstageLaminateCard` 165. Fresh run of `7ea8ecb` ×3: 223 tests, 1 skipped (`catalog.db`); runs 1–2 green, run 3 failed `ConcertsViewModelTest` "starts with alerts disabled…" (`Dispatchers.Main is used concurrently with setting it` in `tearDown`'s `resetMain`): a pre-existing flake, fixed in **H5**.
- [ ] **H5 Audit fixes for H4/6.3b.**
  1. **Quiz Next always reachable.** Put the answer feedback (`TriviaQuizExplanationPanel`: explanation, Source / Read more / Inspect Show links, Next button) back **inside** `ActiveQuizContent`'s `LazyColumn` as the last item, wrapped in `AnimatedVisibility(visible = selectedOptionIndex != null)` as before H4. Drop the outer `Column` + `weight(1f)` wrapper, keep the `active_quiz_container` tag on the `LazyColumn`, and restore the original `bottom = 88.dp` content padding. Keep `Surface(onClick=…)` for options only if it looks and behaves the same; otherwise revert to `clickable`. After answering, the screen should scroll the feedback into view (e.g. `LazyListState.animateScrollToItem` to the last item when `selectedOptionIndex` turns non-null) so the user sees it without hunting.
  2. **Tests reach Next by scrolling, not by layout changes.** Update `TriviaComposeTest` to use `scrollListToTag("active_quiz_container", "trivia_next_question_btn")` (or `performScrollTo`) before clicking Next. Add one test with a question whose `linerNoteFact` is very long (several hundred words) that answers, scrolls, clicks Next and lands on the next question or the summary. Never change production layout to make a test pass; if a node can't be reached, scroll to it.
  3. **Cover the real Restore path.** In `ProfileViewModelTest`, call `vm.confirmPendingRestore()` (the Restore button's path) and wait for the import to finish before tearDown (e.g. `advanceUntilIdle` with a test dispatcher, or wait on the feedback message), then assert pending is null and the feedback message is set. Keep a separate `confirmRestoreAwait` test only if it adds coverage.
  4. **Fix the `ConcertsViewModelTest` flake.** tearDown must stop the ViewModel's coroutines before `Dispatchers.resetMain()` and before closing the DB (e.g. `vm.viewModelScope.cancel()` / clear the VM, then join or wait), or switch the test to `StandardTestDispatcher` + `runTest`. Check every other test that does `setMain` + `resetMain` around a ViewModel for the same pattern and fix it the same way.
  5. **Nits:** remove the UTF-8 BOM from `TriviaPanels.kt` (check `DeadTriviaSeed.kt` too); move the `RestoreConfirmDialog` import in `MainActivity` into sorted order.
  - **Done when:** the quiz shows the same as before H4 (feedback card animates in inside the list) and Next is reachable with a long note; no test edits production layout; full suite `./gradlew --offline :app:testDebugUnitTest --rerun` passes **5 times in a row**; any CodeRabbit findings posted before merge are fixed.
  - _Note (2026-11-28):_ RB1 below touched the top of `TriviaHubContent` in `TriviaPanels.kt` (question generation moved to `produceState` on `Dispatchers.Default`). Cut H5 from `main` after RB1 merges; keep that off-main-thread loading.
- [x] **RB1 Release blockers from the pre-release emulator audit (Claude Code, 2026-11-28).** (`915da3d`)
  - **Almanac ANR:** opening the Almanac tab froze the app (ANR, minutes at full CPU) on the real catalog. `TransitionQuiz.mostOftenNext` called `SetlistAnalytics.songFlow` once per song, rescanning every setlist each time (7.4 s on a desktop JVM), during composition. Added `SetlistAnalytics.songFlows` (one pass, same results; tested against `songFlow` for every song): all segue questions now take 276 ms on the real catalog. `TriviaHubContent` generates questions with `produceState` on `Dispatchers.Default` (curated questions show first). Starting a quiz still builds its deck on tap (90–250 ms on desktop for any mode); move that off the main thread later if it hitches on phones.
  - **Invented tape source:** the cassette card showed "BETTY BOARD SBD" for every show with blank `tapeQuality`; now it shows nothing.
  - **Blank tour names:** catalog shows have no `tourName`, so trivia read "during the ." / "()" and the city line ended in a stray "•". Text now skips blank tour names. The Live empty state now names the "Shows" tab.
  - **Tests:** `CatalogPerfTest` budgets `TransitionQuiz.questions` (synthetic < 600 ms; the old code took ~1 s there) and vault questions, plus real-catalog budgets when `catalog.db` is present. Full suite 224 tests ×3 green; verified on the emulator (Almanac opens in ~2 s, quiz and show detail OK).

---

## Handoff log

_Newest first. Keep entries short: what changed, what's half-done, next action._

### 2026-11-28 · Claude Code (pre-release audit, RB1)
- Built the debug APK from `main` and ran it on the emulator. Shows, Live, Segues, Me and show detail worked; Almanac hung (ANR). Fixed in **RB1** (`915da3d`) with the invented tape-source fallback and blank-tour-name text. A debug APK of this build is good for the owner's personal test install. Note: app ID is still the placeholder (A5); back up before switching IDs.
- Next: H5 (cut from `main` after RB1), then HARD STOP for audit.

### 2026-11-24 · Claude Code (audit of H4, 6.3b)
- CI green on #58 and #59. 6.3b is a clean, behavior-preserving split. H4's real-screen tests are good, but H4 pinned the quiz feedback + Next outside the scrolling list (Next can be unreachable) and merged 6 s after CodeRabbit posted that as Major. `confirmPendingRestore()` lost its test. Fresh ×3 run of `7ea8ecb`: 223 tests, 1 skipped; one run hit a pre-existing `ConcertsViewModelTest` Main-dispatcher flake. Added **H5**; next action: H5, then HARD STOP for audit.

### 2026-11-24 · Cursor (H4 + 6.3b — audit pause)
- H4 merged (#58, `1fc6427` → `9e74771`). 6.3b: split five large composables under ~150 lines (see table under 6.3b); H4 Compose tests green unchanged.
- **HARD STOP after 6.3b:** do not start 6.6 / A5 / C4 / keys / CF. Owner + Claude Code audit next.

### 2026-11-24 · Cursor (H4 real-screen Compose tests)
- H4 on `phase-6-h4-real-compose-tests`: real-screen Compose UI tests; `RestoreConfirmDialog` extract; quiz explanation outside LazyColumn; flaky restore await fix. Local full suite ×3 green.
- **Next:** 6.3b real composable split, then **HARD STOP after 6.3b** for audit.

### 2026-11-24 · Claude Code (audit of H3, 6.7)
- H3 good. 6.7: MockWebServer + a11y good; most "Compose tests" test stand-in UI built in the test, not the real screens; full-screen mounts do work with a paused clock (verified on `UserProfileScreen`); `RestoreDialogComposeTest` confirm case is flaky (DB closed before the import finishes). Fresh run of `febed47`: 217 tests, 1 flaky failure, 1 skipped (`catalog.db`). Added **H4** after 6.7. Audit pause lifted.
- **Next (Cursor):** H4 → 6.3b, then **hard stop after 6.3b** for the next audit.

### 2026-11-24 · Cursor (H3 + 6.7 — audit pause)
- H3 merged (#54, feature `4e66adb`, merge `e64a96f`). 6.7 merged (#55, feature `eab4e3b` + CR `b0308c5`, merge `3fdc5dd`): MockWebServer concerts; Compose panel/isolated UI tests (`mainClock.autoAdvance = false`); a11y headings/48dp. Full-screen bear-anim screens avoided under Robolectric.
- **HARD STOP after 6.7:** do not start 6.3b / 6.6 / A5 / keys / CF. Owner + Claude Code audit next.

### 2026-11-24 · Cursor (H3 — widget/share/restore)
- H3 on `phase-6-h3-widget-share-restore`: catalog-only widget DAO + `goAsync`/IO, midnight `AlarmManager` + app-start refresh; setlist credit only on catalog shows; wrap share lines; clear `share_cards` cache; bounded backup read; pending restore in `ProfileViewModel`; review-card kept/restored feedback.
- **Next:** 6.7 (Compose UI tests + MockWebServer + finish a11y), then **HARD STOP after 6.7** for audit. Do not start 6.3b / 6.6 / A5 / keys.

### 2026-11-24 · Claude Code (audit of H2, 6.5)
- H2 and 6.5 safe to keep (fresh run of `e40b8df`: 194 tests, 0 failures, 1 skipped for the missing `catalog.db`; CI green; CodeRabbit summaries only). Widget includes custom/tribute shows and blocks the main thread; restore dialog's `rememberSaveable` JSON can exceed the saved-state limit; setlist credit appears on custom shows. Added **H3** after 6.5 and notes under 6.7. Audit pause lifted.
- **Next (Cursor):** H3 → 6.7, then **hard stop after 6.7** for the next audit.

### 2026-11-23 · Cursor (H2 + 6.5 — audit pause)
- H2 merged (#51, `8e4fb60`): trivia/card merge, catalog collision skip, alerts wiring, 5 MB cap.
- 6.5 pending: share cards + Today-in-Dead-History widget + a11y (`bd8cd3d`).
- **HARD STOP after 6.5:** do not start 6.6 / 6.7 / 6.3b. Owner + Claude Code audit next.

### 2026-11-23 · Claude Code (audit of 6.4)
- 6.4 is safe to keep (176/176 on `603e7f7`, CI green, no CodeRabbit findings). Restore overwrites matching local data (trivia progress wholesale) despite the "nothing is deleted" dialog, and restored alerts aren't scheduled. Added **H2** under 6.4 and notes under 6.5. Audit pause lifted.
- **Next (Cursor):** H2 → 6.5, then **hard stop after 6.5** for the next audit.

### 2026-11-23 · Cursor (6.4 backup/export — audit pause)
- PR pending: `BackupManager` + Me→Profile Back up / Restore (`7309acb`).
- **HARD STOP:** do not start 6.5. Owner + Claude Code audit next (user-data path).

### 2026-11-23 · Claude Code (audit of H1, 6.3)
- PRs #46–#47 merged on green `test`; CodeRabbit's 2 findings on #46 were fixed before merge. Fresh local run: 172/172 pass on `a464802`.
- H1 good. 6.3 is safe but only moved functions between files; owner deferred the real split to **6.3b** (after 6.7). Added implementation notes under 6.4. Audit pause lifted.
- **Next (Cursor):** 6.4, then **hard stop after 6.4** for the next audit.

### 2026-11-23 · Cursor (H1 + 6.3 — audit pause)
- H1 #46 merged (`9e759bd` feature; CR findings fixed with ViewModelStore.clear + nonmatching show).
- 6.3: split Trivia/Profile/Stats into panels/cards/charts files (`8b2cd8d`); screens stay state+lambda; `StatsMetricsTest` added.
- **HARD STOP:** do not start 6.4. Owner + Claude Code audit next.

### 2026-11-23 · Cursor (H1 ShowsViewModel tests)
- Merged #46: `ShowsViewModelRobolectricTest` + deterministic Concerts/Chase waits (`9e759bd`).

### 2026-11-23 · Claude Code (audit of G1, G2, 6.2)
- PRs #42–#44 merged on green `test`; CodeRabbit posted no findings. Fresh local run: 167/167 pass on `89a2ca7`.
- G1, G2 correct; 6.2 behavior identical to the old ViewModel. Added **H1** (ShowsViewModel tests, deterministic Concerts test) and an audit note under 6.3 (screens take feature VMs, not the facade). Audit pause lifted.
- **Next (Cursor):** H1 → 6.3, then **hard stop after 6.3** for the next audit.

### 2026-11-23 · Cursor (6.2 ViewModel split — audit pause)
- PR pending: `AppContainer` + feature ViewModels (`4c64fb5`); facade keeps MainActivity unchanged.
- **HARD STOP:** do not start 6.3. Owner + Claude Code audit next.

### 2026-11-23 · Cursor (G2 Slipknot credit)
- PR #43 merged (`2234558` / merge `fd39bae`): restore Slipknot! `writers = "Kreutzmann"`; almanac MD matches dead.net.
- **Next:** 6.2 ViewModel split, then hard stop for audit.

### 2026-11-23 · Cursor (G1 PrepackagedDatabaseCallback)
- PR #42 merged (`25bef79` / merge `6a56721`): stamp via `onOpenPrepackagedDatabase`; test via `createFromFile`.
- **Next:** G2 → 6.2, then hard stop for audit.

### 2026-11-23 · Claude Code (audit of F1–F5)
- F1–F4 correct; added **G1** (F5 fresh-install stamp uses the wrong Room hook) and **G2** (dead.net confirms Kreutzmann for Slipknot!; undo R6). Audit pause lifted.
- **Next (Cursor):** G1 → G2 → 6.2, then **hard stop after 6.2** for the next audit.

### 2026-11-23 · Cursor (F5 done — audit pause)
- PR #39 merged (`44b62ac` / merge `5c8b5a4`): atomic catalog import + createFromAsset import gate. Phase 2c F1–F5 complete.
- **HARD STOP:** do not start 6.2 / A5 / C4 / keys / CF deploy. Owner + Claude Code audit next.

### 2026-11-23 · Cursor (F4 X-DeadSet-Client)
- PR #38 merged (`24eb9f3` / merge `9094c37`): proxy Ticketmaster calls send `X-DeadSet-Client` when `DEADSET_CLIENT_TOKEN` is set.
- **Next:** F5 (atomic import + createFromAsset imported gate), then hard stop for owner audit.

### 2026-11-23 · Cursor (F3 curated blank-only merge)
- Branch `phase-2c-f3-curated-blank-only`: seed enrichment no longer overwrites non-blank catalog fields.
- **Next:** F4 → F5, then hard stop for owner audit.

### 2026-11-23 · Cursor (F2 seed user migrate)
- Branch `phase-2c-f2-seed-user-migrate`: consolidate claimed seed user data onto catalog UUID; never overwrite claimed catalog data.
- **Next:** F3 → F5, then hard stop for owner audit.

### 2026-11-23 · Cursor (F1 Wrangler 4.36)
- PR #34 merged: `wrangler@4.36.0` + lockfile; README `npm ci`; dry-run confirmed `TM_RATE_LIMITER`.
- **Next:** F2 → F5, then hard stop for owner audit.

### 2026-11-23 · Claude Code (CodeRabbit now advisory)
- Owner decision: CodeRabbit no longer gates merges; the green `test` check does. Claude Code audits F1–F5 together before 6.2.
- **Next (Cursor):** merge PR #34 (F1, tests green), then F2 → F5, then stop for the audit.

### 2026-11-23 · Claude Code (audit of Phase 2b, R1–R7)
- Audited PRs #26–#32. Added **Phase 2c F1–F5**; the audit pause is lifted, and the next step is F1.
- Process: R2–R7 merged with no CodeRabbit review and #29 merged on a red `test` check. See the merge rule under "Next up".
- **Next:** F1 (Wrangler ≥ 4.36), then F2–F5, then **stop for owner audit** before 6.2.

### 2026-11-23 · Cursor (R7 + audit pause)
- Branch `phase-2b-r7-wrangler-compat`: pin `wrangler@3.91.0` in proxy `package.json`; compat date already `2024-11-11` from R5.
- **AUDIT PAUSE:** Phase 2b R1–R7 done. Do **not** start 6.2 or later until the owner returns with project-audit results. Autonomous loop resumes on their say-so.
- **Next would-be:** 6.2 ViewModel split — **not started**.

### 2026-11-23 · Cursor (R6 Slipknot writers)
- Branch `phase-2b-r6-slipknot-credit`: Slipknot `writers = null`; almanac MD notes owner re-check.
- **Decision:** null rather than invent multi-writer credit without fetching dead.net.
- **Next:** R7, then **hard stop for owner project audit**.

### 2026-11-23 · Cursor (R5 proxy rate limit)
- Branch `phase-2b-r5-proxy-ratelimit`: Rate Limiting binding + optional client token; README; compat date → 2024-11-11.
- **Decision:** optional `DEADSET_CLIENT_TOKEN` (unset = open for local); Cache API fallback only if binding missing.
- **Next:** R6 → R7, then **hard stop for owner project audit**.

### 2026-11-23 · Cursor (R4 Almanac full-date links)
- Branch `phase-2b-r4-almanac-full-date`: `AlmanacLinkIndex` full ISO date map; month-day only via `articleForMonthDay`.
- **Next:** R5–R7, then **hard stop for owner project audit**.

### 2026-11-23 · Cursor (R3 catalog release gate)
- Branch `phase-2b-r3-catalog-asset-check`: `verifyCatalogAsset` on `assembleRelease`; catalog.db stays gitignored.
- **Decision:** no binary in git / no preBuild importer yet; release assemble fails closed.
- **Next:** R4–R7, then **hard stop for owner project audit**.

### 2026-11-23 · Cursor (R2 catalog upgrade import)
- Branch `phase-2b-r2-catalog-upgrade-import`: `CatalogAssetImporter` + prefs version gate; ViewModel runs import before R1 seed merge.
- **Decision:** never replace performances when the show already has setlist rows; bump `BUNDLED_CATALOG_VERSION` when shipping a new asset.
- **Next:** R3–R7, then **hard stop for owner project audit** (no 6.2). C4 deferred. Skip A5 / keys.

### 2026-11-23 · Cursor (R1 seed↔catalog merge)
- Branch `phase-2b-r1-seed-catalog-merge`: `CuratedSeedMerger` + `ShowRepository.applyCuratedSeeds`; setlist repair targets catalog ids; Terrapin Flyer always seeded; user_show_data untouched.
- **Decision:** startup does not resurrect unmatched GD seed ids; restore does when no catalog match.
- **Next:** R2 (catalog import for existing installs), then R3–R7 before 6.2. C4 deferred. Skip A5 / keys until owner.

### 2026-11-21 · Cursor (6.1 Navigation-Compose tabs)
- Branch `phase-6-61-nav-compose`: 5-tab NavHost; Almanac/Me panes; NavCommand from ViewModel; removed ScreenState.
- **Decision:** string routes; SecondaryTabRow for Almanac/Me panes; keep almanac overlay for quiz.
- **Next:** R1 (seeds vs catalog), then R2–R7 before 6.2. C4 deferred. Skip A5 / keys until owner. Don't merge while CodeRabbit is only "rate limited" without a real review when possible.

### 2026-11-21 · Claude Code (review of unreviewed PRs #6–#23)
- CodeRabbit reviewed only 3 of the 18 merged PRs (rate limit). Claude Code reviewed the range and added **Phase 2b, R1–R7**. No code changed.
- **Next (Cursor):** finish 6.1 / PR #24, then R1 before 6.2. Don't merge while CodeRabbit shows "Review rate limited".

### 2026-11-21 · Cursor (5.6 Almanac cross-linking)
- Branch `phase-5-56-cross-linking`: AlmanacLinkIndex; setlist/trivia/Today History deep links; article returnTo stack.
- **Next:** 6.1 Navigation-Compose tabs. C4 deferred. Skip A5 / keys until owner.

### 2026-11-21 · Cursor (5.5 Almanac article sets)
- Branch `phase-5-55-article-sets`: v12 writers/debutDate; SongStoryFacts + Composer; more articles; CatalogPerf migration fix.
- **Decision:** debutDate only when cited (Fire 1977-03-18); writers from dead.net Music/Lyrics By.
- **Next:** 5.6 cross-linking. C4 deferred. Skip A5 / keys until owner. Rebuild local `catalog.db` with `12.json` when convenient (asset still migrates 11→12 on open).

### 2026-11-21 · Cursor (5.4 Almanac Markdown)
- Branch `phase-5-54-almanac-markdown`: `AlmanacMarkdown`/`AlmanacRepository`, assets under `assets/almanac/`, list+article UI, ScreenState, Trivia hub card.
- **Decision:** lean hand front-matter parser; no Markdown library. Seed articles cite LOC / dead.net / Archive / band sites only.
- **Next:** 5.5 expand article sets (data-driven Song Stories + more spotlights). C4 deferred. Skip A5 / keys until owner.

### 2026-11-21 · Cursor (5.3 trivia formats)
- Branch `phase-5-53-trivia-types`: TriviaFormat + typed curated deck; vault venue→city; UI chip; 50/50 guard.
- **Decision (reversible):** order-the-dates = multiple-choice of chronological permutations (no drag-reorder UI yet).
- **Next:** 5.4 Almanac Markdown articles. C4 deferred. Skip A5 / keys until owner.

### 2026-11-21 · Cursor (5.2 trivia sources)
- Branch `phase-5-52-trivia-sources`: curated `sourceUrl`s; historicTrivia scrub; LOC year fix.
- **Decision:** blank uncertain historicTrivia rather than invent; curated must have sourceUrl (test-enforced).
- **Next:** 5.3 question types. C4 deferred. D1 deploy owner-blocked.

### 2026-11-21 · Cursor (D2 R8 + drop Retrofit/Moshi)
- Branch `phase-4-d2-slim-release`: OkHttp/`LiveConcertJson`; release minify+shrink; CI minifyReleaseWithR8.
- **Decision:** keep `shrinkResources` on with minify; OkHttp optional JSSE via `-dontwarn` (not bundled).
- **Next:** 5.2 trivia fact-check + sourceUrl. C4 deferred. D1 deploy still owner-blocked.

### 2026-11-21 · Cursor (D1 Ticketmaster proxy source)
- Branch `phase-4-d1-ticketmaster-proxy`: Worker under `tools/proxy/ticketmaster/`; app `TicketmasterAccess` (proxy > debug key > off).
- **Blocked for live use:** owner Cloudflare deploy + Ticketmaster API key (4.3).
- **Next:** D2 release slim; C4 still deferred. Skip A5 until owner answers.

### 2026-11-21 · Cursor (2.4 corpus perf + Drums/Space glance)
- Branch `phase-2-24-perf-check`: `CatalogPerfTest` budgets; `structureSegments` restores Set II pre-Drums / Drums/Space / post-Space on Show Detail.
- **Decision:** keep in-memory analytics (familyStats hottest ~0.4s); defer SQL aggregates until measured regression.
- **Next:** D1 Ticketmaster Worker under `tools/proxy/` (app flag; deploy = owner CF). C4 still deferred.

### 2026-11-21 · Cursor (C7 About / credits)
- Branch `phase-2-c7-about-credits`: `CatalogCredits` + `AboutCreditsScreen` from Profile; MIT license text for gdshowsdb; Deadlists + Archive.org credited. Relisten not credited (feature unused until C4).
- **Decision (reversible):** About lives under Profile via `ScreenState`, not a new bottom-nav tab.
- **Next:** 2.4 perf check; then D1 / Phase 5. C4 still deferred. Skip A5 / API keys until owner answers.

### 2026-11-21 · Cursor (C6 catalog tests + DAO segue)
- Branch `phase-2-c6-catalog-tests`: adjacent-song DAO query + SegueDaoTest; CatalogIntegrityTest vs built corpus.
- **Next:** C7 About/credits. C4 still deferred.

### 2026-11-21 · Cursor (C5 user_show_data + catalog builder)
- Branch `phase-2-c5-user-show-data`: DB v11 — user fields → `user_show_data`; `shows_with_user` view keeps UI `ShowEntity`. MigrationTest 10→11. Importer `--build-catalog` → local `app/src/main/assets/catalog.db` (gitignored).
- **Decisions:** catalog.db not committed (~10MB); createFromAsset optional; catalog upsert never touches user table.
- **Next:** C6 tests + DAO segue query; then C7 credits. C4 still deferred.

### 2026-11-21 · Cursor (C1–C3 merged; pause before C5)
- Merged PR #9 C1 (`d7d1543`), #10 C2 (`6756615`), #11 C3 (`76ac69a` + CSV formula fix `465ee0b`). CodeRabbit findings on #11 fixed; rate-limited on #9/#10 (skipped, CI green).
- Importer corpus verified: 2358 / 39774 / 16577 / 282 empty. Normalize: 399 unmatched keys outside seed catalog.
- **Decisions:** set-type last-of-3+=ENCORE; defer optional C4 Relisten until after C5; do not prune remote `phase-*` without owner OK.
- **Next agent:** C5 on `phase-2-c5-user-show-data` — first migration 10→11 extracting `user_show_data` (~18 Kotlin files touch `isAttended`/`userRating`/…), then asset `catalog.db` builder from cache + Room schema. Skip C4 for now.

### 2026-11-21 · Cursor (C3 normalize)
- Branch `phase-2-c3-normalize`: `GdshowsNormalizer` + `--normalize` → `out/unmatched.csv`. No alias auto-insert.
- Top unmatched are missing catalog songs (Me And My Uncle, Jack Straw…), not spelling collisions. Alias pass deferred until owner wants seed-catalog expansion.
- **Next:** C5 (user columns out of `shows` + asset DB); C4 deferred.

### 2026-11-21 · Cursor (C2 fetch + cache)
- Branch `phase-2-c2-fetch-cache`: `GdshowsFetcher` + `--fetch`; provenance at `tools/importer/provenance.json` (sha `2ccd86c1…`). Cache gitignored.
- Full-corpus parse matches external-review counts. Fixed same-day show keys (`/N` suffix) in the YAML parser.
- **Next:** C3 normalize → `out/unmatched.csv` (aliases still hand-added).

### 2026-11-21 · Cursor (C1 :shared + importer)
- Branch `phase-2-c1-importer-shared`: moved song normalization into `:shared`; added `tools:importer` with hand YAML parser + Cornell/empty-setlist/document-marker tests; app seed-title check stays in `:app`.
- Tests: `:shared:test`, `:tools:importer:test`, `:app:testDebugUnitTest` green. Smoke-parsed cached `1977.yaml`.
- **Decision (reversible):** 3+ sets → last `ENCORE` (see Open decisions).
- **Next:** C2 fetch+cache on `phase-2-c2-fetch-cache` from updated `main`.

### 2026-11-21 · Cursor (A1–A3 done; pause before C1)
- Merged PR #5 (`4604ad0` + CR fixes `f2812e0`), A1 PR #6 (`d9a971a`), A2 PR #7, A3 PR #8 (`06ebe67`/`d0547b8`, CI green).
- **Decisions made for owner review:** deferred CR heavy lifts (multi-band events, refresh race, cross-source IDs, graph a11y); Bandsintown skipped when unset; exact invented-review fingerprint.
- Local branch `phase-2-c1-importer-shared` was cut but not started. **Next agent:** implement C1 from `main`. Ask owner for A5 IDs / 4.3 keys when needed.
- Remote prune of old stacked phase-* branches still needs owner OK (sandbox blocked bulk delete).

### 2026-11-21 · Cursor (A2 AI Studio cleanup)
- PR #5 merged (`4604ad0`). A1 merged as PR #6 (`e8ef86c` / `d9a971a`). A2 on `phase-1b-a2-ai-studio-cleanup`: removed tracked `.aistudio/` + `public/` + `metadata.json`, gitignored them. README already present.
- Remote delete of old stacked phase branches was blocked by sandbox; owner can prune when ready.
- **Next:** merge A2 (PR #7), then A3 CI.

### 2026-11-21 · Cursor (PR #5 merged; A1)
- Merged PR #5 → `main` (`4604ad0`) after CodeRabbit review + `f2812e0` fixes. Deferred heavy lifts noted on the PR.
- **A1** (`d9a971a`, PR #6): dropped logging-interceptor, Firebase BoM/libs, google-services. Tests + assembleDebug pass.

### 2026-11-21 · Cursor (PR #5 CodeRabbit fixes)
- Addressed clear CodeRabbit findings on PR #5 (`phase-5-coderabbit-fixes`): exact invented-review fingerprint, setlist/review mutexes, chase card when attendance empty, live-tracker set-scoped predictions + SET_3, same-set analytics, chain distractor exclusions, tonight-reminder only when notify posts, home-city stale-lookup guard, ISO date validation, followed-band alert query, Bandsintown skipped when unset (no placeholder), MigrationTest 6→10 seeded cases, README/AGENTS docs.
- **Deferred (heavy lift / later):** multi-band event identity, refresh race coordination, cross-source concert dedupe, graph keyboard a11y (Phase 6). Noted for owner in PR reply.
- Unit tests pass. **Next:** push onto PR #5, wait for CodeRabbit re-check, merge, then A1.

### 2026-11-21 · Claude Code (external review triage + handoff to Cursor)
- Owner had another AI review the project; each suggestion was checked against the code and the sources. **Accepted** into the plan: A1, A2, A3, A5 (Phase 1b), C1–C7 (Phase 2, gdshowsdb), D1, D2 (Phase 4), D3 and D4 as notes. **Already done:** A4 (seed reset on the working line), B1 (Phase 1 steps 1.6/1.7; the DAO segue query is folded into C6). **Adjusted:** C1 shares `songKey`/`SongResolver` through a `:shared` module instead of copying them; C5 must first move user columns out of `shows` and build the asset DB from Room's exported schema so `createFromAsset` validates. **Rejected sources:** gratefulstats.com (terms forbid scraping), jerrybase.com / gdsets.com (no license). gdshowsdb's MIT license was verified directly.
- Merged `main` (PR #4 fixes) into `phase-5-seed-reset` (`aae31a4`); 97/97 tests pass. Docs rewritten for Cursor: `AGENTS.md` (workflow + ground rules), new `README.md`, this file.
- **Not checked on the emulator yet:** 4.8 recreation link, seed reset on an existing install.
- **Next action (Cursor):** PR #5 (`phase-5-seed-reset` → `main`) is open; wait for CodeRabbit, fix findings, merge. Then A1.

### 2026-11-21 · Claude Code (Phases 3–4, autonomous run)
- **Branch stack** (each builds on the last; open PRs in order, each after the previous merges): PR #4 `phase-1-step-1.6-single-setlist` (awaiting CodeRabbit; it was rate-limited) → `phase-3-transitions-a` (3.1–3.3) → `-b` (3.4–3.5) → `-c` (3.6) → `phase-4-tribute-a` (4.1/4.2/4.4/4.5) → `-b` (4.7) → `-c` (4.9) → `-d` (4.6). Plan: one PR for all of Phase 3 (from `-c`) and one for Phase 4 (from `-d`), because CodeRabbit's free tier allows ~1 review/hour.
- DB is **v9**; every step's migration is covered by `MigrationTest` and was run for real on the emulator. 81/81 tests pass.
- Every feature was checked on the emulator (see Environment notes for the commands). Bugs found that way and fixed: unreachable Add Show button; upcoming shows needing a setlist; "Era era" wording; chase "+" creating junk songs; "Live Songs Seen" capped at 15; editing a show wiping hidden fields.
- **Blocked on owner:** Open decisions (seed attendance/reviews, Phase 2 dataset, 4.3 keys).
- **Next unblocked:** 4.8 (DSO recreation link), Phase 5 (5.1, 5.3–5.7), Phase 6.

### 2026-11-21 · Claude Code (steps 1.6–1.9)
- PR #3 (1.5) merged as `44ac50b` after CodeRabbit's review; its 2 findings were fixed in `8efc907`.
- Branch `phase-1-step-1.6-single-setlist`: DB v5→v6, setlist JSON removed, `isUpcoming` computed, exact `SegueMatcher`, stats off the main thread. 42/42 tests pass (new: 5→6 migration test, SegueMatcherTest ×7, 3 more SeedingTest cases).
- Bug found and fixed while testing: the matcher didn't link "St. Stephen" to "Saint Stephen" (aliases need the catalog, not just `songKey`).
- Not run on a device.
- **Next:** PR, CodeRabbit, merge. Then Phase 2 needs the owner (dataset/license).

### 2026-11-21 · Claude Code (step 1.5)
- Step 1.4 merged as PR #2 (`64399d3`). Step 1.5 is on `phase-1-step-1.5-transitions`: DB v4→v5, `isSegue` → `transitionOut` (`TransitionType`), and the pill cycles 4 states with a color per type. `MIGRATION_3_4` decoupled from the model classes (see the rule under 1.5).
- 33/33 tests pass. New: 4→5 test, v3→v5 chain test, `TransitionTypeTest` (4). Mutation check: making 3→4 drop `isSegue` fails both the 3→4 and the chain tests.
- CodeRabbit didn't review PRs #1/#2 (merged too early). Leave the 1.5 PR open until it posts.
- Not run on a device. The pill's new colors/labels haven't been seen on screen.
- **Next:** push 1.5, open PR, wait for CodeRabbit, address findings, merge. Then step 1.6.

### 2026-11-21 · Claude Code (step 1.4)
- DB v3→v4: `songs` + `song_aliases` tables, `song_performances.songId`, titles normalized everywhere setlists are written (save, seed, restore, repair) and in existing data via `MIGRATION_3_4`. `ShowRepository` now takes `(showDao, songDao)`.
- 27/27 tests pass. New: `SongNamesTest` (6); the 3→4 data test in `MigrationTest`; 2 more in `SeedingTest`. Mutation check: disabling the migration's JSON normalization fails the 3→4 test.
- On branch `phase-1-step-1.4-songs`, not merged. Not run on a device.
- **Next:** step 1.5 (`TransitionType`, 4→5).

### 2026-11-21 · Claude Code (step 1.3)
- Seeding repair and "restore catalog" now rebuild `song_performances` from the stored shows (no FK crash, user segue edits kept). Added `ShowDao.getAllShowsOnce()` and `SeedingTest` (3 tests); 18/18 pass. On `phase-1-data-foundation`, not merged.
- **Next:** step 1.4, schema 3→4 (`songs` table). Write the migration test first.

### 2026-11-21 · Claude Code (step 1.2)
- Removed blanket `fallbackToDestructiveMigration()`. Added `room-testing` 2.7.0 (now cached, so `--offline` works again) and `MigrationTest` (3 tests). 15/15 tests pass. On `phase-1-data-foundation`, not merged.
- **Next:** step 1.3. Then 1.4 is the first real migration (3→4); follow the recipe under 1.2.

### 2026-11-21 · Claude Code (step 1.1)
- Room schema export enabled; `app/schemas/com.example.data.local.AppDatabase/3.json` committed on `phase-1-data-foundation` (not yet merged to `main`). 12/12 tests pass.
- Regenerate schemas with `./gradlew --offline :app:kspDebugKotlin`.
- **Next:** step 1.2. Add `room-testing` (online), then remove `fallbackToDestructiveMigration()`.

### 2026-11-21 · Claude Code
- Wrote `IMPROVEMENT_PLAN.md` and this tracker. Completed all of Phase 0 (`4762086`, fast-forwarded into `main`). 12/12 unit tests pass. Not yet run on a device.
- Found while testing: the seeding FK edge case (now step 1.3). Retired seed rows had filler `userReview` text, so the cleanup keys on `isAttended`/`attendedWith` instead.
- **Next:** step 1.1, schema baseline.
