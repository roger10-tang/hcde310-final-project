# HW6 AI Use

[Course AI Use Card](https://canvas.uw.edu/courses/1959879/pages/ai-use-card)

This covers our AI use since P2 (submitted 2026-11-22).

## Won

AI draft: check me. 2026-11-26 — Claude Code (Opus): read every file in the repo and explained what each one does, then checked the repo against the HW6 criteria. No project files changed.

AI draft: check me. 2026-11-26 — Claude Code (Opus): created the virtual environment, ran app.py, and drove the posting and interest flow with curl to confirm the saved JSON is read back after an app restart. No project files changed.

AI draft: check me. 2026-11-26 — P1/ai_use.md, P2/ai_use.md, .github/copilot-instructions.md: Claude Code restored these three files from main after the HW6 branch deleted the two AI-use logs and removed the wrap-up rule that asks for an AI-use entry.

AI draft: check me. 2026-11-26 — HW6/ai_use.md: Claude Code drafted this file from the repository's Git history and from its own actions in that session.

AI draft: check me. 2026-11-26 — api.py: new file. Claude Code wrote find_course() for the GolfCore Course Data API and rain_chance() for the Open-Meteo Forecast API. Both return None instead of raising, so a failed lookup never hides a posted tee time.

AI draft: check me. 2026-11-26 — api.py: Claude Code changed find_course() to report three outcomes (course found, no such course, GolfCore unreachable) so a course name GolfCore does not know is only looked up once instead of on every page load. This protects the free plan's 500 requests per month.

AI draft: check me. 2026-11-26 — app.py: Claude Code added course_for(), which remembers found courses in data/courses.json, and changed index() to pass each post's course and rain chance to the template.

AI draft: check me. 2026-11-26 — templates/index.html: Claude Code added the course's official name and city from GolfCore, and the rain chance line that falls back to "Weather unavailable".

AI draft: check me. 2026-11-26 — conftest.py: new file. Claude Code turned the course and forecast lookups off during tests, so the suite runs with no network and spends no API quota.

AI draft: check me. 2026-11-26 — .env.example, requirements.txt: Claude Code added the GOLFCORE_API_KEY name and the requests dependency.

AI draft: check me. 2026-11-26 — Claude Code ran both APIs live to check the code, confirmed a 14:30 tee time reads the 14:00 forecast row, and confirmed every tee time still appears with "Weather unavailable" when both APIs are unreachable.

AI draft: check me. 2026-11-26 — app.py, requirements.txt: Claude Code added python-dotenv and a load_dotenv() call so the app reads .env on startup. We chose this because the assignment describes .env.example as a file a partner copies to .env. A variable set in the shell still overrides .env.

AI draft: check me. 2026-11-26 — README.md, HW6/README.md: Claude Code corrected the sentences saying GolfCore and Open-Meteo were not connected, documented the GOLFCORE_API_KEY setup and the December 4, 2026 key deadline, and added data/courses.json to the list of saved files.

AI draft: check me. 2026-11-26 — Claude Code copied the project to a separate folder with no .venv, no data and no .env, installed from requirements.txt, ran the tests and the app, and posted a tee time, to check that a partner can run the project from a fresh copy.

AI draft: check me. 2026-11-26 — no files changed. Claude Code pointed out that GolfCore's API key becomes required on December 4, 2026, the same day as our planned user test, and that a rejected key would quietly show "Weather unavailable" on every card. We decided to register for a key before the test rather than rely on the fallback.

## Roger

AI draft: check me. 2026-11-28 — AI chat: I pasted Paula's P2 feedback and asked what we could change for HW6. The AI suggested making weather the main reason to use the app, keeping one "I'm interested" action, clarifying that students supply the tee times, and matching the data model to browser session IDs. It also suggested a meeting note, three tester profiles, and file responsibilities for P3. These were design suggestions; no project files changed in this conversation.

AI draft: check me. 2026-11-29 — AI chat: I asked whether date filtering needs to work for HW6. The AI suggested leaving it for P3 unless the HW6 requirements explicitly require it, while showing date selection in the planned flow and stating that the current page displays all posts. It said it had not checked the official HW6 rubric, so this was advice rather than a confirmed grading requirement. No project files changed in this conversation.

### Conversation

#### My question

−0.5 Problem: who exactly is this for (new golfers? people whose friends don't play?), and why would they use this instead of the UW Golf Club meetup or a group chat? Your test plan recruits at a club meetup, so think about what those golfers get here that they don't already have.

Depth: "I'm interested" feels weaker than "Join" - what is your rationale for this design decision?

−2.5 Flow: Lack of clarity in the mockups. The mockups still have labels from your P1 concepts ("Finding a study buddy at a...", "Taking the bus to a park wit...", "Search for Near by Bus"). Step 1 of the browse table (choosing a date) isn't shown in the images. The third screen has both "Join" and "I'm interested": are those different? On the fourth screen, where do the tee times (12:00, 3:00, 5:00) come from, and how does a student add their own?
No mockup shows the weather, so it's hard to see how the rain chance helps. Show it on the tee-time card and say what a student does with it (e.g. skip a round with a 70% chance of rain).
Your core screen is a tee-time card (course, time, rain chance, interest count), but the mockups don't show it yet. Sketch that card with real data before building.

−0.25 Data: your Open-Meteo response is from your P0 Seattle call, not a course. Run the course call you describe and paste that response.

−0.5 Model: your data model and context file disagree on who a student is (a Student with a name in students.json vs. a browser session ID), and the data model has an address that GolfCore doesn't return. Pick one way to identify students, and say where the address comes from or drop it. Also be careful saving student IDs. For a prototype, first names or made-up IDs are fine, but don't save real personal information in this JSON.
Also, your users might be students who don't know each other. After someone taps "I'm interested," how do they actually connect (where to meet, running late, cancelling), without sharing personal contact information on the app?

−0.25 Testing: describe your three testers a little more (e.g. new golfer, club regular, someone without a car), so you know what each one tests.

AI: your AI plan is vague ("help understand API documentation... debug code"). Say what AI will write and what you'll write yourselves.

Pairs: this describes who did which P2 sections. For P3, say who owns which files.
- Paula Te
Nov 28 at 7:43pm
Also, one more comment:

There's another group doing a very similar project with golf courses and groups. Because you're using GolfCore, I'd recommend pushing your project to use what your data is good at. GolfCore gives holes and par, so the app could help new golfers find shorter, easier courses and a low-pressure way to say 'I'd play too.' Or make weather the center: is this a good golf day? 

Let me know if you have any questions! what do you think we can change in this hw?

#### AI response

I’d make weather the main reason to use GolfFinderUW, with “I’m interested” as a simple way to find other students who might play. That fits your existing code and Paula’s feedback without requiring a large rebuild.

Your revised purpose could be:
GolfFinderUW helps UW students whose friends do not play golf find a posted round that fits their schedule and check the rain chance before expressing interest.

A club meetup happens at a set time. Your app could help students find smaller, informal rounds between meetups. Treat that as a design idea to test with golfers.

Here’s what I would change for this homework:
1. Fix the mockups first.
   Remove every old study/bus label. Show one clear flow: choose a date → view tee-time cards → express interest. Show a separate “Post a tee time” form so it is clear that students supply the times, rather than an API.
   Your main card should show:
   - Course name and city
   - Date and time
   - Rain chance at that hour
   - Interest count
   - One “I’m interested” button
   Use an actual course lookup and matching weather response for the example.
2. Use only “I’m interested.”
   Remove “Join” unless you implement a separate joining process. Your rationale can be that students are expressing willingness to play; the app does not book a tee time or guarantee a place. Clicking again withdraws that interest.
3. Make weather useful in the decision.
   Show the rain chance directly on the card. Explain that a student might choose a different posted round when one has a high rain chance. Your current code already connects course coordinates to weather, so this is a strong feature to demonstrate.
4. Make the data model match the code.
   Document studentId as a random browser-session ID for this prototype. Remove the named-student model if you are not implementing accounts. Remove address unless you have a verified source for it. Also explain the limitation: another browser receives another identity.
5. Address how interested students connect.
   The current interest count alone does not arrange a meeting. A small proposed addition is a public meeting note on each post, such as “Meet outside the clubhouse 15 minutes before.” Avoid personal contact details. Be honest that individual messaging, late notices, and organizer cancellation still need a design.
6. Make testing, AI use, and ownership specific.
   Recruit three different perspectives—for example, a beginner, a club regular, and someone whose friends do not golf. Ask whether the card helps them choose a round and whether they understand what “interested” means. Describe the AI assistance you actually used, what you checked yourselves, and who owns each P3 file. For shared files such as app.py, assign responsibility by function.
My priority would be the corrected flow, the complete tee-time card, and consistent documentation. I would save holes/par filtering for later; your existing weather and interest features already give you a manageable direction.

#### My follow-up question

Do we need working date filtering for HW6?

#### AI response

I would leave working date filtering for P3, unless the HW6 assignment explicitly requires it. I found your project documents, but not the official HW6 rubric, so I can’t confirm it as a grading rule.

Paula’s comment says choosing a date is missing from your mockups. That asks you to clarify the planned flow; it does not explicitly require implementing date filtering for HW6.

For HW6, I would:
- Show date selection in the revised mockup.
- Demonstrate working interest add/remove, JSON persistence, and count updates.
- Clearly state that the current page displays all posts and date filtering remains for P3.
Your [local HW6 README](/Users/roger/.codex/.chatgpt-projects/g-p-6ac02de440d081919a6cfc6c0433cffd/outputs/hw6-share/HW6/README.md) already describes that scope.

My earlier suggestion to fix the date-selection flow referred to the mockups; I should have made that clearer.

## Reflection
The AI helped me break Paula’s feedback into smaller changes. I was confused about whether date filtering was required for HW6, and the AI said it had not checked the rubric. This reminded me to check the assignment requirements before following its suggestions. Making weather clearer seems more manageable than adding many new features
