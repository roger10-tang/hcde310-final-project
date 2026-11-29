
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
We're building GolfFinderUW for UW student golfers whose friends are not free for a particular round, including club members planning rounds outside the regular meetup. The course, tee time, rain chance and interest count appear together so students can compare specific plans without searching a group chat.

Students can:
- Browse golf courses and student-posted tee times.
- Post a tee time they found on a golf course booking website.
- Tap "I'm interested" to show interest in joining a round.
- See updated interest counts from other students.
- Enter a course name, date and time in the posting form.
- Post only a future date and time.
- Express or remove interest once through a browser session.

We use:
- GolfCore Course Data API for golf course names and locations.
- Open-Meteo Forecast API for hourly precipitation probability.
- Flask and JSON files to manage student-posted tee times and interests.

GolfCore provides course information, not live tee time availability. Open-Meteo provides weather forecasts, not tee time information.

The final interface does not need a course filter or rain-chance sorting.

For this prototype, studentId is a random browser session ID, not a real UW student ID. We do not use students.json or save student names, phone numbers, email addresses or other personal contact details. Counts represent browser sessions, not verified individual people. The same session ID identifies the poster. Tapping "I'm interested" again removes that session's interest. Duplicate tee-time posts for the same course, date, and time are not allowed.

"I'm interested" expresses an initial willingness to play. It does not reserve a booking or confirm attendance. The current interface has one interest action. Students enter tee times they found elsewhere; GolfCore supplies course information rather than live booking availability.

The current post stores courseName. The course cache stores courseName, name, city, lat and lng. We dropped the address field from the P2 sketch because it is not returned by the response used here. Interests keep interestId, postId and studentId.

GolfCore failures should not prevent manually posted tee times from appearing. Without course coordinates or a forecast, show "Weather unavailable."

## Left for P3

Finish the date-based browse page, connect posts to courseId, handle past posts, and check the live forecast and API key setup. Agree on a simple meeting-point and delay or cancellation update on the post without public contact information. Meeting arrangements are not implemented yet.

The planned file responsibilities are in HANDOFF.md. We plan to test with a relatively new golfer, a club regular, and a student who often cannot find a friend free at the same time. The actual participants still need confirmation.

## Not decided yet
- Whether a later version needs accounts; the current prototype uses anonymous browser sessions.
- The meeting-point and delay or cancellation update design.
- Final details of the interface and additional features.

## Wrap up
When we say "wrap up": add an entry to ai_use.md with the date and the files and functions you wrote or changed, one line each, starting with "AI draft: check me." Leave "Reflection:" blank. Suggest a commit message. Don't commit until we say yes.
