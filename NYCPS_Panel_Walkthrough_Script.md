# NYCPS OSP Web Developer: Screen-Share Walkthrough Script

**What this is:** the talk track for presenting your submission to the panel while sharing https://atorpos.github.io/nycps_assessment/.
**How to read it:** lines in quotes are what you **say**. **▶** lines are what you **click or point at**. ⏸ marks a good place to pause for questions.
**Target:** about 15 minutes if nobody interrupts. That leaves room for follow-ups in the 30-minute walkthrough slot.
**Deeper follow-up answers** (complexity, alternatives, "what if…") are in `NYCPS_Panel_Interview_Prep.md`, section 3.

---

## Before you share your screen

- Open the live page in its own browser window. Close other tabs and turn notifications off.
- Zoom the browser to about 125% so the code is readable on their side.
- Reload the page so everything is back to its defaults (Q1 slider at 30, Q2 sample cards, 5(b) on **Demo data**).
- Scroll to the top.
- After you start sharing: *"Can everyone see my screen? Is the text big enough?"*

---

## If they say "just give us a quick overview" (about 60 seconds)

"This page has my answers to the five questions. Each section shows the question, my code, and a small live example.

Question 1 filters people over 30 with `filter` and `map`. It's strictly *over* 30, so Sansa, who is exactly 30, is left out.
Question 2 checks a Set by counting distinct values for each attribute: one or three is valid, two isn't.
Question 3 reverses a number with remainder and division, and uses BigInt so long numbers stay exact.
Question 4 uses a LEFT JOIN, so the student with no advisor isn't dropped.
Question 5 is two Chart.js charts on a shared 0-to-50 scale with color-blind-friendly colors, and then a version that gets its data from an Express and PostgreSQL API and updates the charts without reloading the page.

Where would you like me to start?"

**If time is short, show just these three moments:** Q1 Sansa note → Q4 LEFT vs INNER toggle → Q5(b) year switch and the Live API error.

---

## Full walkthrough

### Opening (1 min)

"Thanks. I'll go through the page top to bottom, about two minutes per question and a bit longer on the last one, because it has a front end and a back end. Please stop me at any point. I'm happy to go deeper wherever it's useful.

A quick word on how I built it. It's a single HTML page with no build step, hosted on GitHub Pages, so anyone can open it without installing anything. Every question uses the same layout: the question, my code, and a live example. For the JavaScript questions, the examples call the exact functions shown in the code, so what you see running is the real answer, not a separate mock-up.

Throughout, I tried to do three things: follow the brief exactly, be honest about edge cases, and make it usable for everyone, including keyboard and screen-reader users, since OSP's tools are public-facing."

---

### Question 1: Filter people by age (about 2 min)

▶ Click **01 Filter by age** in the left menu.

"The task is to return the names of people over 30. I filter the list to people whose age is greater than 30, then map to just their names. It's one short chain, it reads like the requirement, and it doesn't change the original array."

▶ Point at the result `["Jon", "Ned", "Robb"]` and the note under the slider.

"One decision I want to point out: I used a strict *greater than*, because the brief says *over* 30. Sansa is exactly 30, so she's left out, and the page explains that right here."

▶ Drag the slider to about 25, then click **Reset to 30**.

"I made the age a parameter with a default of 30, so the same function still works if the rule changes. You can see the function call underneath update with the new argument."

"If I took this further, I'd validate messy data, like a missing age or an age stored as text, and add a unit test for the exact-boundary case."

*Transition:* "Next is the Set card game."

---

### Question 2: Validate a Set of cards (about 2 min)

▶ Scroll to **Question 02**.

"Three cards make a Set when, for each of the four attributes, the values are all the same or all different. Instead of writing lots of `if` statements comparing the cards in pairs, I count distinct values. For each attribute I put the three values into a JavaScript `Set` and check its size. One means all the same, three means all different, and both are fine. Two means two cards match and one doesn't, and that breaks the set. `every` stops at the first attribute that fails."

▶ Point at the sample cards: all green, all three, different shapes and fills → `true`.

▶ In the table, click a value to change one card's **color** so the result turns `false`.

"If I change one card's color, color now has two distinct values, so it fails, and the page tells you which attribute broke it."

▶ Click **Generate Cards** once or twice, then **Reset to Sample**.

"It runs in constant time: four attributes, three cards. It also extends easily. For any number of cards, the check becomes 'distinct equals one, or distinct equals the number of cards'."

