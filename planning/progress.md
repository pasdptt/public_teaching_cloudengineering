# Authoring progress

**Resume from this file.** It records what exists, what has been validated and at what
level, and the single next concrete action. Do not restart the design from the brief.

Last updated: **2026-11-05** · Current stage: **A and B complete → C in progress** · tagged **v0.3.0**

> **Calendar compressed on 2026-11-05 (D-66 … D-70):** twelve teaching weeks, a midterm in
> week 8, the final exam in week 14, demonstrations in week 15. Six quizzes; Lab 6 is a
> one-week lab; the project runs one experiment and designs another.
>
> **All 15 weeks, all 6 labs and all 6 quizzes exist**, with quiz keys in the private
> repository. The two exam papers do not exist yet. The **project package is complete** — brief, milestones,
> rubric, and `project-guidance.md` in the private repository. What remains in Stage C is
> instructor solutions for Labs 2, 4 and 6.

---

## Next concrete action

> **The midterm paper and key** (private repository, `exam-papers/midterm.md`), written to
> `exams/README.md`: 60 marks, weeks 1–7, the four question kinds. It is needed before week 8
> and nothing else in the repository depends on it, so it can be written now. The final paper
> follows, starting from the former Quiz 7 key with new scenarios.
>
> **Then instructor solutions for Labs 2, 4 and 6.** These are the last three gaps in the private
> repository — Labs 1, 3 and 5 have theirs. Lab 2's is a set of completed starter scripts plus
> the three survivor checks; Lab 4's is the Cloud Run deployment and the load-experiment
> reference numbers; Lab 6's is the Terraform, the pipeline with its TODO blocks completed, and
> the Workload Identity Federation setup commands.
>
> **Lab 6's cannot be written honestly without a real project.** The WIF setup has never been
> executed, and it is the step most likely to be wrong. That makes the verification pass below
> a prerequisite for Lab 6's solution rather than a parallel task.

---

## Validation levels used in this repository

| Level | Meaning |
|---|---|
| **EXECUTED** | Actually run in this environment, output observed |
| **REVIEWED** | Read and checked for consistency, not executed |
| **NEEDS CLOUD** | Requires a real GCP account to verify; must not be claimed as working |
| **NEEDS INSTRUCTOR** | Requires a pilot run, a policy decision, or institutional information |

Nothing in this repository may be described as classroom-validated until an instructor has
piloted the labs under the intended access model.

---

## Stage A — course blueprint · COMPLETE

| Artefact | Status | Validation |
|---|---|---|
| `README.md` | done | REVIEWED |
| `.gitignore` / `.gitattributes` | done | REVIEWED |
| `planning/decisions.md` | done | REVIEWED |
| `planning/open-questions.md` | done | REVIEWED |
| `planning/progress.md` | this file | — |
| `planning/calendar-worksheet.md` | done, unfilled by design | NEEDS INSTRUCTOR (Q-01) |
| `planning/audit.py` | done | **EXECUTED** — passes clean |
| `course/syllabus.md` | done | REVIEWED |
| `course/learning-outcomes.md` | done | REVIEWED |
| `course/weekly-schedule.md` | done | REVIEWED |
| `course/workload-budget.md` | done | REVIEWED |
| `course/assessment-plan.md` | done | REVIEWED |
| `course/concept-to-gcp-map.md` | done | REVIEWED |
| `course/references.md` | done | REVIEWED — every URL fetched 2026-09-21 |
| `operations/cloud-access-and-fallback.md` | done | REVIEWED; trial terms verified 2026-09-21 |
| `operations/cost-model.md` | method + ceilings done; **per-lab figures deliberately absent** | NEEDS CLOUD for rates |
| `operations/publishing-checklist.md` | done | REVIEWED |
| `operations/student-setup.md`, `operations/cleanup.md` | placeholders only | — |
| `weeks/week-01…15/`, `labs/lab-01…06/`, `quizzes/`, `project/` | placeholders recording scope and constraints | — |
| Private instructor repo scaffolded | done | EXECUTED (`git init`) |

**Mechanical audit (`python3 planning/audit.py`) passes**, checking: all 11 relative links
resolve · all 15 weekly workload rows sum to exactly 180 · assessment weights total 100%
and 6 × 7.5% = 45% · 153 files scanned, no answer-key or credential-shaped content · all
nine CLOs present in the assessment plan · **all 15 weekly session plans sum to exactly 180
contact minutes, and all 15 weeks have authored guides and notes** (check 6, added and then
tightened 2026-09-22). Run it before every commit.

**One inconsistency was found and fixed during the audit:** Quiz 6 (week 12) had been
mapped to CLO-4 and to CLO-7 conceptual material taught in that same session. It now
assesses CLO-5 and CLO-6, and touches CLO-7 only through the cleanup thread students have
practised since Lab 2.

**Free-tier-first policy added 2026-09-21 (D-19 … D-22)**, on instruction to minimise cost.
Consequences: Q-03 resolved to Firestore on idle-cost grounds (D-20); Lab 2 uses an ephemeral
IP and deletes rather than stops its VM (D-21); ceilings cut from $30/$75 to $5/$15 (D-22);
`us-central1` became a condition rather than a preference (D-18). Expected spend per student
for the whole course is now **under $1**, with the external IP in Lab 2 (~$0.04) as the only
reliably charged item. Four further pricing sources were fetched and cited (R-09 … R-12), so
`operations/cost-model.md` now carries **verified rates** rather than empty cells.

**Facts verified 2026-09-21 by fetching official sources:**
- Free Trial: $300 credit, 90 days, new users only, payment method required for identity
  verification, workloads stop at expiry, upgrade to paid is manual. (R-01, R-02)
- Always Free tier limits for Compute Engine, Cloud Storage, Cloud Run, Pub/Sub, Logging. (R-01)
- `hashicorp/google` Terraform provider is on the 8.x line as of 2026-09-04. (R-03)

**Still deliberately absent:** the `e2-micro` on-demand rate. Two Compute Engine pricing
pages were fetched and neither returned usable E2-family figures. It turned out not to
matter — under D-19 that VM is free-tier — and no plausible-looking number was invented to
fill the gap. See R-04.

---

## Stage B — teaching foundation · COMPLETE

| Artefact | Status | Validation |
|---|---|---|
| `application/docapp/` — 11 modules, stdlib only | done | **EXECUTED** — runs, serves traffic, verified by curl |
| `application/tests/` — 47 standard tests | done | **EXECUTED** — all pass |
| `application/tests/test_lab01_filejobstore.py` — 14 acceptance tests | done | **EXECUTED** — fail as intended until the student implements `FileJobStore` |
| `application/tools/measure.py` | done | **EXECUTED** — produced real measurements at concurrency 1 and 4 |
| `application/Dockerfile` + `.dockerignore` | done | **REVIEWED, NOT BUILT** — no container runtime was available. Build on Apple Silicon and Intel before week 2. |
| `application/README.md`, `samples/` | done | REVIEWED |
| `operations/check_environment.py` | done | **EXECUTED** — 7 pass, 2 warn, 0 fail on the authoring machine |
| `operations/student-setup.md` | done | **REVIEWED** — Windows and macOS paths **not executed on those platforms** |
| `labs/lab-01/README.md` + `rubric.md` | done | REVIEWED |
| Instructor solution + teaching notes (private repo) | done | **EXECUTED** — reference `FileJobStore` passes all 14 lab01 tests and the 47 standard tests |
| `weeks/week-01…03/` teaching guides + student notes | done | REVIEWED |

