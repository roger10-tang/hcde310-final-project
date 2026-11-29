# Current Git progress

Roger's interest feature is implemented and checked. Won has added the course and weather APIs, course caching, screenshots, the browse flow diagram and his CC2 prep. The remaining shared work is listed below.

| Owner | Scope | Main code |
| --- | --- | --- |
| Roger | Interest button, add/remove interest, JSON storage, interest counts, automatic count updates | toggle_interest(), load_records(), save_records(), post_state(), counts() in app.py; static/counts.js; interest form in templates/index.html |
| Won | GolfCore and Open-Meteo, matching weather to the tee time, course information and caching | api.py; course_for() and index() in app.py; course and weather parts of templates/index.html |
| Together | Check the full flow and P3 priorities, confirm testers, and review what happens after someone expresses interest | Shared integration and documentation |

app.py and templates/index.html are shared files. Please compare changes before replacing either file. The current manual posting form is a small scaffold for trying the interest feature. It is not a finished replacement for the planned posting flow.

Each interest record uses interestId, postId and studentId. studentId comes from the Flask browser session, not a user-entered name. Keep each postId stable when adding course and weather data.

The temporary post format is postId, courseName, studentId, date and time. P2 used courseId instead of courseName. When courseId is added, update the page to look up the course name and keep the existing postId for the interest links. Decide how to handle any old local posts before changing the format.

The interest form sends POST /posts/<post_id>/interest with the session's formToken as a hidden input. The route toggles that session's interest and redirects to the page. GET /counts returns an object keyed by postId. Each value has count and interested. static/counts.js reads it every two seconds. It currently returns all posts, without filtering by date.

The count is calculated from saved interest records. Keep this rule when connecting the API code. Do not save a second independent count in the post. Keep the existing formToken protection on both POST forms.

Six automated checks pass for restart persistence, separate sessions, missing files, broken JSON, bad post input and missing form tokens. Browser verification on November 24 covered posting, adding and removing interest, and another open tab updating without a reload. The two tabs shared one session; separate identities were checked with two Flask test clients.

The APIs, four demonstration screenshots and the team browse diagram are in the repository. Roger's prep explains the interest action that updates the records read by the browse page. The date-based page, course relationships, past-post handling, meeting arrangements and user testing are still left for P3. The team should also check that the P3 priorities cover its rubric.

## Planned P3 file responsibilities

Roger will maintain toggle_interest(), counts(), the session and JSON helpers in app.py, static/counts.js, and tests/test_interest.py. His part is keeping interest records and counts correct, including missing files and repeat clicks.

Won's proposed remaining scope is api.py, course_for(), index() and create_post() in app.py, the course cache, and the course, weather and date controls in templates/index.html. This includes checking the forecast, adding date-based browsing and connecting posts to courseId. We should confirm the remaining split together before starting those changes.

app.py and templates/index.html are shared files. Roger owns the interest-related sections and Won owns the course and browse sections. We will compare changes before merging and test the whole page together. Each person will update requirements.txt and .env.example if their changes need a dependency or setting. We will confirm the meeting-point and cancellation approach together before assigning its implementation.

The prototype identifies browsers with random session IDs. It does not save real student IDs, names, contact details or a separate students.json file. Course data uses city and coordinates, without the address field from the P2 sketch.

We share changes on the roger/hw6-interest branch. Keep data/, .venv/ and .env local. The personal prep files are cc2_prep_rt.md and cc2_prep_wk.md.