⏸ *"Any questions on the first two before I move on?"*

---

### Question 3: Reverse a number with arithmetic (about 2½ min)

▶ Scroll to **Question 03**. The input already says 1234.

"The task is to reverse an integer using only arithmetic. The loop takes the last digit with remainder 10, adds it to the result after multiplying the result by 10, then drops that digit by dividing by 10. The sign is set aside at the start and put back at the end."

▶ Point at the **Inside the loop** table.

"This table shows each pass for 1234: one pass per digit."

▶ Click **-907**.

"Negative numbers work because the sign is handled separately."

▶ Click **1200**.

"1200 becomes 21. The zeros would end up at the front, and a number can't keep leading zeros. If they mattered, the result would have to be a string, which the brief rules out."

▶ Click **21 digits**.

"I used BigInt so long numbers stay exact. Normal JavaScript numbers lose precision above about nine quadrillion, which is `Number.MAX_SAFE_INTEGER`. This 21-digit input reverses exactly."

**Raise the weak spot yourself:**

"There's one thing I'd change. The function only accepts BigInt. This page converts what you type into a BigInt before calling it, but if another developer called it with a normal number, like 1234 without the `n`, JavaScript would throw a TypeError, because it doesn't let you mix BigInt and Number. I'd fix that by converting the input at the top of the function, or by offering a plain Number version. I have that version ready if you'd like to see it."

---

### Question 4: Students and advisors in SQL (about 2½ min)

▶ Scroll to **Question 04**.

"The question asks for every student with their advisor's name, including students who have no advisor. So I start from Students and LEFT JOIN Advisors on `advisor_id`, and build the full names with CONCAT."

▶ Point at the result table: 7 rows, David Wilson's advisor is NULL.

"David Wilson has no advisor, and he's still in the result with an empty advisor name. Faith Lambert advises nobody, so she doesn't appear, because the query starts from Students, not Advisors."

▶ Switch the toggle to **INNER JOIN**.

"For comparison, with an INNER JOIN, David drops out and we get six rows instead of seven. A row that disappears without any error is exactly the bug this question is testing for."

▶ Switch back to **LEFT JOIN**. Hover over a result row.

"Hovering over a row shows which student and advisor it was joined from. This example is calculated in the browser, since GitHub Pages has no database."

**Raise the weak spot yourself:**

"I want to flag one detail I caught when reviewing my answer. The example shows NULL for David, which is what the question intends. But in PostgreSQL, CONCAT skips NULL values, so the real query would give him a single space instead of NULL. MySQL is different: its CONCAT returns NULL. To get a true NULL in PostgreSQL I'd use the double-pipe operator, which stays NULL if any part is NULL, or a CASE on `advisor_id`. And if the report should say 'No advisor' instead, I'd wrap it in COALESCE."

⏸ *"Happy to go into the SQL more. Otherwise I'll move on to the charts."*

---

### Question 5(a): Credit accumulation charts (about 2½ min)

▶ Click **5a Credit accumulation** in the left menu.

"Two Chart.js bar charts, All Students and Students with Disabilities, each showing the four benchmarks: School, City, District and Executive Superintendent."

"The most important decision here is that both charts use the same fixed 0-to-50 scale. If each chart picked its own scale, a 40 in one chart could look as tall as a 49 in the other. People compare bar heights, not axis labels, so a shared scale keeps the comparison honest."

▶ Hover over the **School** bar.

"The values are printed above each bar, so nobody has to estimate from the gridlines. Pointing at a benchmark highlights it in both charts at once, and the tooltip sits beside the bar so it doesn't cover the number."

▶ Click the **City** legend button. It stays highlighted. Click it again to clear.

"The legend items are real buttons, so this works with the keyboard as well as the mouse."

▶ Switch to **Original colors**, then back to **Accessible colors**.

"The brief's exact colors are available here. By default I adjusted the red and the green so they differ in lightness, because those two are hard to tell apart for people with red-green color blindness."

"A few other accessibility details: each chart has a text description with all four values for screen readers; animation turns off if the user has 'reduce motion' set on their computer; and if Chart.js fails to load from the CDN, the page shows the values as text instead of an empty box."

"If I had more time, I'd add a 'show as table' option under each chart. A table is the most reliable format for screen-reader users and for anyone who wants to copy the numbers."

---

### Question 5(b): Updating the charts from a server (about 4 min)