**Gate passed?** Partly, and the gap is named rather than papered over:

- ✅ The application runs end-to-end and its tests pass.
- ✅ Lab 1's exercise has a verified reference solution.
- ⚠️ **Not verified on Windows or macOS.** Authoring happened on Linux. Both platform paths
  are reviewed, not executed.
- ✅ ~~The Dockerfile has never been built.~~ **Built and run 2026-11-16** on macOS, Apple
  Silicon, Docker Desktop (see that day's entry).
- ⚠️ **Novice completion time is an estimate only.** ~2 h guided + ~5 h independent. Nobody
  has been timed. `course/workload-budget.md` says why that number is worth little until a
  pilot happens.

### Real measurements recorded this session

From `tools/measure.py` against the local server, `DOCAPP_PROCESSING_DELAY_MS=200`, 12
requests, one run each, client and server on the same host (a Linux container, **not** a
student laptop), at concurrency 1 and 4.

**Measured, not illustrative.** The numbers are in the private repository only
(`lab-solutions/lab-01/teaching-notes.md`): they are Lab 1's reference result, and producing
their own is the exercise, so they are printed nowhere public. (They were in this file until
2026-11-12, when `planning/leakcheck.py` found them.)

---

## Stage C — progressive development · IN PROGRESS

### DevOps added to the curriculum, 2026-09-22 (D-23 … D-28)

On instruction to cover DevOps for cloud engineers. A **re-sequencing**, not an addition on
top — 15 weeks and 180 min/week are fixed.

- **CLO-9** added: build and operate an automated delivery path across environments, and
  explain what each gate protects. Nine outcomes now.
- **CI is a thread from week 3**, not a week-12 topic. Lab 1 gained Part 6.
- **Lab 6 became a two-week lab (weeks 12–13)**: infrastructure and environments, then the
  delivery pipeline. The week-13 synthesis lecture moved to week 14.
- **GitHub Actions + keyless Workload Identity Federation.** No service-account key exists
  anywhere in this course.
- **Two environments, `dev` and `prod`**, from one configuration and two variable files.
- **Every week still totals exactly 180 minutes** (verified by `audit.py`). Week 3 gave up
  5 minutes of reading for CI setup; week 13 splits 110/50 between Lab 6 and the project.
  The project lost ~1.5 h, recorded as a deliberate trade in D-28 because it now inherits a
  working pipeline instead of building one.

### Authored this session

| Artefact | Status | Validation |
|---|---|---|
| `.github/workflows/ci.yml` | done | **EXECUTED** — YAML parsed and asserted; every command it runs was executed locally and passes |
| `.github/workflows/deploy.yml` (Lab 6 starter, TODOs) | done | **EXECUTED** — YAML parsed; the `needs: test` gate and the `contents:read`/`id-token:write` permissions asserted programmatically |
| `labs/lab-01/` Part 6 + rubric band B1b | done | REVIEWED |
| `labs/lab-02/README.md` + `rubric.md` | done | REVIEWED |
| `labs/lab-02/starter/` — 7 scripts | done | **EXECUTED** — `bash -n` clean on all 7; the config, project-id, free-tier-region and firewall-range guard rails each triggered correctly in isolation |
| `labs/lab-06/README.md` + `rubric.md` | done | REVIEWED |
| `infra/` — Terraform, 4 `.tf` + 2 tfvars examples | done | **HCL PARSES** (verified with a parser). `terraform validate`/`plan` **NOT run** — no binary, no project. Provider schemas and argument names are reviewed, not verified. |
| `operations/cleanup.md` | done | REVIEWED |
| `weeks/week-04`, `week-05` guides + notes | done | REVIEWED |
| `weeks/week-12…14` placeholders | corrected to the new structure | — |
| Course docs updated for CLO-9 and the re-sequence | done | **audit.py passes**, now checking CLO-1…9 |

### Lab 3 authored (2026-09-22)

| Artefact | Status | Validation |
|---|---|---|
| `tests/contracts.py` — shared backend contract | done | **EXECUTED** — the storage and job-store rules now live once and run against every backend; suite grew 47 → **62 tests**, all passing |
| `docapp/gcs_storage.py`, `docapp/firestore_jobstore.py` (student stubs) | done | **EXECUTED** — parse, import lazily, and raise actionable errors; wired into both factories without breaking the zero-dependency local path |
| `tests/test_lab03_cloud_backends.py` | done | **EXECUTED** — 22 tests **skip cleanly** with nothing configured, so they never run or bill by accident |
| `requirements.txt` — pinned clients | done | **MEASURED** — the two libraries add ~63 MB to site-packages (storage ~39, firestore ~24), which is what justified using them rather than hand-rolling the REST API against the 0.5 GiB Artifact Registry allowance |
| `labs/lab-03/README.md` + `rubric.md` | done | REVIEWED |
| `weeks/week-06`, `week-07` guides + notes | done | REVIEWED |
| Instructor reference backends (private repo) | done | **NOT EXECUTED** — reviewed against google-cloud-storage 3.x and google-cloud-firestore 2.x; no project was available |

### Lab 4 authored (2026-09-22)

| Artefact | Status | Validation |
|---|---|---|
| `labs/lab-04/README.md` + `rubric.md` | done | REVIEWED |
| `labs/lab-04/starter/` — `lib.sh`, `config.env.example`, 7 scripts | done | **EXECUTED** — `bash -n` clean on all 8; all **seven guard rails triggered correctly in isolation** (missing config, unedited project id, non-free-tier region, `MIN_INSTANCES != 0`, `MAX_INSTANCES > 10`, non-numeric max, and the all-valid path) |
| `tools/instances.py` — counts the instances answering a burst | done | **EXECUTED** — run against a live local server at concurrency 10 and 30 |
| `tools/measure.py` — repeatable `--header` (D-29) | done | **EXECUTED** — run with and without headers; existing behaviour unchanged |
| `tests/test_two_instances_disagree.py` — 3 tests | done | **EXECUTED** — suite grew 62 → **65 tests, all passing** |
| `docapp/app.py` — listen backlog raised to 128 | done | **EXECUTED** — see below |
| `Dockerfile` — `/app/data` created and chowned (D-33) | done | **REVIEWED, NOT BUILT** — still no container runtime in any authoring session |
| `weeks/week-08`, `week-09` guides + notes | done | REVIEWED |
| `operations/cleanup.md` — Lab 4 rows, service-account row, registry check | done | REVIEWED |
| `audit.py` check 6 — session plans sum to 180 | done | **EXECUTED** — found 6 real defects, see below |

**Nothing in Lab 4 has been run against Google Cloud.** No `gcloud` command in it has been
executed, no image has been built, no service deployed. Every command is reviewed against
current documentation and none is verified. Specific things a pilot must confirm
(**NEEDS CLOUD**): that `gcloud auth print-identity-token` is accepted by a private Cloud Run
service without an explicit `--audiences`; that the roles a student picks in
`04-runtime-identity.sh` are sufficient and minimal; that the Part 3 fan-out reproduces often
enough to teach with; and that a 15-minute idle really scales to zero.

**Two real bugs were found and fixed while authoring, neither by running the lab:**

1. **The server's listen backlog was the stdlib default of 5**, so roughly a third of a
   30-request concurrent burst was refused by the operating system before Python saw it.
   Invisible at the concurrency Labs 1 and 3 use, and it would have corrupted the local
   baseline Lab 4 compares against. Raised to 128 in `docapp/app.py`; the same burst now
   completes 60/60 with zero failures. **Measured before and after.**
2. **The container image could not have started on Cloud Run.** `/app` is owned by root, the
   process runs as `appuser`, and `LocalStorage` calls `os.makedirs` at startup. Fixed in the
   Dockerfile (D-33) — but still not built, so this is reasoning, not evidence.

### A course-wide defect found and fixed (D-32)

Adding the session-plan check to `audit.py` immediately failed **six of the seven authored
teaching guides**: weeks 1, 2, 3, 5, 6 and 7 had session plans summing to 190–220 minutes
against a fixed 180-minute contact block. Only week 4 was correct.

Nothing had caught it — the existing workload check covers independent study only. All six
were rebalanced by trimming concept blocks; **the 60-minute practical and every quiz were
left untouched**, because the last block is what actually gets cut on the day. Section
headings carrying their own durations were corrected to match, and
`course/weekly-schedule.md`'s envelope sentence now accounts for the break rather than
implying 180 minutes of teaching plus a break.

### Lab 5 authored (2026-09-22)

| Artefact | Status | Validation |
|---|---|---|
| `labs/lab-05/README.md` + `rubric.md` | done | REVIEWED |
| `labs/lab-05/starter/` — `lib.sh`, `config.env.example`, 7 scripts | done | **EXECUTED** — `bash -n` clean on all 8; the new message-retention guard triggered correctly on all five cases (empty, non-numeric, too short, too long, valid) |
| `docapp/threadqueue.py` — supplied local broker (D-35) | done | **EXECUTED** — async delivery, reproducible duplicates, bounded retry and dead-lettering, all covered by 9 new tests |
| `docapp/pubsub_queue.py` — student stub, two TODOs | done | **EXECUTED** — parses, imports lazily, raises actionable errors |
| `docapp/app.py` — `POST /tasks/process` push endpoint | done | **EXECUTED** — exercised over a real socket by 4 tests |
| `config.py` / `queue.py` / `wiring.py` — three queue backends | done | **EXECUTED** — factory now takes the whole Config; all call sites updated |
| `tests/test_threadqueue.py` — 9 tests | done | **EXECUTED** — suite grew 65 → **74 tests, all passing** |
| `tests/test_lab05_queue.py` — 16 acceptance tests | done | **EXECUTED** — 14 offline tests **fail against the stub and pass against the instructor reference** (D-39); the 2 real-Pub/Sub tests skip cleanly with nothing configured |
| `requirements.txt` — `google-cloud-pubsub==2.41.0` | done | **MEASURED** — adds only ~6 MB on top of storage + firestore, because grpc is already there |
| `weeks/week-10`, `week-11` guides + notes | done | REVIEWED |
| `operations/cleanup.md` — subscription rows, teardown ordering | done | REVIEWED |
| Instructor reference (private repo) | done | **PARTLY EXECUTED** — `decode_push_envelope` verified against all 14 offline tests; `PubSubQueue.submit` reviewed against google-cloud-pubsub 2.x and **not run** |

**The cloud half of Lab 5 has not touched Google Cloud.** No topic, subscription or
deployment was created. Specific things a pilot must confirm (**NEEDS CLOUD**): that the push
subscription's two IAM grants are as the lab describes; that dead-lettering fires at the
configured attempt count; that the retry intervals are wide enough to produce a readable
timeline in Part 5; and that `PubSubQueue.submit` works as the private reference has it.

**Measured while authoring:** adding `google-cloud-pubsub` to a tree that already has
`google-cloud-storage` and `google-cloud-firestore` costs about **6 MB**, not the ~40 MB the
package looks like in isolation, because grpc is already pulled in by Firestore. The marginal
cost of a dependency depends on what is already there. Recorded in `requirements.txt`, along
with the fact that the earlier 63 MB Linux figure and today's 80 MB macOS/arm64 figure for
the first two packages disagree — a platform difference, not worth chasing, and not silently
overwritten.

### Week 12 authored, and the infrastructure gap closed (2026-09-22)

| Artefact | Status | Validation |
|---|---|---|
| `infra/main.tf` — rewritten, 14 resources (D-40, D-41) | done | **VALIDATED** — see below |
| `infra/variables.tf`, `outputs.tf`, both tfvars examples | done | **VALIDATED** — every `validation` block passes for both environments, and bad values are rejected |
| `infra/README.md` — status, provenance table, guard rails | done | REVIEWED |
| `labs/lab-06/README.md` + `rubric.md` — updated for Labs 4–5 | done | REVIEWED |
| `weeks/week-12` guide + notes | done | REVIEWED |

**The Terraform gap carried since the DevOps session is closed.** `tofu validate` **passes**
against the real `hashicorp/google` provider, which resolved to **8.3.0** under the `~> 8.0`
pin. Every resource type, argument name and type is now checked rather than reviewed; `fmt` is
clean; both variable files pass validation and deliberately bad values were confirmed to be
rejected.

**Caveat, stated rather than glossed:** validated with **OpenTofu 1.12.6**, not Terraform.
Homebrew no longer ships Terraform (BUSL), and OpenTofu is the drop-in D-03 already nominated.
Same HCL, same provider — a meaningful check, and not the same claim as "terraform validate
passes" (D-42). **`plan` and `apply` have still never been run**; they need a project and
credentials. Nothing in `infra/` has ever created a resource.

**Two real defects found, one of them only findable by validating:**

1. **A dependency cycle.** The push subscription declared `depends_on` both dead-letter IAM
   grants, and one of them is made *on the subscription*. Review had missed it across two
   readings; `validate` rejected it immediately. The fix is one line, and why one grant can be
   ordered and the other cannot is now a Lab 6 prediction question.
2. **The configuration would have deployed a broken service.** `DOCAPP_JOBSTORE` was never set,
   so Terraform would have brought up Cloud Run on the **in-memory job store** — the exact bug
   Lab 4 spends a week teaching. Week 12's practical would have handed students a broken
   environment and called it reproducible. Found by reading `infra/` against Labs 3–5 rather
   than by any tool.

### Week 13 authored, and three pipeline defects fixed (2026-09-22)

| Artefact | Status | Validation |
|---|---|---|
| `.github/workflows/deploy.yml` — rewritten (D-43…D-46) | done | **EXECUTED** — YAML parses; the `needs: test` gate, both permissions and the absence of any third, the empty `STATE_BUCKET`, the non-cancelling concurrency, the authenticated smoke test and the sha-tagged image are all asserted programmatically |
| `infra/versions.tf` — the backend, and why it is bootstrapped | done | **VALIDATED** — `tofu validate` and `fmt` still clean |
| `labs/lab-06/README.md` — Parts 4–6 rewritten | done | REVIEWED |
| `operations/cleanup.md` — teardown order, state bucket, WIF pool | done | REVIEWED |
| `weeks/week-13` guide + notes | done | REVIEWED |

**Three real defects in the pipeline, all of which would have bitten a student:**

1. **Local state in CI.** `terraform init` configured no backend, and a runner is a fresh
   machine every run — so the first deploy succeeds and the **second** fails on resources that
   already exist. Now a `TODO` with a bootstrapped state bucket behind it (D-43), and it turns
   out to be the best available motivation for the shared backend week 12 argues for
   abstractly.
2. **No workspace selection.** `dev` and `prod` would have shared one state file. Same class of
   bug, also invisible on a first run (D-44). Lab 6 now tells students to merge **twice**
   before concluding anything works, and asks what the two have in common.
3. **The smoke test could not reach its own service.** Since D-41 made the service private, the
   unauthenticated `curl` would have returned 403 on every healthy deployment (D-45).

**One thing named rather than minimised (D-46):** the deployer account has to create service
accounts and grant project-level IAM, so by the end of Lab 6 it is close to the most powerful
principal in the project, acting on whatever is on `main`. Teaching least privilege for eleven
weeks and then going quiet at the one genuinely hard point would have been the wrong call, so
`deploy.yml`, the lab and the notes all state it and invite a reasoned answer — including
"nothing, and here is why".

### Week 14 authored (2026-09-22)

| Artefact | Status | Validation |
|---|---|---|
| `weeks/week-14/teaching-guide.md` | done | REVIEWED — session plan sums to 180 (D-48) |
| `weeks/week-14/student-notes.md` | done | REVIEWED |

The last week with substantial new teaching content. Three things in it are new rather than
assembly:

- **The three-pass method for reading an architecture** — where state lives, where the
  boundaries are, what each identity may do — which is what both the peer review and the
  week 15 defence actually require.
- **Lock-in priced in weeks**, with a per-component table for the course's own application
  (D-50). Their `Protocol` seams made object storage cheap to move; Terraform and the queue's
  semantics are the expensive pieces, and seeing that is the payoff for a design decision made
  in week 2.
- **The structured peer review** (D-49): four written questions, answered in silence, and the
  author may not defend. Not graded.

Everything else is deliberately revision. Lab 4's confounds paragraph and Lab 5's
proves/does-not-prove paragraph are named in the guide as the rehearsals they were, and their
rubric language is reused rather than reinvented.

### Week 15 authored — **all 15 weeks now exist** (2026-09-22)

| Artefact | Status | Validation |
|---|---|---|
| `weeks/week-15/teaching-guide.md` | done | REVIEWED — session plan sums to 180 (D-51) |
| `weeks/week-15/student-notes.md` | done | REVIEWED |
| `planning/audit.py` check 6, tightened (D-54) | done | **EXECUTED** — verified by deliberately reverting two files and confirming three problems reported |

The placeholder contradiction flagged last session is resolved: week 15 is **120 min
demonstrations · 30 synthesis · 30 cleanup and reflection**, which is what
`course/weekly-schedule.md` has said since Stage A. Twelve minutes × ten groups is 120
exactly, so the timing is a constraint rather than a suggestion.

Two things in the guide are operational rather than conceptual, and both are deliberate:
**teardown happens in the room and is watched** (D-52), because it is the last opportunity
before the trial lapses; and a student who **finds** a resource still running is told
explicitly that this is a good outcome (D-53), because the alternative is a cohort with an
incentive not to look.

The guide also carries the "after the session" list that this repository has been accumulating
debts against all along: **every "Observed pilot time" field still says *not yet measured***,
and week 15 is the session that ends that. Demonstration timings, teardown timings and per-lab
completion times all get recorded in the private repository.

**The audit that let the week 15 defect through is now the one that catches it.** Check 6
requires all 15 weeks to have an authored guide and authored student notes, and reports a
reverted placeholder rather than skipping it.

### Quizzes 1–7 authored, with keys (2026-09-30)

| Artefact | Status | Validation |
|---|---|---|
| `quizzes/quiz-01.md` … `quiz-07.md` | done | REVIEWED — each question checked against the student notes for the weeks it covers, and against the same-day rule |
| Private: `quiz-keys/quiz-01-key.md` … `quiz-07-key.md` | done | REVIEWED — expected answer, reasoning, misconceptions, partial-credit allocation and expected time for every question |
| `planning/audit.py` check 7 (D-57) | done | **EXECUTED** — verified on a scratch copy by breaking four things (a placeholder, a wrong total, a missing coverage line, a Terraform term in Quiz 6) and confirming four problems reported |

Every quiz is 12–15 marks and designed for 11–13 minutes of answering inside the 15-minute
block. **Those times are design estimates** and each key says so; the first delivery should
record the real distribution. Quiz 7 is the tightest, and its key says what to cut if it
overruns (Q4, never the CLO-8 questions).

Two design choices worth knowing before editing any quiz:
- **Quiz 4 assesses CLO-2 through Lab 2** (D-55), because it sits in the session that
  introduces managed execution and cannot use it.
- **Quiz 7 gives CLO-8 six of fifteen marks** (D-56), all answerable from the "what transfers"
  sections of weeks 8–13 and the Lab 6 Firestore compromise — not from week 14's concept block,
  which runs before the quiz on the same day.

### Found while authoring, and fixed (2026-09-30)

- **Lab 1 Part 2 and the week 2 shared-kernel demo assumed a Linux host.** On macOS and Windows,
  Docker Desktop runs containers inside a Linux VM. There the laptop's `ps aux` never lists the
  container, and the host's `uname -r` differs from the container's, so Demo 2 would have
  seemed to disprove its own point on the instructor's laptop. The course expects a
  Windows/macOS mix (D-10). Fixed: Lab 1 now uses `docker top`, which works everywhere, and
  explains the Docker Desktop case. Demo 2 compares two containers from different
  distributions, and the teaching guide turns the mismatched host line into a teaching moment.
  The private Lab 1 notes and Quiz 2 key were updated to match.
  REVIEWED, not executed. **Needs one run on a Mac or Windows laptop before week 2.** →
  Mac done 2026-11-16 (`docker top` and the mismatched host kernel both behave as written);
  Windows still not run.

### Project brief authored (2026-09-30)

| Artefact | Status | Validation |
|---|---|---|
| `project/rubric.md` | done | REVIEWED: criteria sum to the D-16 band weights (25/20/25/20/10); levels and caps follow the Lab 6 rubric's form |
| `project/milestones.md` | done | REVIEWED against weeks 10–15, the workload budget and the week 13/14 teaching guides. Includes the one-page proposal template |
| `project/brief.md` | done | REVIEWED against `assessment-plan.md` §Project, the workload budget, the week 10–15 notes and guides, the cost model and the fallback plan. Links checked by `audit.py` |

The shape is **a baseline every project meets (B1–B7), plus one extension from a menu of four
or the student's own** (D-58). Every menu option is something an earlier lab asked students to
describe and not build, so the project finishes work the course has already set up.

### Calendar compressed to twelve teaching weeks (2026-11-05)

Instruction: teaching may not exceed 12 of the 15 weeks; the rest is for exams and project
presentations. Answered: midterm **and** final; one exam week mid-semester, two at the end;
compress the end, keep the foundations. Decisions D-66 … D-70.

| Change | Status | Validation |
|---|---|---|
| Week folders renumbered (8→9 … 11→12), 12 + 13 merged into `week-13`, new `week-08` (midterm), `week-14` rewritten (final + peer review), `week-15` updated | done | `audit.py`: 15/15 guides sum to 180, 15/15 notes authored |
| Every week reference in both repositories remapped by one script (8→9, 9→10, 10→11, 11→12, 12→13; ranges collapsed), then the semantic leftovers fixed by hand (`grep` for Quiz 7, two-week Lab 6, weeks 12–13, two experiments) | done | REVIEWED. `decisions.md` and this file were deliberately **not** remapped — they are history; `decisions.md` now says how to read old week numbers |
| Weights 10/30/30/15/15, exam format | done, **DEFAULT** (D-68) | `audit.py` sums them and checks every lab states 5% |
| Lab 6 one week, bootstrap script supplied | done | `bash -n` passes. **NOT RUN** against a project |
| Project: one experiment run, one designed; rubric band C re-split 13/7/5 | done, DEFAULT (D-69) | REVIEWED: band C still sums to 25 |
| Quiz 7 → `exams/final-practice.md` | done | `audit.py` fails if `quiz-07.md` reappears |
| `audit.py` check 8 (exam weeks keep 120 minutes) and the per-lab weight check | done | **Verified by breaking it**: a 110-minute midterm, a restored `quiz-07.md`, a rubric stating 7.5% and weights summing to 105 were each reported |

**Least tested number in the course now:** week 13's 75 concept minutes for infrastructure,
environments and pipelines (was 185 across two weeks). Watch it in the first delivery; the
guide says what to cut first.

Slide decks for weeks 1–3 are unaffected: their content and timings did not move.

### Slide decks, weeks 4–8, 14, 15 (2026-11-05)

Lecture decks for weeks 4–7, from each week's teaching guide, in the same theme and
conventions as weeks 1–3 (timing markers sum to 180; presenter notes carry commands, timing
and a guide pointer only). Short logistics decks for the three non-teaching weeks 8, 14 and
15. `audit.py` checks all ten decks. Rendered and inspected slide by slide; see
`course/slides/README.md`. Weeks 9–13 followed the same day; see below.

### Found while authoring the week 6–7 decks, and fixed (2026-11-05)

**The Class A / Class B claim about `exists()` was wrong.** The week 6 and 7 notes, the
`gcs_storage.py` docstring question, the Lab 3 rubric and the private solution all said that
testing existence by downloading the object spends a *Class A* operation. Checked against the
Cloud Storage pricing page: `storage.objects.get` is **Class B** whether it returns metadata
or the object's bytes; `objects.list` is Class A. The download's real cost is that it moves
the whole object to answer yes or no — egress from a laptop, and latency. All five places are
corrected, and the rubric tells the marker not to award "it's Class A" as the mechanism. The
Class A/B allowance asymmetry itself (writes and lists vs reads) was right and is unchanged.
Also fixed: the week 15 guide said every teardown listing should be empty, but
`gcloud iam service-accounts list` always shows the default service accounts Google creates.

### Slide decks, weeks 9–13 (2026-11-05)

Lecture decks for the five remaining teaching weeks, from each week's teaching guide, in the
same theme and conventions. **Every week of the course now has a deck.**

| Deck | Slides | Validation |
|---|---|---|
| `weeks/week-09/slides.md` | 36 | **EXECUTED** — rendered, every slide inspected |
| `weeks/week-10/slides.md` | 33 | **EXECUTED** — rendered, every slide inspected |
| `weeks/week-11/slides.md` | 35 | **EXECUTED** — rendered, every slide inspected |
| `weeks/week-12/slides.md` | 33 | **EXECUTED** — rendered, every slide inspected |
| `weeks/week-13/slides.md` | 43 | **EXECUTED** — rendered, every slide inspected |

`audit.py` passes with all 15 decks summing to 180 minutes. Each deck was rendered through
`render.sh` to PDF and HTML, then to one PNG per slide and inspected on contact sheets; the
rendered HTML was also measured for content running past the frame or the right edge (none).
Inspection found what measurement could not: Marp shrinks a code block with an over-long line
by a transform, so its font size reads unchanged. Four such blocks were rewrapped (the
README now says to keep code lines to 80 characters), a split
"250 / ms" was bound, one punch line was reworded to match the clock, a missing `cd` was added
before `tools/instances.py`, and the week 10 load curve became a drawn ASCII pair.

**The PDF path in `render.sh` now works** — first exercised here, on macOS with Chrome. Before
this it had never run. `render.sh` now passes `--no-stdin`: without it, Marp waits silently for
input whenever stdin is not a terminal (a background job, a script, CI), which looked like a
hang. Confirmed by running it as a background job.

The same 80-character check run over the older decks found two blocks in weeks 3 and 4 that
were being shrunk, both rewrapped and re-inspected. Week 4's metadata query now builds the URL
from an `MD=` variable, so the slide no longer matches the guide's one-line command character
for character; it is the same request.

Choices worth knowing when teaching from them:
- Lab 1's authoring measurements (4.82 vs 19.26 req/s) are in week 10's **presenter notes**
  only, never on a slide — the lab withholds them so students produce their own.
- Week 13 is the longest deck because it carries two former weeks; most of its slides are a
  single question, and its notes say what to cut first (from the guide).
- The week 9 guide says to leave the service on the *broken* configuration at the end of the
  session, while Lab 4 Part 3 ends with the fix. The deck says to leave it broken **if the fix
  has not been reached**. Worth settling in the guide.

### Review of the cloud material, and its eight blockers fixed (2026-11-06)

An expert review of the Terraform, pipeline, lab scripts and cost model found eight places
where a student following the instructions would get stuck. All eight are fixed. **None of the
fixes has been run against a real project** — they are REVIEWED, with `bash -n`, a YAML parse,
`tofu validate` and `tofu fmt -check` passing, and the changed week 13 slides rendered.

| Blocker | Fix |
|---|---|
| Lab 6 had no image to deploy: Labs 4–5 delete the registry, and a Lab 4 image has no Pub/Sub code anyway | New `labs/lab-06/starter/00-registry-and-image.sh`: recreates the repository, refuses to build the Lab 3/5 stubs, builds one image and prints it **by digest** |
| The pipeline could not read `envs/*.tfvars` (gitignored) | `dev.tfvars` and `prod.tfvars` are now committed; `.gitignore` and the Lab 6 rubric's automatic zero changed to match (zero for keys, state and secrets, not for configuration) |
| dev lived in the `default` workspace, so `workspace select dev` failed and the pipeline recreated dev | Part 2 now runs `terraform workspace new dev` |
| A prod "promotion" rebuilt the image under the same tag | `deploy.yml` builds only for dev, at most once per commit, deploys by digest; prod reads dev's running digest from Cloud Run and builds nothing |
| Dead-lettering could not work in Lab 5 (no service-agent grants; dead-letter topic had no subscription, so messages were lost) | `05-create-subscription.sh` makes both grants and a pull subscription on the dead-letter topic; Terraform gains the same subscription (15 resources now, every count updated) |
| `gcloud builds submit` leaves `gs://PROJECT_cloudbuild`, so Lab 4–5 verification always failed | Lab 4–5 teardowns delete it; inventories and `cleanup.md` list it |
| The project deploys through Lab 6's pipeline after Lab 6's teardown deleted it (and a pool id cannot be reused for 30 days) | Lab 6 destroys environments, images and the staging bucket only; pool, deployer and state bucket are kept and removed in week 15, state bucket last |
| `deploy.yml` failed red on every push from week 3 | Both jobs skip (grey) until the repository variable `DEPLOY_ENABLED=true` is set in Lab 6 Part 5 |

**Not yet fixed from the same review** — factual errors and risks, none of which stops a lab:
Firestore "waits for the reset rather than paying" (`cost-model.md`); Lab 5's "dead-letters
immediately on 4xx"; the week 11 "an unread dead-letter topic still costs storage" (a topic
stores nothing; the new dead-letter *subscription* does); the `deletion_protection` comment;
the "Public URL" output; the dev ack-deadline comment; the Lab 4 "role for writing logs" and
`objectAdmin` vs `objectUser`; the registry "dozen builds"; stale Lab 4/6 numbers in the cost
model; OpenTofu locally vs Terraform 1.9.8 in CI; the gitignored provider lock file; the smoke
test's ID token under federation (untested — `google-github-actions/auth` with
`token_format: id_token` is the documented route); the attribute condition on repository name
only; and public forks exposing students' solutions to each other.

