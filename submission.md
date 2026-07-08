# Mixtape Bug Hunt — submission.md

> Fixes #1, #4, and #5 (of the five open issues). Issues #2 and #3 were not attempted —
> see the note on Issue #3 in "Baseline test run" below for why #3 was set aside rather
> than silently ignored.

---

## AI usage

I worked with Claude throughout this project as a navigation and debugging partner, not as
a code generator handed the five issue descriptions to solve blind. The workflow the brief
recommends — read first, form a hypothesis, verify by running code, then fix — is exactly
how each bug was worked, and I'll describe where AI helped and where I had to verify or
correct it myself.

**Codebase orientation (Milestone 1).** I had Claude read every file in the repo — `app.py`,
`models.py`, all four route files, all five service files, the seed script, and the existing
tests — before looking at any issue in detail, and summarize what each file was responsible
for. This is the "file summary" pattern the brief suggests. It correctly identified the
routes-delegate-to-services pattern and, while reading `notification_service.py`, directly
noticed the asymmetry between `add_to_playlist()` (which calls `create_notification()`) and
`rate_song()` (which doesn't) — before Issue #4 was even being actively investigated. I
verified this by reading the file myself and confirming there was genuinely no other call
site for `create_notification()` related to ratings anywhere in the codebase.

**Running the existing test suite as ground truth.** Rather than trust file-reading alone,
I had Claude run `pytest tests/` early, which immediately confirmed (independent of any
hypothesis) that `test_streak_increments_on_sunday` and both playlist tests were failing —
giving concrete, reproducible evidence for two of the three bugs before any manual
reproduction work started.

**Where the AI's investigation was inconclusive and got set aside (Issue #3).** While
orienting on `search_service.py`, Claude formed a hypothesis that the `outerjoin` to
`song_tags` would produce duplicate rows for songs with multiple tags, and initially expected
that hypothesis to fully explain Issue #3. When actually tested — running real search queries
against the seeded multi-tag songs and even running the existing `pytest` suite — **no
duplication occurred**, and the existing search tests all passed. Claude verified this
directly with several tools (raw SQL row counts vs. ORM query results, testing via the Flask
test client, running the actual test suite) rather than asserting the hypothesis was correct
anyway. This is a case where the AI's first read of the code pointed at something plausible
but the verification step didn't confirm it, and rather than force a fix for an
unconfirmed cause, we explicitly scoped Issue #3 out of this submission and documented the
discrepancy honestly instead of guessing further.

**An unrelated bug found only through verification, not code-reading.** While reproducing
Issue #5 by calling the actual `POST /playlists/<id>/songs` endpoint (not just the service
function directly), we hit a real 500 error — `add_to_playlist()`'s use of
`playlist.songs.append(song)` doesn't populate the required `position` column. Reading the
code alone wouldn't have surfaced this; it only appeared by actually running the endpoint
end-to-end. This isn't one of the five listed issues, so it wasn't fixed, but it's noted in
the reproduction notes rather than silently worked around without disclosure.

**Fix verification, not just fix generation.** For each of the three bugs fixed, after
identifying the root cause together, I had Claude write and run verification scripts before
committing — re-running the original reproduction to confirm the fix worked, then
deliberately testing boundary conditions (a Sunday landing on a *reset* rather than an
*increment*, self-rating vs. friend-rating, empty and single-song playlists) rather than
only checking the reported scenario. The single-song playlist case is a good example of
verification catching something neither the bug report nor a first read of the code called
out: it turned out to be a more severe symptom than the reported bug (empty list, not just
one song short), and it was found only by deliberately testing a boundary the milestone
prompted us to check, not by the original hypothesis.

---

## Codebase Map

### Main files and their roles

**`app.py`** — Flask app factory. Creates the Flask app, configures SQLAlchemy (SQLite by
default), registers four blueprints (`songs`, `playlists`, `users`, `feed`), and calls
`db.create_all()`. No business logic lives here.

