# GolfFinderUW

GolfFinderUW is a web application that helps UW students find golf partners, share tee times, and check weather conditions before playing.

## 1. Who It's For

UW student golfers who want to find playing partners outside scheduled UW Golf Club meetups. Instead of relying on group chats, students can browse available rounds and find others interested in playing at the same course and time.

## 2. What It Provides

Each tee-time post combines:
- Official golf course information and location.
- Date and tee time.
- Hourly precipitation probability.
- A live count of interested players.

This brings course information, weather forecasts, and player interest together instead of requiring students to switch between multiple websites and group chats.

## 3. Design Choices

- **Web application:** Accessible through a browser without installing an app.
- **Automatic updates:** Weather loads when the page opens, while interest counts refresh every two seconds.
- **Low-pressure interaction:** "I'm interested" lets students express and remove interest without committing to a round.
- **Organizer control:** A poster can close recruitment once the group is full or reopen it when a spot becomes available.
- **Privacy:** No accounts or personal information are collected. Random browser session IDs distinguish users.
- **Error handling:** Posts remain visible when APIs fail. Invalid or duplicate posts are rejected, and failed requests display clear messages.

## 4. Technical Choices

**External APIs:**
- [GolfCore](https://www.golfcore.org/developers/docs/) – Retrieves official course names, cities, and coordinates.
- [Open-Meteo](https://open-meteo.com/en/docs) – Retrieves hourly precipitation forecasts based on course location and tee time.

**Depth Item: Multiplayer**

Interest counts update across different browser sessions within two seconds. Counts are calculated from saved interest records rather than stored separately.

**JSON Storage:**

- `tee-times.json` – Posted rounds and tee-time information.
- `interests.json` – Student session interests.
- `courses.json` – Cached course information and coordinates.

## 5. How to Run

**Requirements:** Python 3.10+ and a GolfCore API key.

1. Clone the repository:
   ```bash
   git clone https://github.com/roger10-tang/hcde310-final-project.git
   cd hcde310-final-project
   ```
2. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   ```
3. Install dependencies:
   ```bash
   .venv/bin/python -m pip install -r requirements.txt
   ```
4. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
   Add your GolfCore API key as `GOLFCORE_API_KEY`.
5. Run the application:
   ```bash
   .venv/bin/python app.py
   ```
6. Open http://127.0.0.1:5050 in your browser.

The app is running once this page opens.

### Run automated tests (optional for setup)
```bash
.venv/bin/python -m pytest -q
```

**Deployment:** The app runs locally.

## 6. Handwritten vs. AI-Generated

We developed the problem framing, design decisions, and feature specifications ourselves, while using Claude Code and ChatGPT to generate much of the implementation code. We tested the implementation against APIs and simulated failures.

See [P3 AI Use](ai_use.md) for details.

See [Testing](testing.md) for our user observations, setup check and automated results.

## 7. Limitations

- **Limited course coverage:** Course lookup currently only searches Seattle, excluding nearby courses.
- **Session-based users:** Interest counts represent browser sessions rather than verified individuals.
- **Limited coordination:** Students can express interest but cannot message or organize meeting details.
- **Limited API testing:** Automated tests use mocked responses and do not guarantee live API availability.

## 8. Next Steps

1. **Add a course picker:** Show a verified course location in the picker so golfers can look up unfamiliar courses before expressing interest.
2. **Improve coordination:** Explore a way for organizers to confirm who is playing once they close recruitment.
3. **Add date-based browsing:** Separate or hide past rounds so students can focus on upcoming tee times.
