# NYCPS OSP Web Developer: Panel Interview Prep

**Interview:** Thursday, December 3, 10:00 AM ET · 1 hour · virtual panel
**Panel:** the OSP hiring manager plus team members (likely a developer and/or data analyst)
**What they said:** finalists will "talk through how they approached each question"
**Your submission:** https://atorpos.github.io/nycps_assessment/

---

## 1. How the hour will probably go

| Time | Part | What they are checking |
| --- | --- | --- |
| 0:00 - 0:05 | Introductions, format | Calm, friendly, clear speaker |
| 0:05 - 0:10 | "Tell us about yourself" | Relevant experience, why this role |
| 0:10 - 0:40 | Walkthrough of your 5 answers + follow-ups | You wrote it, you understand it, you think about edge cases |
| 0:40 - 0:52 | Technical and behavioral questions | Web/data skills, explaining to non-technical people, teamwork |
| 0:52 - 1:00 | Your questions | Genuine interest in the team and the work |

**The main message to get across:** *"I write correct, careful code, I think about real users (including people using screen readers), and I can explain my choices plainly."*

---

## 2. Your 2-minute introduction (fill in, then say it out loud 5 times)

1. **Who I am:** "I'm a developer with [X] years of experience in Java and web development, including [front-end framework] and SQL."
2. **What I do now:** "I currently [maintain and improve a production system for ___]. My work includes debugging live issues, improving performance and working with [users / business teams]."
3. **One highlight:** "For example, I [solved ___], which [result, with a number if possible]."
4. **Why this role:** "I'm drawn to OSP because your tools help families and educators understand how schools are doing. I'd like my work to have that kind of public impact, and I enjoy the mix of data, web development and clear communication this role involves."

---

## 3. Walkthrough script for each question

For every question use the same 4 beats, about 60-90 seconds each:
**What it does → the key decision → edge cases → what I'd improve.**

### Q1. Filter people by age (JavaScript)

```js
function getNamesOlderThan(list, minAge = 30) {
  return list
    .filter(person => person.age > minAge)
    .map(person => person.name);
}
```

- **Script:** "I filter the list to people whose age is greater than 30, then map to just their names. It's one readable chain and doesn't change the original array."
- **Key decision:** strict `>` because the brief said *over* 30, so Sansa at exactly 30 is excluded. I made the age a parameter with a default, so the rule can change without rewriting the function.
- **Likely follow-ups:**
  - *Complexity?* O(n). Two passes, still linear.
  - *Why not a for-loop or reduce?* "filter + map says exactly what it does. With a very large list, a single `reduce` or loop avoids the intermediate array, but readability matters more here."
  - *What if age is missing or a string?* "`undefined > 30` is false, so they'd be excluded. If the data could be messy, I'd validate: `Number.isFinite(person.age)`."
- **Improve:** input validation, and a unit test for the boundary (age exactly 30).

### Q2. Is it a valid Set? (JavaScript)

```js
function isSet(card1, card2, card3) {
  const cards = [card1, card2, card3];
  return ['shape', 'color', 'fill', 'number'].every(attribute => {
    const distinct = new Set(cards.map(card => card[attribute])).size;
    return distinct === 1 || distinct === 3;
  });
}
```

- **Script:** "For each attribute I count how many distinct values the three cards have. 1 means all the same, 3 means all different, both valid. 2 means two match and one doesn't, which breaks the set. `every` stops at the first attribute that fails."
- **Key decision:** counting distinct values with a `Set` instead of writing many `if` comparisons. Shorter and harder to get wrong.
- **Likely follow-ups:**
  - *What about N cards?* Change the check to `distinct === 1 || distinct === cards.length`.
  - *What if the same card is passed three times?* Every attribute has 1 distinct value, so it returns true. In the real game the deck has no duplicate cards, but I could add a check if needed.
  - *What if a card is missing an attribute?* `undefined` would count as a value. I'd validate that each card has all four attributes.
  - *Complexity?* Constant: 4 attributes × 3 cards.
- **Improve:** input validation; a generic version for any number of cards.

### Q3. Reverse a number with arithmetic (JavaScript)

