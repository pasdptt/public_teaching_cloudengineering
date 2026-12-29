# Calendar worksheet

The schedule in `course/weekly-schedule.md` is written as **relative weeks 1–15**. This
worksheet is the one place real dates are entered, and the one place the GCP trial
arithmetic is re-checked after they are.

Status: **filled 2026-12-03 (D-75)**, except week 15, which is not yet fixed. Sessions are on
Saturdays. Do not date the syllabus from anywhere else.

---

## 1. Fill in the teaching calendar

| Week | Date of session | Notes (holiday, deadline, break) |
|---|---|---|
| 1 | Sat 14 Nov 2026 |  |
| 2 | Sat 21 Nov 2026 |  |
| 3 | Tue 1 Dec 2026 | Make-up session |
| 4 | Sat 5 Dec 2026 | ← trial activation week |
| — | Sat 12 Dec 2026 | **No class.** Lab 2 has two weeks |
| 5 | Sat 19 Dec 2026 | Lab 2 due |
| 6 | Sat 26 Dec 2026 |  |
| 7 | Sat 2 Jan 2027 | Lab 3 due **Fri 8 Jan**, 23:59 |
| 8 | Sat 9 Jan 2027 | ← **Quiz 4** · practice questions · trial check (no teaching, no midterm) |
| 9 | Sat 16 Jan 2027 |  |
| 10 | Sat 23 Jan 2027 |  |
| 11 | Sat 30 Jan 2027 | ← project brief released |
| 12 | Sat 6 Feb 2027 | ← project proposal due, with Lab 5 |
| 13 | Sat 13 Feb 2027 | ← last teaching week · Lab 6 (one week) · design review |
| 14 | Sat 20 Feb 2027 | ← **final exam** · Lab 6 due · peer review (no teaching) |
| 15 | **not yet fixed** | ← demonstrations + final submission. The instructor wants everything finished by 20 Feb, and there is no Saturday left before it: week 15 needs a make-up session (as week 3 had), or to share a day with week 14 |

Twelve teaching weeks (1–7, 9–13), and three that do not teach (8, 14, 15) — D-66. If the
institution fixes its own exam week, put the final there and move **only** the exam; the
teaching sequence does not depend on which week it occupies, as long as it falls after Lab 6.
There is no midterm (D-74).

Also record: add/drop deadline · withdrawal deadline · final grade submission deadline ·
any institutional holiday that cancels a session · any week where the room or duration differs.

---

## 2. Re-run the trial-window check

The Free Trial is **90 days from the student's own signup date**, not from the start of
term (verified 2026-09-21, see `course/references.md` R-01). Students are instructed **not
to activate early** precisely so this window can be aimed.

Fill in:

```text
(a) Date of the Week 4 session (trial activation)         = Sat 5 Dec 2026
(b) Trial expiry for a student who activates on (a)       = (a) + 90 days = Fri 5 Mar 2027
(c) Date of the Week 15 session (demonstrations)          = not fixed; on or before 20 Feb 2027
(d) Final cleanup-verification deadline                   = Sat 20 Feb 2027 (day 77)
(e) Slack remaining                                       = (b) − (d) = 13 days
```

**Result, 2026-12-03: 13 days, one short of the rule below. Accepted (D-75)**, because the
calendar is fixed and ends on 20 Feb: no teaching week can slip past it. What would break it:
week 15 moved after 20 Feb by more than 13 days (6 March or later), or a student activating
more than 13 days after 5 Dec. A student who activates late (a failed signup retried, say)
gets correspondingly more slack, not less. A student who activated **before** 5 Dec has less:
ask in the session, and check their date against 20 Feb.

**Decision rule:**

| (e) | Action |
|---|---|
| ≥ 14 days | Acceptable. Record the result here and in `decisions.md`. |
| 0 – 13 days | Too tight. A single missed week consumes it. Choose one remedy below. |
| < 0 days | Plan does not work as written. A remedy is mandatory. |

**Remedies, in order of preference:**

1. **Move activation later.** Labs 2 needs cloud access from week 4, but Lab 2 can be
   re-sequenced one week later if weeks 1–3 absorb more local work. Cheapest fix.
2. ~~Compress the cloud phase.~~ **Already applied** (D-66, D-67): Lab 6 is a one-week lab
   in week 13, so the last billable lab work ends at the start of week 14.
3. **Institutional billing account** (Q-02), which removes the 90-day constraint entirely.
4. **Move the demonstration earlier** and use week 15 only for cleanup, reflection and
   written submission — demonstrations do not require live cloud resources if the
   experiments were recorded as evidence, though a live teardown demonstration does.

Do **not** remedy this by telling students to create a second account to regain
eligibility. That is against Google's terms and is not an option the course offers.

---

## 3. Check quiz and milestone placement against the dated calendar

Quizzes sit in weeks 2, 4, 6, 8, 11, 13; the one exam, the final, in week 14 (D-66, D-74). After
dating:

- [ ] No quiz falls in a week whose session is cancelled by a holiday.
- [ ] Every quiz assesses only outcomes taught in or before the **previous** week — re-check
      if any week was moved.
- [ ] The project proposal (week 12) does not land in the same week as a quiz **and** a lab
      deadline. It currently shares week 12 with the Lab 5 completion; the 180-minute budget
      for that week already accounts for this (`course/workload-budget.md`), but a shifted
      calendar can break it.
- [ ] Week 15 has the full 3 hours available; demonstrations need up to 120 minutes of it.
- [ ] Week 14 has the full 3 hours in one room, for the 150-minute written final. If the
      institution requires exams in a separate exam period, record where it moves and what
      the freed session is used for.

---

## 4. Record the outcome

Recorded as **D-75** in `planning/decisions.md` (2026-12-03). The template's original "D-19"
was already taken by the free-tier decision.
