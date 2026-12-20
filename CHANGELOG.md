# Changelog

## v6.4.4 - 2026-12-20

- Fix **Save as SoundCloud playlist** failing with `sign-in expired or unauthorized` (#8): route `POST /playlists` and same-origin OAuth refresh requests through the page realm's `fetch` (using Firefox Xray-safe `cloneInto` without cross-realm `AbortSignal`) so SoundCloud's session/DataDome headers (`x-datadome-clientid`) are attached alongside `app_version` and `app_locale`, align `oauth_token` cookie parsing with SoundCloud (last matching cookie wins, unquoted/decoded, duplicate-cookie fallback), add bounded `401` recovery (JWT `client_id` match, `client_id` rotation, `/n/api/refresh-token`), and separate challenge `403` responses without retrying challenges.
- Fix bidirectional playback handoff with SoundCloud's persistent bottom bar (`.playControls__play`, `.playControls__prev`/`.playControls__next`, plus semantic `aria-label` fallback): trusted primary clicks on SoundCloud's bottom bar pause True Shuffle cleanly and yield audio, tab title, and MediaSession control back to SoundCloud, while pressing Play, Next, Previous, or jumping to a track in True Shuffle immediately pauses SoundCloud's bottom bar before taking over.
- Persist PiP layout across page refreshes (`tss_pip_layout_v1`) and add **Settings → Info → PiP mode** (`Browser window` vs `Floating on page`, persisted in `tss_pip_window_mode`): Document PiP saves custom dimensions per artwork mode (`compact`, `full`, `focus`) across `180–1600` × `140–1200` px via `resize`, the 500 ms heartbeat, and opener `pagehide` flush (with window-chrome offset compensation on `resizeTo`), while **Floating on page** (`#tss-inline-pip`) restores both exact page position and custom size across refreshes on Chrome and Firefox with a dedicated `#tss-inline-pip-resize` corner grip, Focus-mode drag support, and responsive artwork height bounds.

## v6.4.3 - 2026-12-16

- Add **Save queue as a SoundCloud playlist** (#6): Queue sidebar header **Save** dialog supports saving in merged or shuffled order, Private/Public visibility, deduplication, SoundCloud's 500-track limit with live counts, and on-demand track ID resolution.
- Support generated & algorithmic SoundCloud playlists (#7) under `/discover/sets/...` via `system-playlist` hydration parsing, URN canonicalization, authenticated `/system-playlists/{urn}?representation=full` fallback, and explicit notices when empty or sign-in is required.
- Trim VM CPU spikes and idle churn: defer post-fade long-track standby prefetch by `2500 ms`, adapt the background watcher between `50 ms` and `250 ms`, skip redundant open-sidebar reflows and hidden/collapsed/DJ control churn, switch `#tss-hub-prog` to `transform: scaleX(...)`, fold `tickPlayTime` into the watcher cadence, relax route polling to `1000 ms`, short-circuit the `MutationObserver` in O(1), and back off idle live-sync polling to `300 s`.

## v6.4.2 - 2026-12-12

- Switch active crossfade stall detection in `settleScheduledCrossfade` and `waitForCrossfadeSchedule` to monotonic `performance.now()` timestamps (`createdAtMono` / `lastClockAdvanceMono` / `lastIncomingAdvanceMono`) and forgive a single `>= 1500 ms` VM/GC wake-up gap before faulting, preventing false `crossfade-clock-stall` reports from wall-clock NTP steps or brief single-tick VM pauses after multi-week playback while preserving genuine stall recovery.

## v6.4.1 - 2026-11-29

- Fix a deferred HLS preflight stall after short bumpers during long-running Firefox sessions: set `autoStartLoad: false` while a `startFragPrefetch: false` preflight is detached during an active entry crossfade, then re-enable `autoStartLoad` and call `startLoad(-1)` synchronously on `MEDIA_ATTACHED` so Fragment 0 begins loading immediately instead of waiting on a throttled or delayed main-thread `hls.js` interval tick.

## v6.4.0 - 2026-11-18

- Add an optional Spotify-style **True DJ** mode via the headphones toggle beside **PiP** in the player header and **Settings → DJ**. True DJ always starts **off** on page load while keeping your saved voice, mood, and mixing preferences, and resets cleanly when a session ends so starting a DJ session is always a single click with zero background worker activity or downloads while off.
- Sequence **True DJ** sessions in curated 3–4 track chapters across 8 set archetypes (*Opening Set*, *Heavy Rotation*, *Genre Pocket*, *Discovery Radar* via live SoundCloud `/related` recommendations, *Throwback Gems*, *Artist Spotlight*, *Underground Cuts*, and daypart *Late-Night Chill* / *Energy Flow*) with 6 **Mood** modes (*Auto*, *Favorites*, *Discovery*, *Throwbacks*, *Chill*, *Energy*) and a one-click **Switch vibe** crossfade button in the main player, PiP, and Settings. Chapters use cross-session opener rotation (`recentOpeners`), **Camelot harmonic key (`1A–12B` / Open Key)** and `0.5x`/`1x`/`2x` BPM flow ordering, early-skip recalibration, and automatic pruning of unliked discovery tracks when turning DJ off.
- Support **Local Voice** and one-click **Silent** modes in **True DJ**, featuring 3 selectable **Voice quality** tiers (**Studio HD · Kokoro 82M** `~88 MB` CPU WASM default with zero GPU/UI lag, **Studio Ultra · Kokoro 82M** `~310 MB` WebGPU `fp32` with automatic CPU WASM fallback, and **Low-Spec · Fast Lite** `~26 MB` CPU WASM), 7 US/UK host voices, adjustable commentary frequency (*Every set*, *Relaxed*, *Minimal*), SoundCloud handle/leetspeak artist cleanup, vocal-aware **"Hit the Post"** pre-transition intros, an instant 2-clause **cold-open welcome intro** before Track #1, off-main-thread `48 kHz` broadcast vocal EQ & leveling, smooth music ducking, and a speaking **True DJ** cover crossfade across the main player and PiP.
- Add **Smart waveform auto-mixing** (`1.5s–9.5s` dynamic transition lengths and Bézier curves based on intro/outro waveform energy, tightened automatically for `< 35s` bumpers) plus two opt-in club-DJ transition toggles in **Settings → DJ** and PiP: **Bass swap** (`135 Hz` per-deck low-shelf kick/sub swap) and **Skip silent intros & outros** (waveform cue-in / cue-out within buffered MSE headroom).
- Add a **Custom** Bézier crossfade curve editor alongside **Smooth**, **Clean**, and **DJ** in **Settings → Audio** and the PiP Sound menu, with **Linked** and **Split Outgoing & Incoming** handle modes, **9 built-in transition presets** with tooltips, up to 20 locally saved custom presets, keyboard nudging, and a live **Preview** playhead sweep.
- Load playlists (including secret `/s-…` links), Likes, profile Tracks, Reposts, and the SoundCloud Feed silently in the background via hydration and paginated `api-v2` requests without scrolling the page, and add a configurable **Feed track limit** (`1–250`, default `50`) under **Settings → Session**.
- Support bidirectional native SoundCloud playback handoff: clicking play on any SoundCloud track or playlist row automatically pauses True Shuffle and yields audio, `MediaSession`, and tab-title ownership back to SoundCloud, while pressing Play or Next in True Shuffle pauses native audio and resumes your session immediately.
- Eliminate multi-day memory growth and background churn: disable `hls.js`'s shared worker (`enableWorker: false`) so overlapping transitions free `Transmuxer` instances immediately, cap forward MSE buffering (`20–30s`, `2 MB`), back off idle live-sync polls from `10s` to `120s` with cookie-free fetches (`credentials: 'omit'`), reuse Queue/PiP DOM rows in place across 5,000-track sessions, and bound observed native `<audio>` elements via `WeakRef`.
- Eliminate post-bumper silence gaps and crossfade Web Audio / buffer pops across Firefox and low-spec VMs: remove the legacy `resetEndGuard` polling delay, allocate the `AudioContext` with `{ latencyHint: 'playback' }`, anchor intrinsic `AudioParam.value` across `128 ms` ramp leads, smooth live volume/EQ/Auto-Level/DJ gain updates via `smoothAudioParamTarget`, pause main-thread `hls.js` segment transmuxing during active crossfades when buffered audio covers the fade, distinguish full `3s–35s` station bumpers from `30s` Go+ previews, extend end-of-round `nextRoundQueue` lookahead (`remaining <= 3`, `upcomingTrackIndexAtOffset`) so long mixes following end-of-round bumpers pre-warm before entering the bumper, resolve `waitForDeck` immediately on buffered `'progress'` / `FRAG_BUFFERED` milestones while guarding `upcomingCrossfadeDeckReady` against still-pending preparations, reserve a `45 ms` container-EOF guard, refine `transition-silence-gap` overshoot/classification so sub-1s unmixed startups are not mislabeled as frozen decoders, and detect genuine playback faults automatically.
- Polish UI motion and Firefox styling: add a blurred glass modal backdrop with WAAPI pop-in/pop-out animations (`Reduce visual effects` bypass), a 4-stage header shuffle crossfade fill animation across the full player and Mini-Player, a continuous seam-locked Queue drawer glide, a multi-layer physical elevation drop shadow with docked `#tss-hub` ↔ `#tss-sidebar` seam shadow isolation and single-divider border, unified pill switches, `#tss-hub-hdr` width clamping, and Firefox `::-moz-range-*` crossfade slider styles. Also keep the **Minimize player** header toggle available even before starting shuffle, add a **Hide player** (`#tss-hub-hide`) toggle that smoothly tucks the player into a compact clickable pill (`#tss-hub-restore`) that can be dragged anywhere on the page and remembers its parked position across reloads and edge-clamped expands, and support clicking any queue slot number directly on the right of a track row (in the Queue or PiP Queue, even while filtering with search) to type a target slot number.
- Harden multi-day live-updating queues across low-spec VMs, rotated credentials, private uploads, post-upload metadata/audio edits, and expired sessions: harvest fresh `sndcdn.com` bundle URLs from live HTML snapshots (with throttled `/discover` fallback) so `client_id` rotation after 24h+ recovers without reloading the tab, defer fetched live-sync snapshots across overlapping bumper crossfades instead of dropping 120s background polls while `state.busy` is active, retry expired `oauth_token` API lookups unauthenticated while preserving `credentials: 'omit'`, fall back to `/playlists/{id}?representation=full` (including `secret_token`) and `api-v2/resolve` when `/tracks?ids=` omits newly uploaded private tracks or edge-cached HTML lags behind the live DOM count, automatically refresh renamed track titles, permalinks, collaborator metadata (`authors`/`collaborators`/`co_authors` plus live DOM collaborator additions/edits/removals), and `.jpg`/`.jpeg`/`.png`/`.webp` cover artwork in place across the active Queue, search, player, and open PiP (with Firefox Xray `WeakMap` element caching, `cloneInto` Document PiP fallback, 500ms PiP heartbeat, detached hub sync guard, protection against stale mounted DOM rows overwriting API renames, and non-starving head/tail/stub rotation) without reloading or restarting shuffle, automatically detect same-metadata audio file replacements (via `mediaSignature`, `waveform_url`, `last_modified`, and duration delta) and evict stale stream/waveform/DJ/Auto-Level caches while resetting an affected standby deck, extend background live sync to `/<user>/tracks`, `/likes`, and `/reposts`, sync live additions before manual **Reshuffle**, prebuild end-of-round (`queue=0/N`) next-round rollover previews with proactive `>20m`/expiring standby stream refresh to avoid end-of-round silence gaps after long mixes, and guard sidebar tab animations against throttled VM timer stalls.
- Harden crossfade preemption and future-proof runtime resilience without adding new `@connect` permissions: allow `Next`/`Previous`/`Jump`/`Merge`/`Reshuffle` to preempt paused crossfades cleanly, forgive OS sleep wall-clock jumps in worker supervision, passively observe live `api-v2` `client_id` / `X-Client-Id` credentials with persisted fallback and `<script type="application/json">` hydration support, pin **True DJ** HuggingFace models to immutable commit SHAs with zero-re-download cache reuse and `jsdelivr` → `unpkg` multi-CDN failover plus mid-session WebGPU-to-WASM recovery, rank AAC/MP3 streams ahead of Ogg/Opus for MSE with proactive signed URL `Expires` refresh, add semantic/ARIA DOM fallbacks, and self-heal interrupted / Bluetooth-switched `AudioContext` playback automatically.

## v6.3.1 - 2026-10-31

- Add an **Update available** header notice when a newer stable release is published on GitHub, with a compact **Greasy Fork / GitHub release** source chooser and a once-per-day check limit. Hide the minimize button when no shuffle session is active.
- Play tracks exclusively through True Shuffle's two-deck player without falling back to SoundCloud's native player, and block detached native SoundCloud audio elements from playing in the background on Firefox.
- Support Widevine-encrypted SoundCloud streams in the custom HLS decks where browser EME is available, including Firefox's uncaptured media-key setup order before Web Audio routing.
- Preserve smooth crossfades when seeking into the fade window on both buffered and unbuffered HLS streams, and keep explicit Pause/Stop authoritative across active crossfades and pending resume operations.
- Prevent long-session memory growth and progressive crossfade lags over multi-day 24/7 playback by bounding `hls.js` back-buffers, cleaning up superseded standby HLS instances and preflights, refreshing expired embedded stream metadata, deduplicating `AudioParam` automation, and releasing detached DOM row references.
- Fix Firefox volume slider track and progress-fill styling in the main player and PiP, bind queued busy-skip requests to their target track so a failed candidate cannot skip its replacement, and keep the header report button hidden unless a playback fault occurs.

## v6.3.0 - 2026-10-24

- Refresh the player with playback-focused controls, accessible icons, English **Settings → Audio / Session / Info** tabs, and a labeled **Reshuffle** action beside **Queue**.
- Improve queue docking and narrow-screen navigation, including a compact header, Back to player, and focus restoration. Preserve queue search, history, merging and resizing.
- Improve short-track crossfades and prepare the following HLS track earlier. Reuse matching preparation and audio routing without adding audio decks or increasing buffers.
- Reduce crossfade scheduling overhead for Firefox and lower-spec devices, with timing compensation and pause/resume handling.
- Avoid unnecessary interface updates, render hidden PiP queues only when needed, and bound waveform caching.
- Keep tracks with conflicting SoundCloud IDs distinct across metadata, stream and waveform caches, queue restoration and playlist updates. Prevent ambiguous native actions from targeting the wrong track.
- Add locally saved **Reduce visual effects** and independent **Scroll long titles** preferences. Keep PiP surfaces dark in either effects mode and respect the system's reduced-motion preference.
- Show a playback-report button after a detected playback fault. **Copy report** provides sanitized text capped at **1,800 characters**, with optional full technical details and manual-copy guidance when clipboard access is blocked. Reports remain in session memory; no uploads, persistent logs or telemetry.

## v6.2.5 - 2026-10-20

### Adaptive short-track fades

- Reserve six seconds of a short incoming track for preparing the following track; shorten or omit its fade-in while preserving the configured fade for longer tracks.
- Keep the existing readiness gate and natural-end fallback; no third audio/HLS deck is created.

### Verification

- All 66 `node --test` tests pass. Production and diagnostic builds pass syntax checks and watcher smoke tests.

## v6.2.4 - 2026-10-20

### Short-track prefetch

- Start resolving the following track's stream candidates during the current crossfade and reuse them for standby preparation. Cancel stale work on playback or queue changes; failed speculative resolution falls back to normal preparation.

### Verification

- All 62 `node --test` tests pass. Production and diagnostic artifacts pass syntax checks and crossfade smoke tests.

## v6.2.3 - 2026-10-19

### Privacy-first playback diagnostics

- Enable technical playback diagnostics in the production userscript; keep the separately named diagnostic build available for isolated support installs.
- Correlate playback operations and stream attempts. Capture candidate/request outcomes, HTTP status and latency, stream protocol/quality, HLS/MSE attach/manifest/buffer milestones, media readiness and play results, audio graph/context state, recovery, prefetch, crossfade and native fallback acknowledgement.
- Include coarse browser family/major version, OS family, userscript manager/version, page category, capability flags, numeric queue/deck indices and allowlisted technical state only.
- Sanitize all report and console entries with a strict field allowlist. Exclude titles, account names, page paths, media/stream URLs, query strings, client IDs, authorization values and exception text. Reports are session-memory only; no telemetry or automatic transmission.
- Add regression coverage that verifies sensitive/arbitrary text and URLs are dropped while technical status, timing, error classes and playback state remain available.

### AAC HLS custom-deck playback

- Prefer progressive streams when available; otherwise resolve AAC HLS manifests and load them into True Shuffle's two-deck player with pinned hls.js 1.7.3.
- Keep Web Audio processing, Auto Level, EQ, safety clipper and crossfade active for HLS playback. Use SoundCloud native session playback only for previews or when custom HLS/MSE startup cannot run.
- Invalidate standby decks after post-readiness fatal HLS errors; suppress crossfade readiness, show the fallback state, and refresh the deck before a later foreground handoff.
- The supplied reports showed successful API lookups but zero progressive candidates; the reports alone do not establish whether HLS metadata was absent, unavailable, or failed later. The expanded trace now records the candidate and startup stages needed to distinguish those cases.

### Verification

- Rebuilt both release artifacts; `node --check` passed for the source and generated userscripts, and the canonical artifact byte-matches the source.
- Passed all 62 `node --test` tests, including HLS request tracing, privacy redaction, recovery, crossfade, native fallback and post-readiness standby failure refresh.
- Synthetic Chromium smoke loaded the production artifact, mounted the styled hub, triggered the fault report, and exercised Copy/Clear; injected title, page-path, stream-URL and credential sentinels were absent from the displayed and copied report.
- Authenticated SoundCloud playback was not live-tested; the supplied reports still do not establish a single confirmed root cause.



## v6.2.2 - 2026-09-11

### Long queue scrolling

- Preserve the queue's scroll position during background playlist refreshes, queue edits and playback advances instead of repeatedly scrolling back to the playing track.
- Keep current-track navigation when returning from History or clearing search; changed searches start at the top of their results.
- Added scrolling regressions that fail with the old renderer. Passed all nine regression files and JavaScript syntax validation.
- Verified the production sidebar renderer in a Chromium fixture with 2,000 tracks: repeated refreshes preserve distant scroll positions, and slow scrolling across a 10-second refresh reaches the last track without jumping backward. This was not an authenticated SoundCloud session.

## v6.2.1 - 2026-09-04

### Collaborator names and merged playlist updates

- Match SoundCloud's artist byline by preferring publisher artist metadata over the uploader name, preserving collaborator names.
- Recover missing artist names from playlist metadata even when every track is already rendered on the page, without overwriting useful DOM metadata.
- Keep automatic updates active for every merged playlist instead of only the most recently merged source.
- Track shared playlist membership so tracks are queued once and remain available until removed from their last source.
- Preserve the current track during updates and reject stale responses after stopping or replacing the queue.

### Playback and lifecycle bughunt

- Bound network requests, response-body decoding, media playback and audio-context operations so a never-settling promise cannot permanently lock the controls.
- Give foreground operations, deck preparation and recovery explicit ownership; stopping or replacing a session prevents old callbacks from resetting, pausing or publishing its replacement.
- Keep Stop Shuffle and Cancel loading visible and usable during pending work, release state before teardown, and retain access to playback reports after Stop.
- Rebuild failed or closed Web Audio contexts together with their bound media elements; a failed resume remains retryable from Play or Next.
- Recover frozen playback at startup and near track boundaries, cap recovery attempts, and preserve intentional pause and newer seek requests through delayed recovery.
- Detect failed or silent background workers, install one timer fallback, and release worker, timer and listener resources on stop.
- Rotate rejected client IDs without globally blacklisting a valid ID for a track-specific authorization failure; expire and bound the signed-stream cache.
- Require exact native track identity before accepting a preview fallback as successful playback.
- Cancel stale collection work across navigation, preserve merged sources and Play Next through cache restoration, and reconcile removals, re-additions, history and round totals without duplicate replay.
- Clear warmed decks when replacing the metadata universe, but preserve current-track identity during merges so playback recovery continues.
- Isolate storage failures, sanitize diagnostic snapshots and stored statistics and loudness measurements, preserve unsaved statistics deltas, and expose failed EQ preset persistence for retry.
- Relearn Auto Level after EQ changes and initialize audio processing when only the safety clipper is enabled.
- Dispose late PiP acquisitions and stale menu listeners, resolve queue actions by identity, and make native player bridge installation and MediaSession restoration ownership-safe.

### Native autoplay and comment cleanup

- Install the native playback guard at document-start, before SoundCloud can restore playback; defer DOM-dependent UI and navigation setup until the document is ready.
- Block native autoplay and transport starts even when True Shuffle is idle or stopped. Permit only the current explicitly selected native fallback, preserving its pause/resume controls.
- Recheck fallback permission before deferred cleanup and stop failed or revoked native fallbacks without letting stale requests pause a newer session.
- Revoke native fallback ownership when navigating to an unrelated collection instead of allowing the watcher to restore a suspended native session.
- Remove redundant banners, obsolete version notes and comments that restate the code across project-owned sources. Retain userscript metadata and useful browser, concurrency and algorithm rationale; leave vendored skills and historical generated releases untouched.

### Current-session diagnostics and browser compatibility

- Keep diagnostic events only in memory for the current page session; remove previously saved diagnostic data without loading it, and never persist new reports.
- Replace the full-width report/history control with a red exclamation icon beside PiP. It appears only after a new failure, remains accessible after Stop, and disappears on Clear or reload.
- Add a separate How to report tutorial covering copying before reload, browser/userscript-manager details and reproduction steps, with a direct new-tab link to this script's Greasy Fork feedback page and a public-posting privacy reminder. Include keyboard focus containment, Escape and return-to-report behavior.
- Replace the Firefox-only report subtitle with browser-neutral diagnostics.
- Capture the Copy report button before awaiting clipboard access so both success and rejection can update the control after DOM event dispatch ends.
- Document Tampermonkey and Violentmonkey compatibility targets, Safari manager availability, and capability-based PiP/background fallbacks without claiming every combination has been tested.

### Verification

- Passed all nine regression files with `node --test`, including playback lifecycle, deadlines, clock recovery, queue lifecycle, interface lifecycle and audio persistence.
- Passed JavaScript syntax validation.
- Verified artist-name recovery and music-to-bumpers merge updates in a metadata-only Chromium fixture.
- Exercised real Chromium audio playback with a generated WAV: canceled a never-settling playlist response body, restarted playback, closed the active AudioContext, and verified Next rebuilt a new running context with advancing media time and a nonzero measured audio signal.
- Verified Stop-to-Start recovery and current-session report access after Stop.
- Verified legacy-data removal, a hidden initial indicator, red header icon placement, a separate reporting tutorial, keyboard focus/Tab/Escape, Clear and a new failure, and a clean real page reload in Chromium. Visually checked the player and tutorial at desktop and 360-pixel viewport widths.
- Exercised asynchronous Copy report with real DOM dispatch and a controlled clipboard promise; regression coverage also checks successful and rejected clipboard access.
- Verified full userscript initialization before a document root existed in Chromium, then actual playlist opening/navigation/reload with generated WAV media: native audio stayed paused while marked private audio could play. The real native fallback path played, respected pause/resume, stopped on navigation or failed acknowledgement, and remained blocked after Stop and reload.
- Compared comment-cleanup changes against pre-cleanup executable output; no executable changes resulted from comment removal. Updated test fixtures to use code boundaries rather than a removed comment marker and to include the shared native-permission predicate.
- Browser verification used fixture metadata, not an authenticated SoundCloud account. Native Firefox runtime and its protected window compartments were not exercised; the original reported incident cannot be uniquely identified without its diagnostics.

## v6.1.9 - 2026-08-09

### Unmarked bumper distribution

- Evenly spread repeated unmarked bumper titles, such as `24.7 Jam Radio`, across the complete shuffled round.
- Fixed queues that alternated bumpers near the beginning but left a long music-only tail.
- Kept `[TSS-BUMPER]` support for grouping differently named station IDs without hardcoded names or track IDs.

### Verification

- Added a 107-track regression scenario with 28 identical unmarked bumpers and 79 unique music tracks.
- Limited every bumper-free run in that scenario to at most three music tracks.
- Passed the complete True Shuffle regression suite against both the canonical and built userscripts.

## v6.1.8 - 2026-08-09

### Bumper distribution

- Spread `[TSS-BUMPER]` tracks evenly across the complete shuffled round instead of alternating them only until the bumper playlist runs out.
- Preserved the no-back-to-back guarantee whenever enough non-bumper tracks exist, including at automatic round boundaries and after playlist merges.

### Verification

- Added a regression scenario matching 107 bumpers merged into 193 music tracks and limited every bumper-free run to at most two music tracks.

## v6.1.7 - 2026-08-08

### Shuffle sources and sequencing

- Added True Shuffle support for current SoundCloud liked-song cards, including lazy-loaded likes collected while scrolling.
- Prevented any tracks with matching normalized titles from playing back-to-back across initial shuffles, merges, re-shuffles, restored queues and automatic round boundaries whenever a valid arrangement exists.
- Added the hidden `[TSS-BUMPER]` title marker so differently named station IDs can share one spacing group without a hardcoded UID list or official UI.

### Verification

- Added regression coverage for general matching-title spacing, multiple duplicate-title groups, hidden-marker grouping across renamed bumpers, impossible layouts and round-boundary separation.
- Passed the complete True Shuffle, crossfade and Firefox audio fallback test suites.

## v6.1.6 - 2026-08-03

### Picture in Picture

- Added a PiP artwork-layout toggle so both the original compact player and a full-picture design remain available.
- Added a larger BSF-style layout with track details above full-width artwork while keeping the waveform and playback controls visible.
- Automatically resized Document PiP and the floating fallback for the selected layout.
- Remembered the selected artwork layout between PiP sessions.
- Loaded higher-resolution artwork for the full-picture layout.
- Kept the queue accessible from both layouts and hid only the compact Up Next row while full artwork is displayed.

### Firefox playback reliability

- Removed active True Shuffle's native SoundCloud playback fallback; SoundCloud audio is now always blocked while True Shuffle owns playback.
- Retained exact SoundCloud track authorization and progressive transcoding metadata for the private audio decks.
- Added ordered progressive-stream candidates, MPEG preference, stale signed-URL eviction and one client-ID refresh after authorization failures.
- Retried failed deck preparation and playback with a freshly resolved stream before deferring the track.
- Deferred an exhausted track to the end of the current round, tried the next custom-playable track, and scheduled a bounded five-second retry if every track was temporarily unavailable.
- Removed hidden SoundCloud route navigation previously used only by the native-player fallback.

### Verification

- Added regression coverage for layout switching, persistence, accessible toggle state, PiP sizing and artwork resolution.
- Added Firefox regressions for native-player exclusion, ordered progressive candidates, candidate failover, authorization forwarding, rejected client-ID replacement and custom-only queue failover.
- Visually verified both layouts at their default dimensions with no overflow in full-picture mode.
- Passed the complete True Shuffle, crossfade and Firefox audio fallback test suites.

## v6.1.5 - 2026-08-03

### Firefox navigation

- Fixed SoundCloud URLs changing while the previous playlist remained visible during active True Shuffle playback.
- Waited for Firefox to replace the old route DOM before reading or rebinding tracks from an internally requested source page.
- Cancelled stale route work immediately when the user navigates somewhere else.
- Prevented delayed True Shuffle injection from mutating SoundCloud's page while a route transition is still in progress.
- Preserved background deck playback and normal SoundCloud link handling during navigation.

### Verification

- Added regression coverage for Firefox history updates that happen before the new route DOM is rendered.
- Added coverage proving ordinary SoundCloud navigation clicks are not intercepted by the native playback guard.
- Passed the complete True Shuffle, crossfade and Firefox audio fallback test suites.

## v6.1.4 - 2026-08-03

### Playback reliability

- Fixed rare cases where SoundCloud's native player could start a different track alongside the active True Shuffle deck.
- Restricted native fallback authorization to a single playback start instead of allowing every native playback event during a timed window.
- Made an active True Shuffle deck take priority over SoundCloud's native player.
- Blocked SoundCloud transport starts while True Shuffle owns playback.
- Synchronized native audio suppression with SoundCloud's internal transport state to prevent delayed restarts.
- Preserved native fallback playback and True Shuffle play/pause controls when a progressive stream cannot be loaded.

### Verification

- Added regression coverage for overlapping native playback, one-shot fallback authorization and fallback transport controls.
- Passed the complete True Shuffle, crossfade and Firefox audio fallback test suites.

## v6.1.3 - 2026-07-28

### Performance and playback

- Deferred queue rendering while the sidebar is closed and refreshed it once when reopened.
- Updated only waveform bars that cross the current playhead instead of rewriting every bar on each UI tick.
- Skipped redundant Web Audio master, mix and Auto Level gain writes during steady playback.
- Ignored MutationObserver batches generated entirely by True Shuffle's own interface.
- Stopped SoundCloud through its own transport control when shuffle loading begins and blocked delayed native autoplay during startup.
- Applied the configured crossfade duration to manual Next and Previous transitions instead of capping them at 1.25 seconds.
- Prevented custom-deck title changes after long transitions from falsely showing `not in queue` and clearing the current artwork.
- Limited Auto Level's quiet-track boost to 1.25× to prevent excessive volume in Chromium.

## v6.1.2 - 2026-07-24

### Firefox playback

- Fixed crossfades getting stuck on `mixing` after several tracks.
- Replaced incompatible Web Audio curve events with Firefox-safe audio timeline ramps.
- Added background-safe recovery for paused or frozen crossfades.
- Prevented SoundCloud's native player from starting behind a True Shuffle crossfade.
- Improved recovery when a progressive stream stalls or expires.
- Added a copyable playback diagnostics report for unexpected audio failures.

### Audio and Auto Level

- Reworked Auto Level around the selected volume target.
- Kept Auto Level at unity gain when the volume is set to 100%.
- Allowed safe per-track boosting and attenuation at lower volumes to reduce loudness differences.
- Added peak and master-headroom limits to prevent clipping.
- Cached stable per-track RMS and peak measurements instead of continuously changing gain.
- Added a true unity path when Auto Level and the equalizer are disabled.
- Kept the optional safety clipper disabled by default.

### Queue and metadata

- Fixed the visible round position after skipping forward and returning to the previous track.
- Kept queue order, history and round counters synchronized.
- Improved exact waveform resolution in Firefox.
- Prevented native or advertisement audio from changing True Shuffle's volume.
- Limited native playback fallback permission to the requested track and a short expiry.

### Verification

- Added Firefox-specific regression coverage for Web Audio cleanup, stream fallback, waveform identity and volume ownership.
- Added regression coverage for Auto Level target gain, clipping protection, stable per-track caching and the neutral processing path.
- Added a queue regression for the Next then Previous sequence.
- Passed the complete Firefox, crossfade and True Shuffle test suites.

## v6.0.0 - 2026-07-20

### Highlights

- Replaced SoundCloud's player as the primary playback path with True Shuffle's own two-deck audio engine. SoundCloud playback remains available as a fallback when a stream cannot be resolved or loaded.
- Added customizable DJ-style crossfade with a 0–12 second duration, Smooth, Clean and DJ curves, plus optional fades for manual skips.
- Added a visual 5-band equalizer with built-in presets, fine-tuning and user-created presets that persist through Tampermonkey storage.
- Added Auto Level to reduce loudness differences between tracks, with faster initial calibration and a per-track learned-level cache.

### Audio and controls

- Added a continuous global output-volume slider shared by custom-deck and fallback playback.
- Kept hub, SoundCloud and deck volume synchronized in both directions.
- Added dual-deck pause and resume during active crossfades.
- Added background-safe crossfade automation based on the Web Audio clock instead of animation frames.
- Added equalizer and Auto Level processing to the primary playback path even when crossfade is disabled.
- Added a contrast-safe Auto Level state so its enabled status remains visible over dark artwork.

### Equalizer and persistence

- Added Flat, Bass Boost, Warm, Vocal, Bright and other tuning presets.
- Added an interactive frequency-response graph for 60 Hz, 150 Hz, 400 Hz, 1 kHz and 15 kHz.
- Added save, load and delete controls for custom presets.
- Migrated custom presets from page storage into Tampermonkey's persistent userscript storage.
- Throttled EQ persistence while dragging and hardened custom preset validation.

### Reliability

- Added safe fallback to SoundCloud's native player when public progressive audio is unavailable.
- Improved compatibility with Chrome, Firefox, Edge, Brave, Opera and Safari-compatible userscript managers.
- Preserved playback coordination in background tabs through the existing Web Worker and Web Audio scheduling.
- Cleaned up equalizer pointer capture and modal event listeners when dialogs close.
- Added regression coverage for deck playback, crossfade curves, volume synchronization, Auto Level, equalizer presets, persistent storage and background audio scheduling.

## v5.1.0 - 2026-07-19

### Highlights

- Completely redesigned the floating player and queue panel with a compact dark interface, dynamic artwork accents, a real SoundCloud waveform and resizable queue layout.
- Reworked shuffle into round-based playback: every available track plays exactly once before a fresh queue is generated, with balanced round starters for small playlists.
- Added one-click re-shuffle for the current playlist without reloading the page.

### New features

- Queue and listening-history tabs with persistent search state.
- Cross-playlist queue support with automatic source-page switching when required.
- Sleep timer by minutes or remaining tracks.
- Persistent listening statistics and per-track priority controls.
- Skip tracking that automatically deprioritizes repeatedly skipped tracks.
- Stop-after-this-round option while continuous rounds remain the default.
- Draggable hub and resizable queue panel with saved dimensions.

### Fixed

- Fixed tracks ending 20-30 seconds early, including long tracks and hour-formatted durations.
- Prevented SoundCloud's native next track from briefly playing before True Shuffle takes control.
- Fixed queue searches losing focus/filter state after using Play Next.
- Fixed searched queue jumps silently skipping earlier unplayed tracks in the same round.
- Fixed cross-playlist entries from the original playlist becoming detached and never playing.
- Fixed Feed tracks opening their profile instead of starting playback.
- Fixed tracks with identical displayed titles blocking the next automatic transition.
- Fixed lifetime statistics being counted twice after stopping or restarting shuffle.
- Fixed the hub failing to appear on slowly rendered Feed or playlist pages.
- Fixed rapid SoundCloud SPA navigation leaving the queue in a stale suspended state.
- Fixed queue panels overflowing the viewport at narrow widths or large saved sizes.
- Fixed waveforms being assigned to the wrong track when SoundCloud loaded multiple resources concurrently.
- Fixed shrinking or misleading round counters in the hub and sidebar.
- Removed dead-track recursion that could skip the replacement track as well.

### Verification

- Added an automated regression suite covering parsing, natural track endings, duplicate end signals, round generation, re-shuffle, search persistence, cross-playlist recovery, Feed-safe playback, navigation recovery, statistics and waveform matching.
- 28 automated tests pass against the v5.1.0 release script.

## v4.0.0

This release is a near-complete rewrite of the v3.0.0 codebase. Every part of the script has been replaced, fixed, or extended. Highlights:

---

### New features

**Floating mini player**
A draggable, resizable widget appears in the bottom-right corner while shuffle is running. Shows the current track title, artist, and artwork. Has prev/next/play-pause buttons, a clickable seek bar, a "next up" preview, and a queue position counter. Can be collapsed to a small tab and reopened. Moves out of the way automatically when the sidebar opens.

**Sidebar queue panel**
A slide-in panel accessible via the orange tab on the right edge of the screen. Shows the full shuffle queue with artwork thumbnails, numbered positions, and a highlighted row for the current track. Features:
- Click any row to jump to that track
- Drag rows to reorder the queue
- Search/filter by title or artist
- Prev/next/play-pause controls and a clickable seek bar
- "Play next" section shown above the queue when tracks are pending
- Banner when an external (non-queue) track is playing

**Right-click context menu**
Right-clicking any row in the sidebar queue shows a menu with: play next, move up, move down, copy link, and remove from queue.

**Priority system**
Tracks can be set to low (0.25×), normal (1×), or high (2×) priority from the session stats modal. Higher priority tracks are reinserted closer to the front of the remaining queue; lower priority tracks land further back. Priority is preserved across the session.

**Previous track (prevTrack)**
The sidebar and mini player now have a previous button. Behavior mirrors Spotify: if you're more than 3 seconds into a track, it restarts the current track; otherwise it goes back to the last played track from history. The queue length is kept stable (the previous track is moved, not duplicated).

**Play next**
Right-clicking a queue item and choosing "play next" inserts it immediately after the current track. Multiple "play next" items stack in order and are shown in their own section at the top of the sidebar list.

**Session stats modal**
Accessible via the 📊 button in the sidebar or mini player. Shows total tracks played, total session time, and the 5 most-played tracks with their play counts. Priority can be toggled directly from this modal. Has a reset button that properly clears stats to zero (the old button was broken). Draggable. Updates live every second.

**Suspended mode**
When the user clicks a track that isn't in the queue (or SC auto-advances past shuffle's controls), the script enters suspended mode: it stops fighting the native player, shows "↩ not in queue" in the mini player, and resumes the shuffled queue when the external song finishes.

**Queue cache and auto-resume**
When a non-queue track plays and the user navigates to a different page (or SC auto-follows an external track off the playlist), the full shuffled queue is saved to `sessionStorage`. When the user returns to the playlist within 30 minutes, the exact queue order, position, play history, and priorities are restored automatically — tracks are remapped by permalink URL so indices stay correct even if SC re-renders the list in a different order. Unmapped tracks (new, renamed, or lazy-rendered) are shuffled and appended so no songs are silently dropped. The interrupted track replays from the beginning on restore.

---

### Behaviour changes

**Track-end detection: text comparison → progress ratio**
v3 detected track end by comparing the "time passed" and "duration" text strings. This broke on tracks over 60 minutes and had edge cases with localized time formats. v4 uses a `0–1` progress ratio and fires when `progress >= 0.99`.

**Worker interval: 800 ms → 300 ms**
The background polling interval was halved more than once. At 800 ms, the end-of-track detection could fire up to 800 ms late, allowing SC's native auto-advance to race ahead of shuffle. At 300 ms the window is tight enough that pause() reliably beats SC to the transition.

**External-song detection: immediate → debounced**
v3 called `playNext()` immediately on any title change, which caused false triggers during the brief moment when a track starts loading (title flashes). v4 requires two consecutive ticks with a mismatched title before entering suspended mode.

**playNext insertion: pos+1 → pos**
In v3, "play next" tracks were spliced in at `pos+1`, which skipped the natural next track in the queue. They are now inserted at `pos` (the current position after the just-played track is removed), so the queued-next track plays and then the natural next track follows immediately after.

**Queue stability on prevTrack**
v3's prevTrack spliced the previous track into the queue without removing it from its future slot, so the queue grew by one entry every time you pressed back. v4 removes the track from its future position before reinserting it at the current position.

**autoRepeat default**
Repeat is on by default (`state.autoRepeat = true`). When the queue is exhausted it reshuffles and continues rather than stopping. The checkbox in the control strip lets the user toggle this.

---

### Bug fixes

1. **Priority weight formula** — the high-priority reinsertion window (`weight > 1`) used a formula that could produce a negative `minOffset`, causing `splice()` to insert from the tail of the array via a negative index. High-priority tracks were effectively being sent to the back of the queue instead of the front.

2. **Seek bars not wired** — both the sidebar seek bar and the mini-player seek bar were rendered with `cursor:pointer` and a seek tooltip but had no click handler. `seekTo()` was unreachable from the UI.

3. **prevTrack queue growth** — see "Queue stability on prevTrack" above.

4. **`_goingBack` flag** — a `_goingBack` flag was set by `prevTrack()` but never read anywhere. It has been removed.

5. **Stats reset button** — the reset button in the stats modal called a function that restored a saved snapshot instead of clearing stats. It now zeros everything out unconditionally.

6. **Mini-player not restored after sidebar close** — `shiftMiniPlayer()` was only called when the sidebar opened, so the mini-player was shifted left but never moved back when the sidebar closed. It is now called on both open and close, and uses a `data-autoShifted` attribute to distinguish auto-moved elements from user-dragged ones.

7. **Blob URL leak** — `URL.createObjectURL()` was called on every shuffle start but the resulting URL was never revoked, leaking memory. The URL is now revoked immediately after the Worker is constructed (the Worker holds its own internal reference).

8. **XSS via track metadata** — track titles and artist names were inserted into the sidebar list via `innerHTML` without escaping. A maliciously named track could inject arbitrary HTML. All user-visible metadata is now passed through `esc()` before innerHTML insertion.

9. **`loadTracks` empty-list race** — the old `loadAllTracks` started scrolling immediately. If the page hadn't rendered its track list yet, `last=0` and `n=0` were equal on tick one, `stable` quickly hit 3, and the function returned an empty array. v4 waits up to 10 seconds for at least one track element before starting to scroll.

10. **Cache cleared before threshold check** — `sessionStorage.removeItem('tss_queue_cache')` was called inside the restore block but before the remap-quality check. If fewer than the required fraction of tracks remapped, the cache was already gone and `_cached` stayed null, making retry impossible. The remove is now inside the success branch, after `_cached` is set.

11. **Nav handler re-entrancy** — SoundCloud's SPA can fire multiple DOM mutations during a single navigation, causing `onNav()` to run concurrently and double-inject the UI. A `navLock` flag now serialises calls.

---

### Internal / architecture

- Split from a single 350-line file into 13 focused modules (`src/`) built by `build.py`
- `playlistBase()` normalises URLs (strips query params, hash, trailing slash) for robust same-playlist detection
- `trackId()` prefers permalink URL over display text for stable track identity across re-renders
- `state.busy` re-entrancy guard prevents `next()` and `prevTrack()` from running concurrently
- `state.manualAction` flag prevents the watcher from misclassifying intentional control actions (jumpTo, prevTrack, cache-restore playback) as external songs
- Web Worker terminated and null-checked on stop to prevent stale ticks after the session ends
- `state.active` checked at the top of every async function to abort stale chains that outlive a `stop()` call