```js
function reverseNumber(number) {             // expects a BigInt, e.g. 1234n
  const sign = number < 0n ? -1n : 1n;
  let rest = number < 0n ? -number : number;
  let reversed = 0n;
  while (rest > 0n) {
    const lastDigit = rest % 10n;
    reversed = reversed * 10n + lastDigit;
    rest = rest / 10n;                       // BigInt division drops the remainder
  }
  return reversed * sign;
}
```

- **Script:** "I take the last digit with `% 10`, append it to the result by multiplying by 10 and adding, then remove it with `/ 10`. I handle the sign separately so negatives work."
- **Key decision:** BigInt, so long numbers stay exact. Regular JavaScript numbers lose precision above 9,007,199,254,740,991 (`Number.MAX_SAFE_INTEGER`).
- **Weak spot, raise it yourself:** "It only accepts BigInt. Calling it with a normal number like `1234` throws a TypeError, because JavaScript doesn't let you mix BigInt and Number. I'd fix that by converting first, or by offering a Number version."

  ```js
  // Accept normal numbers too
  if (typeof number === 'number') {
    if (!Number.isInteger(number)) throw new TypeError('Integer required');
    number = BigInt(number);
  }

  // Or a plain Number version
  function reverseNumber(n) {
    const sign = Math.sign(n);
    let rest = Math.abs(n), reversed = 0;
    while (rest > 0) {
      reversed = reversed * 10 + (rest % 10);
      rest = Math.trunc(rest / 10);          // Number division keeps decimals, so truncate
    }
    return sign * reversed;
  }
  ```
- **Likely follow-ups:**
  - *What does 1200 become?* `21`. Leading zeros disappear in a number. If they matter, the result has to be a string.
  - *What about 0?* The loop doesn't run, so it returns 0.
  - *Complexity?* O(d), where d is the number of digits.
  - *In Java or C, what could go wrong?* Overflow: reversing a large `int` can exceed its range, so you'd check before multiplying.

### Q4. Students and their advisors (SQL)

```sql
SELECT
  s.student_id,
  CONCAT(s.first_name, ' ', s.last_name) AS student_name,
  CONCAT(a.first_name, ' ', a.last_name) AS advisor_name
FROM Students AS s
LEFT JOIN Advisors AS a
  ON s.advisor_id = a.advisor_id
ORDER BY s.student_id;
```

- **Script:** "The question wanted every student, including those without an advisor. So I start from Students and LEFT JOIN Advisors. An INNER JOIN would silently drop David Wilson, who has no advisor. Advisors with no students, like Faith Lambert, don't appear, because the query starts from Students."
- **Weak spot, raise it yourself:** "Looking back, there's one thing I'd fix. In PostgreSQL, `CONCAT` ignores NULLs, so a student with no advisor gets a single space `' '` instead of NULL. The behavior also differs by database: MySQL's CONCAT returns NULL. To get a true NULL in PostgreSQL I'd write:"

  ```sql
  a.first_name || ' ' || a.last_name AS advisor_name          -- || stays NULL if any part is NULL
  -- or, explicit and portable:
  CASE WHEN a.advisor_id IS NULL THEN NULL
       ELSE CONCAT(a.first_name, ' ', a.last_name) END AS advisor_name
  ```
  *Catching your own bug calmly is a strong signal. Don't be embarrassed by it.*
- **Likely follow-ups:**
  - *How would you show "No advisor" instead of NULL?* `COALESCE(a.first_name || ' ' || a.last_name, 'No advisor')`.
  - *List only students WITHOUT an advisor?* Add `WHERE a.advisor_id IS NULL`.
  - *Count students per advisor, including advisors with none?* Start from Advisors: `SELECT a.advisor_id, COUNT(s.student_id) FROM Advisors a LEFT JOIN Students s ON s.advisor_id = a.advisor_id GROUP BY a.advisor_id`. Use `COUNT(s.student_id)`, not `COUNT(*)`, so empty advisors show 0.
  - *Performance on large tables?* Index `Students.advisor_id` (advisor_id on Advisors is likely the primary key already).

### Q5(a). Credit accumulation charts (Chart.js)