**`models.py`** — 7 SQLAlchemy models: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`,
`Playlist`, `Notification`, plus three association tables: `friendships` (symmetric
many-to-many, both directions inserted explicitly), `song_tags` (plain many-to-many), and
`playlist_entries` (many-to-many *with extra columns* — `position`, `added_by`, `added_at`
— so playlist order is explicit, not insertion order).

**`routes/`** — one blueprint per resource (`songs.py`, `playlists.py`, `users.py`,
`feed.py`). Every route follows the same shape: parse/validate the request, call exactly
one service function, translate the result (or a `ValueError`) into a JSON response. No
business logic lives in routes — it's a strict thin-controller pattern.

**`services/`** — where all real logic (and all five bugs) lives:
- `streak_service.py` — `record_listening_event()` creates a `ListeningEvent` and calls
  `update_listening_streak()`, which compares `today.date()` vs `last_listened_at.date()`
  to decide: same day → no-op, +1 day → increment, otherwise → reset to 1.
- `feed_service.py` — `get_friends_listening_now()` filters `ListeningEvent` rows for a
  user's friends where `listened_at >= now - RECENT_THRESHOLD` (a rolling window, not a
  calendar-day filter), dedupes to one entry per friend (most recent), and returns them.
- `search_service.py` — `search_songs()` does an `outerjoin` from `Song` to the `song_tags`
  association table, filters on `title`/`artist` via `ilike`, and returns matches. The join
  to `song_tags` isn't used for anything in the filter — its only apparent purpose is
  contributing tag names via the `Song.tags` relationship later.
- `notification_service.py` — `create_notification()` is the single shared helper for
  writing a `Notification` row. `add_to_playlist()` calls it after appending a song.
  `rate_song()` saves/updates a `Rating` row and commits, with no call to
  `create_notification()` anywhere in the function.
- `playlist_service.py` — `get_playlist_songs()` queries `Song` joined to
  `playlist_entries`, ordered ascending by `position`, then returns `song.to_dict()` for
  `songs[:-1]`.

### Data flow — a user rates a song

`POST /songs/<song_id>/rate` (`routes/songs.py::rate`) parses `user_id`/`score` from the
JSON body → calls `notification_service.rate_song(user_id, song_id, score)` → that function
validates the score range, loads the `Song` and `User`, checks for an existing `Rating`
(unique per user+song via a DB constraint), creates or updates it, commits, and returns the
`Rating`. The route serializes it via `rating.to_dict()`. Notably, this path **never
touches `Notification`** — contrast with `add_to_playlist()` in the same file, which
explicitly calls `create_notification()` as its last step. This asymmetry is the root of
Issue #4.

### Patterns noticed

- Every route is a thin controller — parse input, call one service function, map
  `ValueError` → 4xx JSON response. All business logic and all state mutation happens in
  `services/`, which makes tracing any bug a matter of finding the one service function the
  route delegates to, not searching across files.
- `services/notification_service.py` centralizes notification creation in one helper
  (`create_notification()`), but nothing enforces that every user-facing action which
  *should* notify someone actually calls it — that's a structural gap, not a typo, and it's
  exactly what Issue #4 exposes.
- The project ships a `tests/` directory with pre-written tests that already encode the
  *intended* correct behavior for several of the bugs (e.g. `test_streak_increments_on_sunday`,
  `test_playlist_returns_all_songs`) — running the suite before touching any code is a fast
  way to confirm which bugs are real and reproducible.

---

## Baseline test run (before any fixes)

`pytest tests/` → **3 failed, 10 passed**:

- `tests/test_streaks.py::test_streak_increments_on_sunday` — **FAILED** (maps to Issue #1)
- `tests/test_playlists.py::test_playlist_returns_all_songs` — **FAILED** (maps to Issue #5)
- `tests/test_playlists.py::test_playlist_returns_songs_in_order` — **FAILED** (maps to Issue #5)
- All `tests/test_search.py` tests **passed**, including one whose own comment claims
  "bug causes it to be 3" — Issue #3 is being set aside for now (not one of the three bugs
  targeted in this submission) and is noted here only because it's a genuine discrepancy
  worth flagging rather than a bug we're claiming to have solved.

## Bugs targeted in this submission

This submission fixes **Issue #1** (streak), **Issue #4** (missing rating notification),
and **Issue #5** (last playlist song hidden). Issues #2 and #3 are not attempted here.

---

## Reproductions (Milestone 2 — before any code changes)

### Issue #1 — streak resets on Sunday

**How I reproduced it:** Directly isolated `update_listening_streak()` in a Python shell
(rather than firing HTTP requests) so I could control the exact datetimes involved, since
the real bug only manifests on an actual Sunday and today isn't one. Set a test user's
`listening_streak = 12` and `last_listened_at` to a confirmed Saturday
(`2026-07-04`, `weekday() == 5`), then called `update_listening_streak(user, sunday)` with
`sunday = 2026-07-05` (`weekday() == 6`) — a genuine one-day gap.
- **Result:** streak dropped from 12 to **1**, instead of incrementing to 13.
- **Sanity check:** calling it again with a Monday datetime afterward correctly incremented
  the (now-reset) streak from 1 to 2 — which matches kenji's own report almost verbatim
  ("Listening again on Monday bumped it to 2"), confirming this is the exact mechanism the
  reporter experienced, not a coincidence.

### Issue #4 — no notification when a friend rates your song

**How I reproduced it:** Used the real seeded data — nova and darius are friends, and nova
shared "Midnight Drive." Via the Flask test client: checked `GET /users/<nova_id>/notifications`
first (baseline count = 1, from a pre-seeded playlist-add notification), then called
`POST /songs/<midnight_drive_id>/rate` as darius with a 5-star score, then re-checked
nova's notifications.
- **Result:** the rating call succeeded (`201`, a real `Rating` row returned with an id), but
  nova's notification count stayed at **1** — no `song_rated` entry was ever created.
- **Contrast:** directly invoking the notification helper the way `add_to_playlist()` does
  (for the working case) does add a new entry and the count goes to 2 — confirming the
  `create_notification()` helper itself works fine; `rate_song()` simply never calls it.

### Issue #5 — last playlist song never shows up

**How I reproduced it:** Used the real seeded "Friday Energy" playlist (darius's playlist,
matching the actual bug reporter's playlist name) via the Flask test client.
`GET /playlists/<friday_energy_id>/songs` returned **count = 6**, while the playlist's true
song count (via the `Playlist.songs` relationship directly) is 7 — the 7th song
("Harlem Renaissance", the most recently added / highest `position`) was missing on the very
first fetch, no extra steps needed to see the core bug.
- **Extra step (matching the reporter's full story):** I then added a new song
  ("Still Waters") to the same playlist and re-fetched. **Note:** the actual
  `POST /playlists/<id>/songs` endpoint currently crashes with a 500
  (`IntegrityError: NOT NULL constraint failed: playlist_entries.position`) — a separate,
  undocumented bug in `add_to_playlist()`'s use of `playlist.songs.append(song)`, which
  doesn't populate the required `position` column. This isn't one of the five listed issues
  and isn't being fixed here, but it blocked completing this reproduction step through the
  real endpoint, so I inserted the new entry directly via the ORM with an explicit
  `position`, mirroring exactly how `seed_data.py` adds playlist entries.
- **Result after the add:** count returned to 7, but now "Harlem Renaissance" (previously
  hidden) appeared, while "Still Waters" (the newly added song, highest position) became
  the hidden one — exactly matching darius's report: *"the previously-missing song suddenly
  appeared — and her new song became the missing one."*

---

## Root Cause Analysis entries

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** See the "Reproductions" section above — isolated
`update_listening_streak()` with a controlled Saturday → Sunday transition
(`2026-07-04` → `2026-07-05`, a confirmed one-day gap), which dropped a streak of 12 to 1
instead of incrementing to 13.

**How I found the root cause:** Only one file is involved — `services/streak_service.py`.
The docstring on `update_listening_streak()` states the rule plainly: "If the user listened
yesterday: streak increments by 1." Reading the actual increment branch line by line, the
condition was `days_since_last == 1 and today.weekday() != 6`. The `days_since_last == 1`
half matches the docstring; the `and today.weekday() != 6` half doesn't correspond to
anything the docstring describes at all — there's no mention of weekdays mattering for the
increment case. That mismatch between stated intent and actual condition, combined with
`weekday() == 6` being Sunday in Python, was the moment I was confident I'd found the exact
cause rather than just a suspicious area — the reproduction (fails specifically and only on
Sunday) then confirmed it.

**The root cause:** Python's `datetime.weekday()` returns `6` for Sunday. The increment
branch of `update_listening_streak()` required `days_since_last == 1 AND
today.weekday() != 6` to increment the streak. On every Sunday, `today.weekday() != 6`
evaluates to `False`, so the `and` makes the whole condition `False` even when the user
listened on consecutive days — the code falls through to the `else` branch and resets the
streak to 1 instead of incrementing it. The bug is not in date-difference math
(`days_since_last` was computed correctly) — it's an extra, unjustified condition tacked
onto the increment branch that has nothing to do with detecting consecutive days.

**My fix and side-effect check:** Removed the `and today.weekday() != 6` clause entirely, so
the increment branch is just `elif days_since_last == 1:`. This is the smallest possible
fix — it changes only the increment condition and touches no other branch. Side effects
checked: (1) re-ran the original reproduction — Sunday now correctly increments 12→13, and a
following Monday correctly continues to 14; (2) confirmed the same-day no-op path is
unaffected (listening twice in one day still leaves the streak unchanged); (3) specifically
verified the *reset* path still works correctly even when the reset lands on a Sunday (i.e.
a skipped day followed by a Sunday listen still resets to 1, not just any Sunday listen
skipping the reset) — this confirms the fix is scoped to the increment condition only, not
a blanket "ignore weekday" change; (4) ran the full `pytest tests/` suite:
`test_streak_increments_on_sunday` now passes, and the two pre-existing failures in
`test_playlists.py` (Issue #5, not yet fixed) are unchanged — no new failures introduced.

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** See the "Reproductions" section above — darius (nova's friend)
rated nova's song "Midnight Drive" via `POST /songs/<id>/rate`; the rating saved
successfully (`201`, real `Rating` id returned), but `GET /users/<nova_id>/notifications`
stayed at its baseline count with no `song_rated` entry.

**How I found the root cause:** Both the working and broken paths live in the same file,
`services/notification_service.py`, which made comparison direct. `add_to_playlist()` ends
with an explicit `create_notification(...)` call guarded by
`if song.shared_by != added_by_user_id`. Reading `rate_song()` top to bottom — validate
score, load song, load rater, find-or-create the `Rating`, commit, return — there is no
call to `create_notification()` anywhere in the function, and no other function calls it on
rating's behalf either (confirmed by searching the file for every call site of
`create_notification`; only `add_to_playlist()` calls it). The moment of confidence wasn't a
typo or an off-by-one — it was confirming the call is simply **absent**, which matches the
brief's own hint that this bug is architectural, not a small mistake in existing logic.

**The root cause:** `rate_song()` correctly persists the `Rating` row (create or update,
committed to the database), but the function never calls `create_notification()` — the
single shared helper every other user-facing action uses to notify someone. The rating
subsystem was implemented without wiring it into the notification pattern that
`add_to_playlist()` already established in the same file. There's no broken condition to
fix — the step is just missing.

**My fix and side-effect check:** Added a `create_notification()` call immediately after the
rating commit, using `notification_type="song_rated"` and a body message following the same
style as the playlist one. I reused the exact same self-action guard as `add_to_playlist()`
(`if song.shared_by != user_id`) so a user rating their own shared song doesn't notify
themselves — this wasn't explicitly requested in the bug report, but it's the established
pattern in this file and skipping it would have been an inconsistency, not a simplification.
Side effects checked: (1) re-ran the original reproduction — a `song_rated` notification now
appears with the correct rater, song title, and score; (2) confirmed self-rating your own
song still produces no notification (count unchanged); (3) confirmed re-rating an
already-rated song (the `existing` branch, which updates rather than inserts) still commits
successfully and creates a fresh notification rather than crashing — I considered whether a
re-rate should instead update the existing notification, but the bug report only asks for a
notification to exist at all, so I kept the same "always notify" behavior `add_to_playlist()`
uses rather than inventing new semantics; (4) ran the full `pytest tests/` suite: 11 passed,
the same 2 pre-existing failures in `test_playlists.py` (Issue #5) are unchanged — no new
failures introduced.

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** See the "Reproductions" section above — `GET
/playlists/<friday_energy_id>/songs` returned `count = 6` on the very first fetch, while the
playlist's true song count (via the `Playlist.songs` relationship directly) was 7. Adding an
8th song and re-fetching showed the previously-hidden 7th song ("Harlem Renaissance") appear
while the new 8th song ("Still Waters") became the hidden one — exactly matching darius's
report that adding a song "frees" the previous one and hides the new one instead.

**How I found the root cause:** One file, `services/playlist_service.py`. The docstring for
`get_playlist_songs()` says "This function returns all songs in the playlist," and the
query itself is correct — it joins `Song` to `playlist_entries` and orders ascending by
`position`, which is the right way to get playlist order. The mismatch was in the very last
line: `return [song.to_dict() for song in songs[:-1]]`. Since the songs are ordered
ascending by position, `songs[-1]` is always the highest-position entry — the most recently
added song. The moment of confidence was realizing this isn't a query bug at all (the SQL
correctly returns every song) — it's a slice applied to the query's result, dropping the
correct output's final element after the fact.

**The root cause:** The function fetches every song in the playlist correctly, ordered by
`position` ascending, but then returns `songs[:-1]` instead of `songs` — silently discarding
the last element of the list, which (because of the ascending order) is always the most
recently added song. This explains both halves of the bug report: it's always exactly one
song missing (a fixed-size slice, not a query filter), and it's always the newest one
(because of the sort order), and adding another song "frees" the previous last song because
the new song becomes the new `songs[-1]` that gets dropped instead.

**My fix and side-effect check:** Removed the `[:-1]` slice entirely — `songs[:-1]` →
`songs`. This is the minimal fix: the query and ordering were already correct, so nothing
else needed to change. Side effects checked, focused on the boundary conditions the
milestone specifically calls out: (1) re-ran the original reproduction — "Friday Energy" now
returns all 7 songs, including "Harlem Renaissance"; (2) tested an **empty playlist** —
still correctly returns `[]` with no error (slicing an empty list was never the problem, so
this was unaffected either way, but worth confirming); (3) tested a **single-song
playlist** — before the fix this case was actually *more* broken than the reported N-1
symptom: `[:-1]` on a 1-item list returns an empty list, so a brand-new playlist with one
song would have shown as completely empty, not "missing one of several." After the fix it
correctly returns that one song; (4) ran the full `pytest tests/` suite: all 13 tests now
pass, including both tests that were previously failing for this issue
(`test_playlist_returns_all_songs`, `test_playlist_returns_songs_in_order`) — no new
failures introduced anywhere.

----

## Commit history

   ![git log --oneline showing three fix commits](git_screenshot.png)
