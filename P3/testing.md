# P3 Testing

## User testing

I asked three UW Golf Club members how they find people to play with, then had them look through GolfFinderUW and tell me what would get in their way.

- **A** books a tee time first and asks who is free in an Instagram group chat. He plays alone if nobody joins. He found the page easy to understand but couldn't find a way to stop recruiting once he had enough players.
- **B** books a tee time, checks the weather, and asks for players in the club's Discord. He found the page simple but wasn't sure where an unfamiliar course was or how to check it. He also wondered how an organizer would handle more interest than a group of four could fit.
- **C** organizes club events and usually plays with a regular group he contacts on Instagram. He wanted to hide cards for courses he thought were too far away or didn't enjoy. He also suggested setting course preferences.

**What changed.** I added a **View course on map** link to cards with course coordinates. This gives golfers a quick way to see where an unfamiliar course is.

## Run check

Tester B followed the P3 README on his own Mac mini. He understood the first two sections and skipped the technical section because terms like API and JSON storage were unfamiliar. He copied the setup commands into Terminal, opened the app in his browser, and marked himself as interested in a Jackson Park round. He wasn't sure if he needed to run pytest because the app was already working. I clarified in the README that the setup is complete once the page opens and that running pytest is optional for using the app.

## Automated checks

Ran the seven offline pytest checks in [test_app.py](../tests/test_app.py).

| Check | Result |
| --- | --- |
| Interest and session survive a restart | Pass |
| Two browsers share counts and keep separate interests | Pass |
| Missing files show an empty page and an unknown post returns 404 | Pass |
| Broken JSON returns 503 and is preserved | Pass |
| Empty, past, and duplicate posts are rejected | Pass |
| Requests without a form token cannot add interest | Pass |
| The map link uses the course coordinates and only appears when they are available | Pass |
