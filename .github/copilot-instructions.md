
# Context for Copilot

## Who we are
We're a pair of design students in HCDE 310, learning Python and Flask.

## How we work with AI (Stage 4: spec first)
- Don't write specs or checks for us. Before writing code, ask us for what it should do, its inputs and outputs, and 2 or 3 checks, then wait for our answer. After we write them, you may point out what's missing.
- Build in small pieces. Before you change files, tell us which ones. Don't commit.

## How we like to work
- Explain code in beginner-friendly language.
- Work on one small feature at a time.
- Explain what each file and function does.
- Don't change multiple files without telling us first.

## Our project
GolfFinderUW is for UW student golfers whose friends are not free for a particular round, including club members planning rounds outside the regular meetup. The course, tee time, rain chance and interest count appear together so students can compare specific plans without searching a group chat. The weather is the main reason to open the app: someone might skip a round with a 70% chance of rain and look for another time.

What a student can do today, all on one page:
- Post a tee time they found on a golf course booking website, by typing a course name, date and time into the form.
- See every posted tee time with the course's official name and city from GolfCore, the date and time, the chance of rain at that hour, and how many students are interested.
- Tap "I'm interested" to add their interest, and tap the same button again to remove it.
- Watch interest counts and recruitment status update every two seconds.
- Close or reopen recruitment for a tee time you posted.

We use:
- GolfCore Course Data API for course names, cities and coordinates.
- Open-Meteo Forecast API for hourly precipitation probability.
- Flask and JSON files for student-posted tee times and interests.

GolfCore provides course information, not live tee time availability. Open-Meteo provides forecasts, not tee times. Students supply the tee times themselves. GolfCore requires an API key as of December 4, 2026; it goes in `.env` as `GOLFCORE_API_KEY`, copied from `.env.example`, and `app.py` reads it with python-dotenv.

## How the code is laid out
- `app.py` — `create_app()` builds the app. Routes: `GET /` (the page), `POST /posts` (the posting form), `POST /posts/<post_id>/interest` (add or remove this session's interest), `POST /posts/<post_id>/recruitment` (organizer closes or reopens recruitment), `GET /counts` (JSON counts and status for the page to poll).
- `api.py` — `find_course()` returns a course dict, `MISSING` when GolfCore has no such course, or `None` when GolfCore could not be reached. `rain_chance()` returns a percent for the tee time's hour, or `None`.
- `templates/index.html` — the page. `static/counts.js` — polls `/counts` every two seconds.
- `data/tee-times.json`, `data/interests.json`, `data/courses.json` — saved records and the course cache. `data/.session-key` holds the local Flask session key. Keep `data/`, `.venv/` and `.env` local; never commit them.
- `tests/test_app.py` — eight checks covering saved interest, separate sessions, storage and input failures, form tokens, and organizer recruitment controls. `conftest.py` sets `GOLFFINDER_OFFLINE=1`, so the tests never reach the network and spend no API quota.

## Rules in the code, please keep them
- Interest counts are calculated from the saved interest records. Never save a second independent count in a post.
- All POST forms send the session's `formToken` as a hidden input and the request is rejected without it.
- A failed GolfCore or Open-Meteo lookup never hides a posted tee time. Without coordinates or a forecast, show "Weather unavailable."
- A found course, and a name GolfCore says it does not have, are both remembered in `courses.json`, so the free quota is spent once per course instead of on every page load. An unreachable GolfCore is not cached, so it is tried again.
- Unreadable or unwritable saved data returns 503 and is left alone rather than overwritten.
- A post is rejected when the course name is empty or longer than 120 characters, when the date and time are not a valid local time, when the tee time is in the past, or when the same course, date and time is already posted.

## Our data model
`studentId` is a random browser session ID for this prototype, not a real UW student ID. We do not use `students.json` and we do not save names, phone numbers, email addresses or other personal contact details. Counts represent browser sessions, not verified individual people, and tabs in the same browser share one identity. The same session ID identifies the poster.

A post stores `postId`, `courseName`, `studentId`, `date`, `time` and an optional `closed` flag. Older posts start with recruitment open. An interest stores `interestId`, `postId` and `studentId`. A cached course stores `courseName`, `name`, `city`, `lat` and `lng`. We dropped the `address` field from the P2 sketch because the course response we use does not return it.

"I'm interested" expresses an initial willingness to play. It does not reserve a booking or confirm attendance. There is one interest action, not separate "Join" and "I'm interested" buttons.

## Where the project stands
We tested with three UW student golfers. The results are in `P3/testing.md`.

These things from our earlier plan were not built, and `P3/README.md` lists them as next steps. Don't assume they exist:
- There is no date-based browse page and no date filtering. The one page shows every post, past ones included.
- Posts still store `courseName`, not `courseId`.
- There is no course picker. A student types a course name, and `find_course()` searches Seattle only, so nearby courses are not found.
- There is no meeting-point note and no delay or cancellation update, so an interest count does not confirm a group plan.
- There is no messaging, there are no accounts, and the app is not deployed. It runs locally on http://127.0.0.1:5050.
- The automated checks use offline stand-ins, so they do not verify live API responses.

## Not decided yet
- Whether a later version needs accounts; the current prototype uses anonymous browser sessions.
- The meeting-point and delay or cancellation update design.
- Whether a student picks a course from a list instead of typing a name, and how to cover courses outside Seattle.

## Wrap up
When we say "wrap up": add an entry to the current `ai_use.md` (`P3/ai_use.md`) with the date and the files and functions you wrote or changed, one line each, starting with "AI draft: check me." Leave "Reflection:" blank. Suggest a commit message. Don't commit until we say yes.
