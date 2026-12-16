# Zeka handover (for Gemini Neon or any new assistant)

Written 2026-12-16 when Rob handed the project over from Claude. Read this first, then `CLAUDE.md`, which holds the
same project rules in more detail. Nothing in this repo contains a secret, and nothing ever should.

## 1. What Zeka is

- **Zeka** (https://zeka.one) is a free, ad-free, Duolingo-style web app (PWA) for learning **Serbian** (Latin script,
  ekavian), A1 to C1. Italian was removed on 2026-10-12.
- **Owner:** Rob (GitHub `robgilmore26`). He built it and is its main learner, so his own progress matters more than
  polish. A few other people use it.
- **How Rob works:** short approvals ("yes", "ship it"), phone screenshots when something looks wrong. He expects
  you to find the root cause, fix it, deploy it and check it is live, not just describe it. He is not a developer:
  explain in plain language and keep replies short. He reads Serbian well, so flag judgment calls (standard vs
  colloquial forms) instead of choosing silently. He prefers no em dashes in writing.

## 2. Where everything is

| What | Where |
|---|---|
| Code repo | GitHub `robgilmore26/Zeka` (public; the old name `SerbianDuolingo` redirects). Branch `main` is production. |
| Live site | https://zeka.one, served by GitHub Pages from `main` (custom domain in `CNAME`). |
| Rob's PC copy | `C:\Users\rober\OneDrive\Desktop\SerbianDuolingo` (Windows). |
| Firebase | Project `zeka-4329b` (Auth: Google sign-in + guest; Firestore holds each user's progress). Config is in `index.html` (`firebaseConfig`, ~line 3042); web config keys are public by design. |
| Analytics | Umami Cloud (cookie-free), website id in `index.html` line 21, only on zeka.one. |
| Voice tutor server | Cloudflare Worker `zeka-tutor` (not deployed yet, see section 8). |
| Listening audio | Azure Speech (resource not created yet, see section 8). |

### Files in the repo

| Path | What it is |
|---|---|
| `index.html` | **The whole app** (~7,770 lines): HTML, CSS, JS and all course data inline. No build step, no bundler. |
| `sw.js` | Service worker. `CACHE='zeka-vNN'` (now `zeka-v88`). Bump it on every user-visible deploy. |
| `help/index.html` | Static Help & FAQ page (privacy, credits, how scheduling works). Keep in step with features. |
| `manifest.json` | PWA manifest. |
| `icon-192.png`, `icon-512.png` | App icons. `icon-1024.png` is the master art for future app stores. |
| `CNAME` | `zeka.one` for GitHub Pages. |
| `_config.yml` | Tells GitHub Pages (Jekyll) which files NOT to publish. Add every new internal file here. |
| `CLAUDE.md` | Detailed project guide and rules (still accurate; written for Claude, valid for anyone). |
| `HANDOVER.md`, `GEMINI.md` | This handover, and a pointer to it for Gemini tools. |
| `CAPACITOR.md`, `capacitor.config.json`, `package.json` | Plan and config for native iOS/Android apps (never scaffolded). |
| `fetch_tatoeba.py` | One-off script that pulled Tatoeba example sentences. |
| `voice/manifest.json`, `voice/sr/*.mp3` | Published listening clips (empty until Rob approves some). |
| `tools/audio/` | Listening-audio pipeline (`extract.js`, `build.py`, `run-azure.ps1`, review templates, README). |
| `tools/tutor/` | Speaking Practice server (Cloudflare Worker): `src/index.js`, `src/tutor.js`, `test/tutor.test.mjs`, `wrangler.toml`, `setup.ps1`, README. |
| `docs/plans/`, `docs/superpowers/specs/`, `docs/superpowers/plans/` | Dated design and plan documents for the bigger features. |
| `.claude/launch.json` | Local dev server config (`python -m http.server 8080`). |

### Key places inside `index.html` (search by name; line numbers drift)

| Symbol | What |
|---|---|
| `U_SR` (~1275) | The 93 original topic units and their words. |
| `PATH_STAGES_SR`, `PATH_SR` (~1790) | The Conversation Path (4 stages, 30 steps). |
| `SENT_SR`, `READ_SR`, `CLOZE_SR` (~2140, 2380, 2470) | Sentence bank, reading texts, cloze sentences. |
| `VOICE`, `TUTOR_URL` (~2817-2820) | Listening clips state; tutor server URL (empty = Speaking Practice hidden). |
| `firebaseConfig`, `fbLoad`, `_mergeState`, `_fcMerge` | Sign-in, cloud sync and conflict merging. |
| `st`, `getStateData()`, `applyStateData()` | The learner's saved state. |
| `FC_NEW_ORDER_SR` (~3692) | Order in which new words are introduced in flashcards. |
| `fcNext`, `fcDueBreakdown`, `fcBuildSession` | Flashcard scheduler and session building. |
| `ELO`, `pathUnlocked`, `gx()` | Lesson rating, path unlocking, man/woman word forms. |
| `S.*` methods (e.g. `S.openSpeaking`) | Screen navigation and feature entry points. |

## 3. How to deploy

1. Work on a branch, then fast-forward or merge it into `main` and push. Pushing `main` is the deploy (GitHub Pages
   publishes it in 1 to 3 minutes; you can watch the "pages build and deployment" run in the repo's Actions tab).
2. Bump `CACHE` in `sw.js` (`zeka-v88` → `zeka-v89`) for any change users should see. That also shows open tabs a
   "Zeka updated · Tap to reload" pill.
3. Confirm it is live. GitHub's CDN caches HTML for about 10 minutes:
   - `curl -s -D - -o /dev/null "https://zeka.one/?nocache=$(date +%s)"` and check `Last-Modified`;
   - grep the live HTML for a symbol from your change;
   - the Profile screen shows `Build <Last-Modified in UTC>`.
4. Commit messages: imperative summary line plus a short body saying why.
5. **Keep the repo public.** On GitHub's free plan, making it private switches the website off (this caused a 404
   outage in October 2026). If it ever goes private, Pages must be re-enabled by hand in Settings → Pages
   (branch `main`, folder `/`, domain `zeka.one`, Enforce HTTPS).

## 4. Rules that prevent real bugs

- **Data ids are permanent.** Word id = `unit.id * 100 + position`. Never reorder words in a unit, never reuse a unit
  id, append new words at the end. `CLOZE_SR`, `READ_SR` and `SENT_SR` ids are append-only too. Verb flashcards are
  keyed `v_<infinitive>`, so renaming an infinitive orphans the card.
- **Unit id ranges:** topic units 1–93; Conversation Path Stage 1 = 94–101, Stage 2 = 102–109, Stage 3 = 110–115,
  Stage 4 = 116–123. A new stage starts at 124. Path steps reuse existing words by id (`r:[...]`) and list only words
  new to the course in `w`, so check a word is not already in the course before adding it.
- **Add every new word id to `FC_NEW_ORDER_SR`** at a sensible spot, or it is introduced after all ~980 others.
- **Boot order:** `setLang(curLang)` runs at load; anything it or other boot code touches must be declared above it,
  or the app hangs on "Loading…" for everyone.
- **Saved state:** a new `st` field must be added to the `st` defaults, `getStateData()` AND `applyStateData()`, or
  it silently fails to sync. A field that only grows also belongs in `_mergeState`. Never call `save()` while state is
  loading (it can overwrite a newer cloud copy).
- **Sync design:** `fbLoad` takes the copy with the newer `savedAt` as the base and `_mergeState` adds everything
  earned only in the other copy (completed lessons, XP, stars, read texts, achievements, flashcards card by card by
  `last`). A tab back from more than 60 s in the background re-reads the cloud first. This exists because a stale tab
  once wiped Rob's lesson progress.
- **Overlays/sheets** mount through `_overlayHost()` (inside `#scr`), never `document.body`. No CSS `zoom`.
- **Never add a file whose name differs from another only by capital letters** (Rob's Windows PC can't hold both).
- **After every edit, parse every inline `<script>`** (extract each, strip the module `import` line,
  `new Function(body)`) before committing. Edit large blocks with exact-match replacements that fail loudly.

## 5. Testing (there is no test suite for the app)

- Serve the repo: `python -m http.server 8080`, open `http://localhost:8080/?cb=<anything>` (the query string avoids
  the service worker's old copy).
- Enter as guest in the console: `enterGuest('sp')`, then drive features through `S.*` methods and inspect the DOM
  and `st`.
- Check layouts at 390×844 (phone) and 1200×900 (desktop). Say which browser engine you actually tested.
- Harmless console noise: "Transition was skipped/aborted", Google sign-in (GSI/FedCM) messages, blocked
  `navigator.vibrate`.
- The tutor server has real tests: `node --test tools/tutor/test/tutor.test.mjs` (11 pass).

## 6. Features (current)

Flashcards (spaced repetition, the main mode) · Lessons (Conversation Path, 4 stages / 30 steps, plus the 93
original units as always-open Topic packs) · Match · Search/dictionary · Progress · Verbs (118 verbs, present /
past / future) · Cases (7) · Sentences (daily + bank) · Cloze (152 grammar + ~530 vocabulary sentences) · Reading
(8 graded texts) · Listening (hidden until clips are published) · Speaking Practice (hidden until `TUTOR_URL` is set).

**Flashcard scheduling (v2)** lives in `fcNext()`, the single source of truth:
- A forgotten review card gets one short retry, then half its old interval (not a reset).
- Ease falls gently (Again −0.15 once per lapse, Hard −0.10); Good restores it toward 2.5.
- Overdue recall earns credit; intervals cap at 365 days.
- Easy on a new or learning card skips straight to 4 days (`FC_EASY_GRAD`).
- Catch-up mode pauses new words while more than 60 reviews are due; new words otherwise ride on top of a 30-review
  session (up to 10). New words/day can be set to 0 (Pause).
- Each word is asked in one direction per day; a new word's English→Serbian card comes on a later day than its
  Serbian→English one.
- A word in two units with the same meaning uses one card (`_fcTwinHidden`); a "new" card for a word already met is a
  recall test, not the new-word intro (`fcSeenBefore`).

**Lesson ELO:** a word the learner has not learned yet counts as a question at their own level; every right answer
earns at least +1.

**Man/woman forms:** written `{m|f}` in the data (`Žele{o|la} bih`), resolved by `gx()` from `st.gender`
(m / f / b = both). The first path step asks which to use; Profile can change it.

## 7. Serbian content rules

- Get every new batch of Serbian (sentences, conjugations, glosses, wrong options) independently reviewed before
  shipping. All four path stages were reviewed this way.
- The usual failure is a "wrong" option that is also correct: perfective present for habits ("Uvek zaboravim
  ključeve"), present for planned future ("Vidimo se sutra"), short clitics ("Verujem ti"), plural accusatives.
  Write items so the sentence itself rules alternatives out.
- Clitic order: "Ja ću se buditi", never "Ja ću buditi se".
- Standard ekavian Serbian, never Croatian/Bosnian vocabulary (hleb not kruh, voz not vlak, hiljada not tisuća).
- Tatoeba sentences (`SENT_SR` ids 100+, CC BY 2.0 FR) carry `tt:[srId,enId]` and must keep their "Tatoeba #id"
  credit. The word-frequency order uses hermitdave FrequencyWords (OpenSubtitles, CC BY-SA 4.0).
- Judgment calls Rob accepted (keep unless he says otherwise): *sa mlekom / sa Anom* (not *s*), *Onako* for "so-so",
  *Sporije, molim vas*, *Koliko je?* for the bill, lower-case *vi*, *Čime se baviš?*, *radim od kuće*, *novac*,
  *učitelj*, *flaša*, *idite kod lekara*, *komšija*.

## 8. External services and credentials

**No key, password or token belongs in a file, a commit or a chat.** Rob enters keys himself through hidden-input
prompts in the setup scripts; they go straight into the service as secrets.

| Service | Used for | Where the secret lives | Status |
|---|---|---|---|
| GitHub (`robgilmore26`) | Code + hosting | Rob's account | Live |
| Firebase `zeka-4329b` | Sign-in, saved progress | Firebase console (Rob's Google account) | Live |
| Umami Cloud | Anonymous usage stats | Umami account | Live |
| Cloudflare Worker `zeka-tutor` | Speaking Practice server | Cloudflare secrets: `ANTHROPIC_API_KEY`, `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`, `ALLOWED_EMAILS` | Code ready, **not deployed** |
| ElevenLabs | Tutor speech-to-text (`scribe_v2`) and voice (`eleven_v3`, voice "Ivan - Deep Serbian & Croatian (Balkan)") | Cloudflare secret | Waiting on setup |
| Anthropic API | Tutor brain (`claude-haiku-5-5`, replies capped at 160 tokens) | Cloudflare secret | Waiting on setup. If you switch the tutor to another model, change `tools/tutor/src/index.js` and the prices in `SP_PRICE`. |
| Azure Speech | Listening clips, voice `sr-RS-NicholasNeural` | Typed into `tools\audio\run-azure.ps1` (hidden input) | Resource not created yet |

**Speaking Practice in short:** the app records a turn (hold-to-talk) and posts it with the user's Firebase ID
token to the Worker; the Worker only accepts verified tokens whose email is in `ALLOWED_EMAILS`, transcribes, asks
the model (tutor prompt in `tools/tutor/src/tutor.js` `TUTOR_PROMPT`, Rob's wording), converts any Cyrillic to Latin,
and voices only the Serbian lines (lines starting `EN:` are English support, shown lighter). Sessions and a
corrections log live in `st.speak`; the 5 newest corrections are fed into each new session.

## 9. Open threads (as of 2026-12-16)

1. **Switch on Speaking Practice.** Rob needs to: make a free Cloudflare account, install Node.js LTS, update his PC
   copy, run `powershell -ExecutionPolicy Bypass -File tools\tutor\setup.ps1` from the repo folder, and send the
   printed `…workers.dev` address. Then set `TUTOR_URL` in `index.html` to it, bump `sw.js`, deploy. The first real
   session is the first real test (the real APIs were never called from the build environment); iPhone Safari
   autoplay is untested (each line has a ▶ Play button as a fallback).
2. **Listening audio.** Create the Azure Speech resource; run `tools\audio\run-azure.ps1` on the PC (A1 + verbs
   first); Rob reviews in `tools/audio/staging/review.html`; publish approved clips to `voice/`. Details in
   `tools/audio/README.md`.
3. **Rob's PC copy** may show the two old icon files as modified: if `git status` lists only those, run `git fetch`
   then `git reset --hard origin/main` once. On his PC, never `git add -A` blindly.
4. **GitHub tidy-up clicks left for Rob:** delete the merged branch `path-stage4`; set the repo description ("Zeka,
   free app for learning Serbian") and website (https://zeka.one). Other repos (Arbitrage → rename `mental-math`,
   Daily-fantasy, nano-agent-wallet, nanoroute: archive; Polling: description) are unrelated to Zeka.
5. **QA:** Rob's Grok bot tests from paste-ready markdown briefs (P0/P1/P2 items with steps, viewport, guest auth,
   expected build stamp, known console noise). No brief has been sent yet for the recent flashcard and path work.
   A throwaway Firebase account `qa-grok@zeka.one` exists; Rob may delete it.
6. **Parked:** paid plan (needs leaving GitHub Pages and server-side gating first, since the whole course ships inside
   `index.html`); native apps (Capacitor configured, `npx cap add ios/android` never run; see `CAPACITOR.md`).
7. **Possible next content:** a Stage 5 of the Conversation Path (unit ids from 124), with independent Serbian review.

## 10. Recent history (newest first)

- Speaking Practice voice tutor built (hidden until the server is set up).
- Easy on a new/learning flashcard now skips the learning steps.
- Repo tidy-up: duplicate icons removed, internal files kept off the website.
- Conversation Path Stages 1–4 (30 steps) built and reviewed; past-tense cards follow the man/woman setting.
- Fixes: words wrongly marked "new", lessons only taking ELO away, Profile tab dead on slow networks, progress lost to
  stale tabs (merge sync + recovery), same-words-every-day in flashcards, iOS status-bar haze, lesson-complete
  screen layout.
- Flashcard scheduling v2 and catch-up mode (October 2026).

`git log` on `main` has the full record, with a "why" in each commit body.
