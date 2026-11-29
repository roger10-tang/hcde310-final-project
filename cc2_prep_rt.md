What it does

I picked toggle_interest() in app.py, lines 163–179. It checks whether the current browser session already has an interest in this tee time. It adds or removes that record, saves interests.json, and returns to the page with the updated count.

The team diagram shows interests.json being read near step 2 and the count appearing on the card at step 7. My function changes those interest records after a button click, before the browse page loads again.

Edge cases

There is no text input for this button. The post ID comes from the URL and the student ID comes from the browser session. A missing or unknown post ID returns 404 instead of saving an interest.

This route does not call the APIs directly. It returns to the browse page, which loads course and weather data. If a lookup is unavailable, the card can still show with "Weather unavailable".

If interests.json does not exist, load_records() starts with an empty list. If the file is broken, the app returns a short error message with HTTP 503 and does not overwrite it. Clicking the button again removes the existing interest instead of adding another one.

One small change

I could change "Interest saved." to "You are interested in this tee time." in flash() on line 178. This changes the message without changing what gets saved.

Commit link: [62bccf4](https://github.com/roger10-tang/hcde310-final-project/commit/62bccf4a0e0d365b4dc89f94f5d406d1d504052e). This is the commit where toggle_interest() last changed. The line numbers above refer to the current app.py.

Look back at HW5

In HW5, an API failure showed the raw error on the page and returned HTTP 200. The first checks missed API failures. Next time I would make the request fail on purpose and check both the message and the status code.

Our saved-data error handler logs the error and returns a short message with HTTP 503. The broken-JSON check covers this case. The six automated checks do not cover the live APIs, so passing them alone does not prove the weather lookup works.
