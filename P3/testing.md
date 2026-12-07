# P3 Testing

## Testing with people

We showed the working GolfFinderUW page to three UW Golf Club members. We asked how they find playing partners, had them explore the page, and asked what would get in the way of using it for their own rounds.

| Tester | How they usually find a group | What they noticed on the page |
| --- | --- | --- |
| A, a club member who books tee times | He books first, asks who is free in an Instagram group chat, and plays solo if nobody joins. | He found the page simple and easy to understand. He could not immediately find a way to stop recruiting if he already had enough players. |
| B, a club member who organizes rounds | He books a tee time, checks the forecast, and asks for players in the club's Discord. He plays solo if nobody joins. | He found the page simple. He wanted an address or a way to verify an unfamiliar course. He also wondered how the organizer would handle more interested golfers than a foursome could fit. |
| C, a club member who organizes club events | He usually arranges rounds with regular golf partners in a private Instagram group chat. | He said he would keep seeing courses he considers too far away or does not enjoy. He suggested hiding individual cards from his own view or setting course preferences to surface relevant rounds first. |

### Change we made

We added a **Close recruitment** button to the organizer's tee-time card. When the organizer uses it, the card shows **Recruitment closed** and stops accepting new interest. People who already expressed interest can still withdraw it, and the organizer can reopen recruitment if a spot becomes available. This addresses A's concern about what to do after filling a group and gives B a way to stop taking interest once the group is arranged.

## Run check

Tester B, who was outside the project team, opened the P3 README on his own Mac mini. He understood who the app was for and what it provided, skimmed the design choices, and skipped the technical section because terms like API and JSON storage were unfamiliar. He copied the setup and launch commands into Terminal, opened the app in his browser, and marked himself as interested in a Jackson Park round. He was unsure whether he needed to run the final test command because he had already used the app successfully. We updated the README so opening the page marks the end of setup, and the automated test command appears under its own optional heading.

## Automated checks

We ran `python -m pytest -q -p no:cacheprovider` with the project virtual environment. All 8 checks passed. See [test_app.py](../tests/test_app.py). The automated tests use offline stand-ins for the APIs.

| Check | Result |
| --- | --- |
| Saved interest and the browser session survive an app restart. | Pass |
| Two browser sessions see the shared count and have separate interest states. | Pass |
| Missing files produce an empty list and an unknown tee time returns 404. | Pass |
| Corrupted saved interest data returns 503 and is preserved. | Pass |
| Empty, past and duplicate tee-time submissions are rejected. | Pass |
| A request without a form token cannot add interest. | Pass |
| An organizer can close and reopen recruitment. The closed state survives restart, blocks new interest and allows existing interest to be withdrawn. | Pass |
| Another browser session cannot change the organizer's recruitment status. | Pass |