**For the Lab 6 instructor solution (not yet written):** it must use the `dev` workspace, the
committed tfvars, digest-based promotion, and fifteen resources.

### Presentable decks on claude.ai (2026-11-09)

All fifteen decks are also published as claude.ai Slides artifacts (463 slides), generated from
the Marp Markdown by `course/slides/to_artifact.py` so the Markdown stays the one source. The
generated deck files are committed under `course/slides/artifact/`, with the fifteen links in
`artifact/decks.json` and the workflow in `course/slides/README.md`.

| Check | Result |
|---|---|
| Converter on all 15 decks | **EXECUTED** — 463 slides, same counts as the Marp decks; stops on unsupported Markdown rather than dropping it |
| Re-run gives identical files | **EXECUTED** — byte-identical, so regenerating makes no noise diffs |
| Layout | **EXECUTED, approximately** — rendered locally with headless Chrome at 1920×1080 and inspected on contact sheets (weeks 1, 9, 13, 15 and the converter's flagged slides). Two converter bugs found and fixed that way: blank Markdown table headers, and bold text containing inline code |
| On claude.ai itself | **NOT LOOKED AT** — the browser used here was not signed in to claude.ai. The local preview is close but is not the Slides runtime |

**Restyled the same day for consistency**, after the first look showed the type switching and
the titles jumping between slides: one typeface (Plex Sans; Mono only in code), every label in
one slot and every main line at one top margin, two title sizes (64, 88), and multi-line
statements joined into one heading. All fifteen decks regenerated, previewed locally and
republished to the same links.

**Then given colour**, to look more finished: navy covers with a blue stripe, solid-blue
section dividers, a top band on every other slide (blue, green for terminal, amber for cost),
tinted code blocks and table headers, and pale-blue question slides. The palette is defined
once in `to_artifact.py`, and every pair was checked against WCAG AA. Regenerated, previewed
and republished to the same fifteen links.

**Then matched to the instructor's own executive deck**, whose mood they preferred: warm paper,
a navy gradient for covers and section dividers with gold accents, Manrope titles over Inter
text, teal uppercase eyebrows naming the session part ("03 · Five characteristics"), navy code
cards, teal table headers and amber quotation callouts. Breaks are not numbered as parts. The
reference deck's overlapping-circle motif was tried on the covers and removed, since it meant
nothing in this course. All
pairs re-checked against WCAG AA; regenerated, previewed and republished to the same links.

Four slides are flagged by the converter as probably taller than the 792px they have (week 1
s39, week 4 s18, week 15 s04 and s11); the Slides viewer shrinks an over-full box's text, so
they need a look in the real viewer, not a fix in advance.

### Public/private separation audited, and gated (2026-11-12)

Before any midterm material exists, every file in this repository and all 27 pushed commits
were checked for exam questions, quiz-key text, lab solutions and grading guidance.

- **No key, paper, solution or teaching note has ever been committed.** The private
  repository has no remote.
- **One real leak was found and fixed.** Lab 1's reference measurements were in this file
  and in the week 10 speaker notes, although the lab withholds them on purpose. Both now point
  to the private teaching notes, and week 10 is republished.
  - The numbers remain in the history of commits `0ce2e42`, `b5a6a2a` and `5c6932b`. Removing
    them would mean rewriting public history. They are measured on one machine, so a student
    could not usefully copy them, and the history was left as it is.
- **The gate is now automatic.** Its three checks (paths, headings and credentials, and the
  fingerprint) are described in `operations/publishing-checklist.md`. It runs in the
  pre-commit and pre-push hooks (`.githooks/`, enabled in this clone) and as `audit.py`
  check 4. **EXECUTED**: a scratch clone with five planted leaks was tested, and every one
  was caught and the commit refused:
  - a quiz key under an innocent name;
  - a force-added `exams/midterm.md`;
  - a solution copied over its stub;
  - a quoted line of teaching notes;
  - the commit itself.

### Quiz papers and the final practice set made private (2026-11-12, D-71)

At the instructor's request:

- **Moved.** `quizzes/quiz-01…06.md` are now in the instructor repository's `quizzes/`, and
  `exams/final-practice.md` is in its `exam-papers/`. Both copies were checked byte for byte
  before the public files were removed.
- **Kept public.** `exams/README.md` gives the format, coverage and rules, and contains no
  questions.
- **References.** Every public reference now points to the private copy or says the paper is
  handed out in class.
- **Checks.**
  - `audit.py` check 7 reads the quiz papers from the private repository, and reports that it
    skipped them when that repository is absent.
  - `leakcheck.py` and `.gitignore` refuse `quizzes/`, `quiz-NN.md` and the practice set.
- **EXECUTED.** A quiz paper restored to its old path was refused by both name and content. A
  single quiz question pasted into the week 5 notes was refused by the fingerprint.

**Still public in history.** The papers were in pushed commits from 2026-09-30 (the practice
set from 2026-11-05) until today. The repository had no forks when checked, but anyone could
have read or cloned it in that time. Whether to rewrite the history, or set new questions for
any quiz not yet sat, is the instructor's decision.

### The instructor repository gets a private remote (2026-11-12)

The instructor repository is now at `github.com/pasdptt/private_teaching_cloudengineering_int`
(renamed the same day from `cloudengineering-instructor`; the local folder keeps its old name), created
**private**, and all 11 of its commits are pushed. Before the upload, its full history was
scanned and contains no credentials, student data or grades.

**EXECUTED** checks:
- the API reports `PRIVATE`;
- the owner is the only collaborator;
- there are no invitations and no deploy keys;
- it belongs to a personal account, so no organisation members can see it;
- an anonymous request for the page returns 404.

Its new `.githooks/pre-push` asks GitHub for the target's visibility and refuses any push that
is not `PRIVATE`. It was tested three ways: it allowed the real remote, refused this public
repository, and refused a non-GitHub host.

### Week folders rearranged for students (2026-11-13, D-72)

Each `weeks/week-NN/` now opens with a README of what to read, what to do and what is due.
The week folder holds:

- the student notes and slides;
- the lab that starts that week;
- the exam rules, in week 8;
- the project, in week 11.

The teaching guides moved to `course/teaching-guides/`. There were 68 moves, all made with
`git mv`, so each file keeps its history. References were rewritten in both repositories from
one path map: Markdown links were re-resolved from each file's old location, and bare paths
replaced as text.

- **Starter scripts.** They moved one folder deeper. Their paths to `application/` and
  `infra/` gained a `../`, in 4 scripts and in the `cd` commands in 2 lab READMEs and 2
  decks. Each was echo-tested from its new place, and all 26 scripts pass `bash -n`.
  REVIEWED and path-tested, not run against a cloud project.
- **Week READMEs.** They are generated from the schedule's summary table, the workload
  budget and the deck links, so they carry the same facts as the schedule.
- **Decks.** Every cover slide's speaker note names its guide path, so 26 slides across the
  15 decks were regenerated and republished to the same links.
- **Audit.** New check 10 fails on any retired path or reference, and failed first (120
  problems) before the move. Checks 6 and 8 read the new locations. Audit, leak check and
  170 relative links are clean.

### Week 2 rehearsed on a real Mac (2026-11-16)

The first execution of the container path. It ran on an Apple Silicon Mac with Python 3.15.2
(Homebrew, in a `.venv`) and Docker Desktop 29.9.3. All **EXECUTED**:

- **Environment check:** 10 passed, 0 warnings, 0 failures.
- **Application suite:** 74 passed, 52 deselected on Python 3.15. The pinned pytest 8.3.4
  works there.
- **`docker build` of `application/Dockerfile`:** succeeded first time, in 13 s, at 310 MB
  as Docker Desktop reports it. The container:
  - answers `/healthz`;
  - stores a document;
  - round-trips `X-Request-Id` into its log;
  - runs as `appuser`, with the application at PID 1;
  - reports `healthy` after 30 s.
- **Lab 1 Preflight, Part 1 and Part 2:** every command was run as written.
  - Inside the container, `/proc` lists `[1, 8]`.
  - `docker top` shows a different host PID.
  - `ps aux` on the Mac does not list the container, as the lab explains.
- **Week 2 Demo 1** (`Address already in use`, then `PORT=8081`) and **Demo 2**: both
  containers report `7.0.14-linuxkit`, and the Mac reports `27.2.0`, which is the Docker
  Desktop case the guide prepares for.
- **Lab 1 reference solution** (private): passes the acceptance tests and the full suite on
  3.15.

**Fixed from the rehearsal:**
- **The guide and deck said the `docker run` `/proc` demo prints "two or three PIDs".** It
  prints `[1]`.
- **Lab 1's `pytest -q` hid the summary line**, because `pytest.ini` already adds `-q`. The
  commands now show the counts a student should expect: `74 passed, 52 deselected`, then
  `5 failed, 9 errors`.
- **The guide now says to pull `python:3.12-slim` and `alpine` the day before.** The first
  pull is a download, and classroom Wi-Fi would stall the demo.

**Not covered:** Windows, and a second Mac. The 310 MB image size is the local figure. The
size that counts against Artifact Registry's 0.5 GiB is the compressed push, and that is
measured in Lab 4.

### GitHub 101 for students new to git (2026-11-16)

`operations/github-101.md` is a self-reading guide: about 45 minutes, not taught and not
assessed. It covers only what the course uses:

- setup and login (with a private commit email);
- forking, cloning and an `upstream` remote, and switching on Actions in a fork;
- the add / commit / push loop;
- reviewing your own diff before pushing, and reading a red run;
- what must never be committed, and what to do first if it is;
- picking up course fixes (**Sync fork**, or `git fetch upstream` and merge, including a
  conflict);
- safe undo commands;
- the course's own traps: CI runs only on `main` or a PR into it, a PR from a fork targets
  the course repo by default, and Lab 6's federation trusts the repository *name*.

**EXECUTED:** every git command in it was run against local stand-ins for the course repo
and a fork. Coverage:
- the save loop;
- all five undo rows;
- an upstream merge, and a conflict resolved by hand;
- the "fetch first" rejection and its fix;
- the detached-HEAD and untracked-files messages.

The GitHub web steps (Fork, Sync fork, enabling Actions, `gh auth login`) are REVIEWED, not
clicked through.

The guide is linked from the setup guide, week 1's README, Lab 1 Part 6 and its
troubleshooting, the main README and the syllabus. The setup guide now says to clone **your
fork**, matching Lab 1 Part 6.

Found while writing it:
- **`application/data/` was not ignored.** Lab 1 Part 1 writes stored documents there, so
  `git add .` would have committed them. It is now in `.gitignore`.
- **A Google key file downloaded under its default name** (`<project>-<hex>.json`) matches
  no ignore rule, and none can safely match it. The guide says so plainly instead of
  promising `.gitignore` will catch it.

### Labs handed in from a private repository, through Teams (2026-11-20, D-73)

The instructor chose GitHub for the work and Microsoft Teams as the portal, with **private**
repositories rather than public forks. That closes the public-fork exposure flagged in the
GitHub 101 entry above, and resolves Q-06 for the labs.

- `operations/lab-submission.md` is the student guide:
  - one private repository for all six labs;
  - each write-up in `submissions/lab-0N/README.md`, one numbered section per
    What-to-submit item;
  - evidence as text, not screenshots;
  - predictions committed before the experiment;
  - a commit link turned in on the Teams assignment.
- `submissions/TEMPLATE.md` is the skeleton students copy.
- `operations/check_submission.py N` checks a write-up and prints the commit link to hand in.
  It looks for:
  - the file, and a section for each item, read from the lab's own What-to-submit list;
  - relative links that point at committed files;
  - personal home paths;
  - credential and token shapes anywhere in the repository;
  - that the work is committed and pushed;
  - that `origin` is not the course repository;
  - that the repository is private, when `gh` is available.
- GitHub 101 section 3 now makes a private copy (clone, rename `origin` to `upstream`, push
  to a new empty private repository, add the instructor). Sync fork is gone, and so are the
  fork-specific traps.
- Every lab's What to submit now names its `submissions/` path. Each week's Due row links
  the guide, and so do the syllabus, the assessment plan and the week 1 README. The week 1
  teaching guide has the instructor's side: Teams assignments, accepting invitations in bulk
  with `gh api`, and checking out a handed-in commit to run its tests.
- CI cost claims were re-checked (R-13, 2026-11-20). Private repositories draw on GitHub
  Free's included amount, $12 a month, which is about 2,000 Linux minutes. A CI run costs 2
  minutes, and without a payment method an exhausted allowance blocks runs. Lab 1 Part 6's
  cost paragraph now treats CI as an allowance, like the cloud free tiers.
- Lab 6's fork question is now about a copied `deploy.yml`, with the same answer: the
  attribute condition.
- `audit.py` check 1 no longer counts link syntax inside code blocks or code spans as links.

**EXECUTED:** `check_submission.py` was run against a scratch clone with a local bare
repository as `origin`. The scenarios were:
- no write-up;
- an unedited template with a personal path, a JWT-shaped token and an uncommitted image;
- committed but not pushed, with another file left dirty;
- pushed;
- the course repository as `origin`;
- a bad argument.

Each reported what the guide says it will, and the pushed case printed the link. The
section count matches each lab's list (9, 8, 8, 10, 10, 9). The course repository itself
raises no false credential alarm.

**REVIEWED, not clicked through:**
- creating a private repository on GitHub, and `gh repo create --source --push`;
- adding a collaborator and accepting invitations with `gh api`;
- the Teams **Add work → Link** and **Undo turn in** steps.

**Project added (2026-11-21).** The instructor chose the same route for the project. Guide
section 7 covers it:
- `submissions/project/proposal.md` in week 12, and `README.md` in week 15;
- a pair works in the owner's repository, because their Lab 6 pipeline trusts it;
- the partner is added only after Lab 6 is handed in;
- each partner commits under their own name;
- both partners turn in the same link.

`check_submission.py` now takes `proposal` and `project`. It reads the brief's 11 items, and
the contribution record is required only from a pair. The brief, the milestones and the week
12 and 15 Due rows point at the guide. Q-06 is resolved.

### No midterm: quizzes 15, labs 30, project 30, final 25 (2026-11-21, D-74)

The instructor changed the weights and removed the midterm.

- **The final** is now the only exam: 150 minutes, 75 marks, about half on weeks 1–7. Its rules
  moved to `weeks/week-14/exams.md`.
- **Week 8 is a consolidation week:** Quiz 4 (moved from week 9, paper unchanged), the answers,
  unmarked practice questions on weeks 1–7, the trial check, and a longer lab clinic. The guide,
  deck, notes and README were rewritten.
- **Week 9** uses Quiz 4's freed 15 minutes for its discussion prompt.
- **Week 14's** peer review is 20 minutes: two questions in the room, two in writing afterwards.
- **Also updated:**
  - the assessment plan, syllabus, outcomes map, schedule and workload budget;
  - the calendar worksheet and the slide index;
  - the week 7 and 13 hand-offs, and the project milestones;
  - the private repo's exam README, Quiz 4 and 5 headers, and the practice-set note.
- **`audit.py`:**
  - checks the new structure;
  - reports a returning midterm weight or week 8 exam block;
  - adds `week-08/exams.md` to the retired paths.

  Its per-lab weight check had globbed the old `labs/` folder since D-72, so it checked
  nothing. It now reads `weeks/week-*/lab-0*`, and passes.

**Still to write (private):** the four week 8 practice questions and their key, and the final
paper and key. Both are listed in `exam-papers/README.md`. The decks for weeks 7, 8, 9, 13 and
14 were regenerated and republished.

### Week 8 practice questions written (2026-11-26, D-74)

- **Four questions on weeks 1–7**, one of each kind the final asks, 5 marks each. They are in the
  private repo, `exam-papers/week-08-practice.md`, with a key beside it. Three are about the
  student's own Lab 1, Lab 2 and Lab 3 work. The key lists the four scenarios the final must not
  reuse.
- **The timing is now explicit**: ten minutes in pairs and two from the room, four times, in the
  week 8 guide and slide. The old wording could be read as 56 minutes in a 50-minute block.
  Week 7 now tells students to bring their Lab 1–3 write-ups.
- **`leakcheck.py`'s name rule** matched only `practice…` and `final-practice…`, so it would not
  have refused `week-08-practice.md`. It now matches `practice` anywhere in a file name, and
  `.gitignore` has `*-practice*.md`. The content fingerprint would have caught the file anyway.

### Week 3 pre-session fixes (2026-12-01)

- **Lab 1 Part 5 produced a false plateau.** After commands using `--requests 12`, it said to try
  concurrency 16 and 32, but the tool never has more requests in flight than it sends. Measured
  locally with a 200 ms delay: 57 req/s at both 16 and 32 with 12 requests, and 148 req/s at 32
  with 128. The lab, the week 3 slide and the guide now say to send at least four times the
  concurrency. The private Lab 1 notes say how to mark submissions made before the fix.
- **CI (Part 6) had no time in the session**, although the README and the schedule (D-23) said it
  did. It now takes the first 15 minutes of the practical block, so every student has pushed to
  the private repository Lab 1 is handed in from, with the instructor in the room. New slide; the
  deck is 37 slides.
- Smaller: "seven weeks before there is a queue" is nine (week 2 to week 11); the workload
  slide now matches the budget (20 reading, 160 lab); Lab 1 Part 1 says the second terminal
  must be in `application/` too.

### Still to author

The final paper and key (private, `exam-papers/`) · instructor solutions for Labs 2, 4 and 6.
Operational guidance is authored **with** each cloud exercise, never afterwards.

## Stage D — audit and package · NOT STARTED

Coverage, sequencing, assessment fairness, timing, trial restrictions, cost assumptions,
cleanup, student/instructor separation.

---

### Observed once, not reproduced: a RecursionError from the test suite

**2026-11-04.** One run of `python3 -m pytest` in `application/` ended with
`RecursionError: maximum recursion depth exceeded while calling a Python object`. It has
**not reproduced in roughly fifteen subsequent runs**, including five consecutive timed
full runs (74 passed, 52 deselected, exit 0, ~6.0s each).

Recorded rather than dismissed, because a suite that fails one run in fifteen is worse for
students than one that fails every time: the first teaches them to re-run until it is
green, which is exactly the habit Lab 6 week 13 argues against.

What is known:
- Exit code was **0** on every reproduction attempt; the suite is not failing its assertions.
- The likeliest suspects are the threaded tests — `test_concurrent_requests_are_all_served`
  (ten simultaneous HTTP submissions) and `MemoryJobStore`'s twenty-thread write test —
  interacting with `logs.py`, which writes to stdout under a lock while pytest is capturing
  stdout. A thread logging during capture teardown would fit the shape of the error.
- Not yet investigated: whether it is specific to Python 3.10, which is what this machine
  has. CI runs 3.10 and 3.12, so a version-specific flake would show there over time.

Next step if it recurs: run with `-p no:logging -s` to take pytest's capture out of the
picture, and check whether `logs.py`'s module-level lock is held across a `sys.stdout`
that pytest has already replaced.

### Slide decks, weeks 1–3 (2026-11-05)

Marp Markdown, one `slides.md` per week, shared theme, rendered output gitignored (D-65,
narrowing D-09). Decks cover the whole three-hour session and are derived from the teaching
guides, which stay authoritative for the teaching.

| Artefact | Status | Validation |
|---|---|---|
| `course/slides/theme.css` | done | **EXECUTED** — renders; light background and large type chosen for bright rooms |
| `course/slides/render.sh` | done | **EXECUTED** — `bash -n` clean; HTML path verified. PDF path verified later the same day (weeks 9–13, macOS with Chrome) |
| `weeks/week-01/slides.md` (41 slides) | done | **EXECUTED** — rendered to 40 PNGs and **inspected slide by slide; no overflow** |
| `weeks/week-02/slides.md` (38 slides) | done | **EXECUTED** — renders; not visually inspected |
| `weeks/week-03/slides.md` (37 slides) | done | **EXECUTED** — renders; not visually inspected |
| `course/slides/README.md` | done | REVIEWED |
| `audit.py` deck checks | done | **EXECUTED** — and it immediately caught a real defect: week 3's deck was missing its break divider, 170 minutes instead of 180 |

**Redesigned the same day** for a more professional look with the same minimalism: IBM Plex
in three roles (sans for content, serif only for lines meant to land, mono for commands and
labels), one accent colour, quiet paper dividers instead of solid blue, and a session clock on
every divider. Week 1 was rendered with the real faces and all 40 slides inspected. That look
found two defects, both fixed: prose wrapped in the source became ragged mid-sentence breaks
on the slide, and terminal slides shrank their commands because Marp's code auto-fit was
measuring a collapsed container. The earlier unverified centring is now confirmed.

Still unverified: a slide-by-slide look at weeks 2 and 3. (The PDF path was verified with the week 9–13 decks.)

Weeks 4–15 have no decks yet.

## Standing constraints for every future session

1. Do not re-ask about class size, TA support, OS mix, install access, or maximum group
   size. See `decisions.md` §A.
2. Never invent a benchmark number, a cost, a deployment result, or a student completion
   time. Label illustrative data `ILLUSTRATIVE — NOT MEASURED`.
3. Never commit an answer key, solution or grading guide to this repository.
4. Creating course material does not authorise provisioning billable cloud resources.
   Validate locally; list cloud checks that need a real environment.
5. If a task exceeds the 180-minute weekly budget, **simplify the task** — do not silently
   add homework.
