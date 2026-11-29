My part handles the interest button and saves interests in JSON. Each browser session can add or remove one interest for a tee time. The page shows the current count and checks for updates every two seconds.

The input is the post ID and browser session ID. Each saved interest has an interestId, postId, and studentId. The count is calculated from the saved records.

Six automated checks passed. They cover saving and reading after a new app starts, separate browser sessions, missing files, broken JSON, invalid posts, and missing form tokens. A browser check also confirmed adding interest, removing it, and updating another open page.

Won has connected GolfCore and Open-Meteo to the cards. My interest route does not call those APIs directly. It saves the interest and returns to the page. The manual posting form is still there so students can add a tee time.

We use "I'm interested" to let someone say they might play before making a firm plan. It does not reserve a spot. Students can remove their interest if the time or weather does not work for them.

My CC2 prep is in cc2_prep_rt.md. My route changes the interests.json records that the browse page reads to show the count.