▶ Scroll to **Question 5(b)**.

"The last part asks to let users pick a school and a year, get the data from an API, and update both charts without reloading the page. I built a working front end and wrote the back end as well: an Express API and a PostgreSQL table."

▶ Point at the filters, then the row of steps under them.

"These filters are one form. When anything changes, the page calls `GET /api/credit-accumulation` with the school and year, checks the response, and updates both charts. This strip shows each step. GitHub Pages can't run a server, so 'Demo data' answers from a small object inside the page, and those two server steps are marked 'demo'. With the included `server.js` running, 'Live API' goes through Express and PostgreSQL for real."

▶ Click **2020**.

"When I switch to 2020, the request URL updates, the status line says what's loading, and the bars animate to the new values. The page doesn't reload. I create each chart once and then just replace its data and call `chart.update()`."

▶ Click **88X888**.

"Same for another school. To be clear, only 99X999 in 2019 comes from the brief. The other combinations are made-up demo figures, and the status line says so."

▶ Click **Live API**. An error appears and the charts grey out.

"This also shows the error path. There's no API on GitHub Pages, so the request fails. The status line explains what went wrong, and the old bars are greyed out so nobody mistakes them for the new selection. That status line has `role="status"`, so screen readers announce it too."

▶ Click **Demo data** again.

"One more front-end detail. If someone clicks quickly, an older, slower response could arrive last and overwrite the newer one. I number each request and ignore any response that isn't from the latest one."

▶ Scroll to **i. What the API returns**.

"The API returns one school and year, the four labels, and one array of four values per group, shaped exactly how the charts need it. This example updates live with the filters."

▶ Scroll to `schema.sql`.

"In the database, there's one row per school, year, group and benchmark. The composite primary key prevents duplicate rows and also serves as the index for this lookup. CHECK constraints keep out unknown groups, unknown benchmarks and negative values."

▶ Scroll to `server.js`.

"The server does four things in order.
First, it validates the school ID and year, and returns a 400 before going anywhere near the database.
Second, it queries with bound parameters, `$1` and `$2`, so user input is never pasted into the SQL. That's what prevents SQL injection.
Third, it reshapes the rows into the two arrays the charts need.
Fourth, it handles missing data honestly: 404 if there's nothing for that school and year, and 422 if some benchmarks are missing, because a chart with gaps drawn as zeros would be misleading.
Any unexpected error goes to one error handler that logs it and returns a plain 500 without leaking details."

"The same Express app also serves this page, so the browser calls the API on its own origin and no CORS setup is needed. The steps to run it locally are at the bottom."

"For production I'd add: stricter school ID validation using the real DBN format, caching (this data changes once a year), cancelling outdated requests with AbortController, and tests with Jest and Supertest for each status code."

---

### Closing (about 45 sec)

"So, to sum up. Each answer follows the brief exactly. I tried to be upfront about edge cases: the age-30 boundary, the BigInt input, and the CONCAT NULL behavior. And I treated accessibility and honest data display as part of the job, not extras. That's how I'd approach OSP's public tools as well.

I'm happy to go deeper on anything: the code, a different approach, or how I'd connect this to real school data."

▶ Ask: *"Should I keep my screen shared while we talk?"*

---

## If something goes wrong

| Situation | What to say or do |
| --- | --- |
| The charts don't appear (CDN blocked on your network) | "Chart.js loads from a CDN, and it looks blocked on this network. The page falls back to showing the values as text, which is deliberate. I can walk through the chart code instead." |
| The page won't load or screen sharing fails | Share the GitHub repository instead, or talk through the code from the prep doc. "Let me try that again. In the meantime, I'll describe it." |
| Someone interrupts mid-question | Answer the question fully, then: "Coming back to where I was…" |
| You don't know an answer | "I'm not certain. My understanding is ___, and I'd confirm it by ___." |
| You're running long, or someone looks at the clock | "I'll skip ahead to 5(b), since it's the most involved part." |
| You lose your place | Look at the left menu and pick up at the next question. Nobody will notice. |

---

## Delivery reminders

- Slow down when you scroll. They need a second to see what you're pointing at before you start talking about it.
- Move the mouse to the thing you're describing, then stop moving it.
- Say "I", not "we": this is your work.
- The two weak spots (BigInt, CONCAT) are strengths when you raise them calmly. Don't apologize for them; just explain the fix.
- It's fine to pause and say "Let me think for a second."