- **Script:** "I built two bar charts, All Students and Students with Disabilities, with the four benchmarks on a fixed 0-50 scale so the two charts can be compared fairly. I kept the brief's colors as an option, but by default I adjusted the red and green so color-blind readers can tell them apart. Values are written above each bar, and pointing at a bar highlights the same benchmark in both charts."
- **Key decisions:** same fixed y-axis on both charts (comparability); accessible palette; values printed on bars so nobody has to guess from the axis; animation turned off for users who set "reduce motion" in their system.
- **Likely follow-ups:**
  - *Why fix the y-axis at 50?* If each chart scaled itself, a 40 could look as tall as a 49 in the other chart. A shared scale makes the comparison honest.
  - *How is it accessible?* Color-blind-safe colors, an `aria-label` describing the values, reduced motion respected, values shown as text not only as bar height.
- **Improve:** add a small data table under each chart (or a "show as table" toggle). It's the most reliable option for screen-reader users and for people who want to copy numbers.

### Q5(b). Updating charts from the server (Chart.js + Node/Express + PostgreSQL)

- **Script:** "When the user picks a school and year, the page calls `GET /api/credit-accumulation?schoolId=…&year=…`. The Express server validates the input, queries PostgreSQL with bound parameters, reshapes the rows into one array per cohort, and returns JSON. The page checks the JSON and calls `chart.update()`, so the charts animate to the new values without reloading. A demo mode lets the page work on GitHub Pages without a server."
- **Key decisions:**
  - **Validation before the database** → 400 for bad input.
  - **Bound parameters (`$1`, `$2`)** → no SQL injection.
  - **404 vs 422:** 404 means no data at all for that school and year; 422 means the data exists but some benchmarks are missing, so I refuse to draw a misleading chart.
  - **`latestRequest` counter:** if the user changes filters quickly, an older, slower response could arrive last and overwrite the newer one. I number each request and ignore any that isn't the latest.
  - **Same origin:** the Express app serves the page and the API, so no CORS setup is needed.
  - **Status line with `role="status"`:** loading and error messages are announced to screen readers.
- **Likely follow-ups:**
  - *Why `value::float8` in the query?* The `pg` driver returns PostgreSQL `NUMERIC` values as strings to avoid losing precision. Casting to float gives real numbers in the JSON, which is fine for chart values.
  - *How would you make it faster?* The data changes rarely (yearly), so cache it: HTTP `Cache-Control`/ETag headers, or an in-memory cache on the server. The primary key `(school_id, academic_year, cohort, benchmark)` already serves the lookup as an index.
  - *What about security?* Input validation and bound parameters are in. I'd add HTTPS, authentication if the data isn't public, and rate limiting.
  - *How would you test it?* Unit tests for the data reshaping; API tests with Jest + Supertest for 200/400/404/422; a quick check of the page with a screen reader and keyboard only.
  - *How would you validate the school ID more tightly?* Use the real DBN format: `/^\d{2}[MXKQR]\d{3}$/` (district, borough letter, school number).
- **Improve:** cancel stale requests with `AbortController` instead of only ignoring them; caching; tests; tighter DBN validation.

---

## 4. Explain the advanced details in plain words

Panels often point at the most advanced line and ask "why did you do this?" Practise one sentence for each.

| In your code | Plain-words explanation |
| --- | --- |
| `WeakMap` (highlighted bar per chart) | A map whose keys are objects. It remembers which bar is highlighted on each chart without adding properties to the chart, and it doesn't stop the chart from being garbage-collected. |
| `Chart.Tooltip.positioners.besideBar` | A custom tooltip position: the tooltip sits beside the middle of the bar so it doesn't cover the value printed on top. |
| `valueLabels` plugin | A small Chart.js plugin that draws each value above its bar, and counts up while the bar animates. |
| `??=` | "Assign only if it's null or undefined." Used to create each chart once, then only update its data. |
| `?.` and `??` | Optional chaining and a default: read a value safely if something might be missing. |
| `prefers-reduced-motion` | Respects the user's system setting and turns animation off for people sensitive to motion. |
| `role="status"` | Tells screen readers to announce status messages (loading, errors) without interrupting the user. |
| `chart.update('none')` | Redraws immediately with no animation, used for hover highlighting so it feels instant. |
| `Object.fromEntries(new FormData(form))` | Turns the form's fields into a plain object like `{ schoolId, year, source }`. |
| Express error handler `(error, req, res, next)` | The 4-argument middleware catches any error, logs it, and returns a clean 500 without leaking details. |
| `pg` `Pool` | Reuses database connections instead of opening a new one for every request. |

