# GolfFinderUW — progress report

A UW student can post a tee time, check the weather, and show interest in playing at that time.

## Who this is for

We are focusing on UW student golfers whose friends are not free for a particular round. This includes club members who want to play outside the scheduled meetup. The meetup gives them a regular place to play, while our app helps them find interest in another course and time. Each card puts the course, date, time, rain chance and interest count together, so students can compare plans without searching through a group chat.

Weather helps a student decide whether that time works for them. For example, someone might skip a round with a 70% chance of rain and look for another time. This is an example of a decision, not a saved forecast value.

## Team flow diagram

![Team browse and API flow](HW6/screenshots/team-flow.jpg)

The flow for one browse-page request, from the user opening the page through the GolfCore and Open-Meteo lookups to the rendered card. The left margin traces the failure paths: a GolfCore failure or an unknown course leaves no coordinates, so the card renders without a forecast.

The drawing follows the browse-page request. Roger's prep explains how the interest button changes the interests.json records that this page reads.

## What works now

The local prototype runs end to end. A browser session identifies each student, and interest records are saved to `data/interests.json` with the P2 keys `interestId`, `postId` and `studentId`. The count on each card is calculated from those records rather than stored separately, and an open page picks up changes within two seconds without a reload.

GolfCore and Open-Meteo are connected in [api.py](api.py). Each card shows the course's city and the chance of rain at the tee time's hour, and falls back to "Weather unavailable" when the forecast cannot be reached.

Six automated checks pass in [tests/test_interest.py](tests/test_interest.py): saved interest survives a restart, two sessions stay separate, and the app handles missing files, broken JSON, invalid posts and missing form tokens. A browser check on November 24 confirmed posting through the form, adding and removing interest, and a second open page updating on its own.

These checks passed again on November 28. They run offline, so they do not verify the live API responses. A separate live check that day found Jefferson Park through GolfCore, but the forecast returned unavailable. The forecast should be checked again before the demo.

![Posting a tee time through the temporary manual form](HW6/screenshots/01-post-form.png)

![Both posted tee times with their city, chance of rain, and interest count](HW6/screenshots/02-posted-tee-times.png)

![Interest added, so the count rises to 2 and the button becomes "Remove interest"](HW6/screenshots/03-interest-added.png)

![Interest removed, so the count drops back to 1 and the button becomes "I'm interested"](HW6/screenshots/04-interest-removed.png)

## What's left for P3 (most important first)

First, check the live weather lookup again and confirm the GolfCore key setup before the December 4 user test. The fallback keeps a post visible, but a working forecast is important to the weather comparison.

Next, finish the date-based browse page and connect each post to a courseId. Students enter a tee time they found on a course booking page. GolfCore supplies course information and Open-Meteo supplies weather; the app does not verify that a booking is available.

We also need a simple way to explain where to meet and show a delay or cancellation update. We plan to work this out on the post itself without asking people to publish phone numbers, email addresses or real student IDs. This is not implemented yet, so an interest count does not currently confirm a group plan.

Then run the three user tests, record what confuses people, and fix the clearest problems. Also check past posts, error messages and simultaneous changes to saved data. The planned file responsibilities are in HANDOFF.md. We still need to compare this list with the full P3 rubric.

The four screenshots are our HW6 demonstration. A final recording can be made after the P3 browse page is ready.

## Design decision since P2

We use a browser session to identify each student instead of building accounts. It keeps the interest feature small while still letting two different browsers hold separate interests: a second click removes that session's existing record, and the count is calculated from the records rather than saved as a separate number. Tabs in the same browser share one identity, which is an accepted limit for this version.

We kept "I'm interested" because it lets someone say they might play before making a firm plan. It does not reserve a tee time or confirm attendance. A second click removes that interest. The current page uses one interest button rather than separate "Join" and "I'm interested" actions.

## Data model changes since P2

studentId is now a random ID for a browser session, not a real UW student ID. We do not use students.json or save student names or personal contact details. Counts represent browser sessions rather than verified people. The studentId field in a post identifies the poster's browser, and the same field in an interest identifies the interested browser.

Interests keep the P2 keys interestId, postId and studentId. The temporary posting form saves courseName directly in each post instead of courseId. Cached courses use courseName, name, city, lat and lng. We dropped the address field because the course response used here does not supply it. We need to connect posts to courseId when we finish the browse page.

## Test plan

We plan to recruit three UW student golfers at the UW Golf Club range meetup on Friday, December 4, 2026. We want a relatively new golfer, a club regular, and someone who often cannot find a friend free at the same time. These are the three tester profiles we plan to recruit; the participants are not confirmed yet.

The new golfer will help us check whether the card and rain chance are easy to understand. The club regular will help us check whether posting a round outside the meetup adds value. The student with scheduling problems will help us check whether a specific time and interest count make finding a round easier.

We will ask each person to find a round they would consider, explain how the weather affects their choice, and add and remove interest. We will also ask what they expect to happen after expressing interest. We plan to use December 5 and 6 for changes before P3 is due.
---

The personal prep files are [Roger's prep](cc2_prep_rt.md) and [Won's prep](cc2_prep_wk.md). The implementation is shared on the `roger/hw6-interest` branch; ownership and integration details are in [HANDOFF.md](HANDOFF.md).