---

## 5. Other technical questions they may ask

- **JavaScript:** `let`/`const`/`var`; `==` vs `===`; promises and `async/await`; event loop basics; `map`/`filter`/`reduce`; closures.
- **Front end:** React components and state (or Angular, whichever you know best); fetching data with loading/error states; responsive layout with CSS Grid/Flexbox.
- **Accessibility (WCAG 2.1 AA):** semantic HTML, labels on form fields, keyboard navigation, color contrast (4.5:1 for text), alt text, table headers.
- **SQL:** INNER vs LEFT JOIN; `WHERE` vs `HAVING`; `GROUP BY`; window functions (`ROW_NUMBER`, `RANK`); indexes; handling NULLs (`COALESCE`, `IS NULL`).
- **APIs:** REST methods and status codes; JSON; validation; why bound parameters prevent SQL injection.
- **Data context:** suppressing small groups (e.g. under 5 students) to protect privacy; showing missing data honestly instead of as 0.

---

## 6. Behavioral stories (STAR: Situation, Task, Action, Result)

Prepare one real story for each, under 2 minutes. End with a result, ideally a number.

| Likely question | Your story (fill in) |
| --- | --- |
| "Tell us about a time you explained something technical to a non-technical person." | |
| "Describe a data or code problem you found and fixed." | |
| "Tell us about working with designers, analysts or other teams." | |
| "A time you received feedback on your code and what you did." | |
| "A time you had a tight deadline." | |
| "Why public education / why OSP?" | |

Tips: say **"I"** for what you did, not only "we." Short pauses are fine. "Let me think for a second" is a normal thing to say.

---

## 7. If contract or start date comes up

- **Notice period:** "My current contract requires two months' notice. I'll ask to be released earlier, and I'm confident I can start within 4-6 weeks of a signed offer."
- **Rate and terms:** "I'd like to discuss that with [the contracting firm], but I'm flexible and very interested in the role."
- Don't give a firm date you can't keep.

---

## 8. Your questions for the panel (pick 3)

1. "What would I work on in the first three months?"
2. "Which tools or dashboards would I be most involved with: the School Quality Snapshot, the Performance Dashboard, or something new?"
3. "How do developers, analysts and designers work together on a new feature?"
4. "What does the tech stack and release process look like?"
5. "What makes someone really successful on this team?"
6. "What are the next steps in the process, and the timeline?" (always ask this one last)

---

## 9. Checklist

**Wednesday evening**
- [ ] Fix the README link (`tests/results.html` → `index.html`) and re-check the live page works
- [ ] Re-read all 5 answers; say each walkthrough out loud once
- [ ] Practise the two weak-spot answers (CONCAT NULL, BigInt) until they sound natural
- [ ] Fill in your introduction and STAR stories
- [ ] Test camera, microphone, internet, and the meeting platform (Teams/Zoom) with a test call
- [ ] Have the submission open in a browser tab, ready to share your screen
- [ ] Check the meeting time: **10:00 AM Eastern**

**Thursday morning**
- [ ] Quiet room, plain background, light in front of you (not behind)
- [ ] Laptop charged and plugged in; phone silent and out of reach
- [ ] Water, a notebook and pen; this document open on a second screen or printed
- [ ] Join 5 minutes early
- [ ] Look at the camera when you speak; say the person's name when answering their question
- [ ] If the connection drops, rejoin immediately and say "Sorry, I lost connection. Could you repeat the last question?"

**Afterwards (same day)**
- [ ] Send a short thank-you email (template below)

---

## 10. Thank-you email template

> **Subject:** Thank you – Web Developer, OSP panel interview
>
> Hello [Recruiter's name],
>
> Thank you for arranging today's panel interview. Please pass my thanks to [panel members' names, if known]. I enjoyed discussing my approach to the assessment and learning more about [something specific they mentioned, e.g. the plans for the School Performance Dashboard].
>
> The conversation made me even more excited about the role and the chance to help families and educators understand school data.
>
> I look forward to hearing about the next steps.
>
> Best regards,
> Oskar Wong
> [Phone number]
