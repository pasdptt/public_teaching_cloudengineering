# Decision log

Every entry is either **CONFIRMED** (settled by the academic team) or **DEFAULT**
(a design proposal adopted so work can proceed; revisable without redesigning the course).
Do not re-open CONFIRMED entries without recording a superseding decision here.

Last updated: 2026-11-05.

> **Week numbers in entries before D-66 use the calendar as it was then.** D-66 inserted a
> midterm in week 8 and merged weeks 12–13. To read an older entry: its weeks 1–7 are
> unchanged, 8→9, 9→10, 10→11, 11→12, 12 and 13→13, and its week 14 lecture is now week 14
> reading. The entries are left as written, because they record what was decided at the time.

---

## A. Confirmed academic requirements

| ID | Decision | Status | Note |
|---|---|---|---|
| A-01 | One shared course for junior/senior CS undergraduates and early graduate students | CONFIRMED | Same outcomes and standard for all — see A-09 |
| A-02 | ~10 students, one instructor, **no teaching assistant** | CONFIRMED | Constrains grading load and support design |
| A-03 | Prerequisites: some programming and basic Linux shell only | CONFIRMED | No assumed cloud, networking, OS, DB, Docker or distributed-systems background |
| A-04 | Mixed Windows and macOS student machines, with install permission | CONFIRMED as a planning assumption | Must still be **verified** by the Week 1 environment check (see D-11) |
| A-05 | 15 weeks × 3 contact hours | CONFIRMED | |
| A-06 | Session shape: ~90 min instruction · ~30 min discussion/quiz · ~60 min guided practical | CONFIRMED | Quizzes consume discussion time, never extra contact time |
| A-07 | Independent workload ≈ 180 min/week **total** | CONFIRMED | Includes reading, quiz prep, labs and project |
| A-08 | GCP as workbench, funded by the $300 / 90-day new-user trial, subject to eligibility | CONFIRMED | Terms re-verified 2026-09-21, see `course/references.md` R-01 |
| A-09 | Identical required work, outcomes and grading criteria for undergraduates and graduates | CONFIRMED | Enrichment is optional and never assessed differently |
| A-10 | ~~Assessment = biweekly quizzes + substantial labs + project. No midterm or final exam~~ | **SUPERSEDED by D-66** (2026-11-05) | The instructor asked for a midterm and a final exam when the teaching was cut to twelve weeks |
| A-11 | Project groups of one **or two** students; two is the hard maximum | CONFIRMED | Individual accountability required either way |
| A-12 | Balanced emphasis: conceptual understanding *and* application engineering | CONFIRMED | |
| A-13 | Claude Code authors and maintains this repository | CONFIRMED | |

---

## B. Decisions taken in this session (2026-09-21)

| ID | Decision | Rationale |
|---|---|---|
| D-01 | **Two-repository split from the start.** This public repo holds student-facing material only; a sibling private repo `../cloudengineering-instructor` holds quiz keys, lab solutions, delivery guide and pilot evidence. | The git remote is a **public** GitHub repository — **verified 2026-09-29** via `gh repo view --json visibility` → `PUBLIC`. (Until then this was inferred from the repository's name and recorded as fact; the inference happened to be right, but it was not evidence.) Deleting a key later does not remove it from public history. Chosen by the instructor over gitignoring an `instructor/` folder. |
| D-02 | ~~**Assessment weights: quizzes 20% · labs 45% · project 35%.**~~ **Superseded by D-68.** | Confirmed by the instructor. Lab-heavy weighting matches a course with no exam and a "measure then explain" emphasis. |
| D-03 | **Terraform** is the infrastructure-as-code tool, pinned to the `hashicorp/google` provider `~> 8.0`. | Chosen by the instructor. Widest free documentation and strongest employability transfer. Licence note: Terraform CLI is BUSL-1.1 since v1.6; classroom and course-authoring use is not a competing offering, so it is unrestricted here. OpenTofu remains a drop-in fallback if the licence ever becomes an institutional issue — the course teaches the declarative model, not vendor syntax. |
| D-04 | **Semester dates deferred.** The schedule is authored as relative weeks 1–15; `planning/calendar-worksheet.md` is the single place where real dates, holidays and institutional deadlines get filled in. | Instructor will supply dates later. The trial-window arithmetic in `operations/cloud-access-and-fallback.md` must be re-run once dates exist — it is not safe to assume 15 consecutive weeks. |
| D-19 | **Free-tier-first.** Every cloud lab is designed to fit inside Google Cloud's **Always Free** tier. The $300 trial credit is a *buffer against mistakes*, not the budget. A lab that cannot be done for ~$0 is redesigned, not funded. | Instructor instruction, 2026-09-21: minimise cost, free tier preferred. Verified free-tier limits (R-01, R-09…R-12) make this achievable for all six labs. Target spend per student for the whole course is now **under $5**, not $30. |
| D-20 | **Lab 3's managed data service is Firestore**, using the project's single free **`(default)`** database. Resolves Q-03. | Decided on idle cost, exactly as D-14 required. Firestore has **no fixed or idle charge** and a real free quota: 1 GiB stored, 50,000 reads / 20,000 writes / 20,000 deletes per day (R-11). **Cloud SQL was rejected**: it has no free tier and bills per hour whether or not anything connects, so one student forgetting to delete an instance would cost more than every other lab in the course combined. Note: only one free database per project, and a *named* (non-default) database does not qualify. |
| D-21 | **Lab 2 uses an ephemeral external IP, never a reserved static one**, and the VM is deleted (not merely stopped) at the end of each session. | An **unattached reserved static IP costs $0.01/hour — double the $0.005/hour rate for one attached to a running VM** (R-09). A static IP also counts as "in use" while its VM is merely *stopped*. This is the course's best cost lesson and its most likely orphan, so the lab both avoids it and teaches it. |
| D-22 | **Revised spending ceilings:** under **$5** per student for the whole course; **$15** hard stop. | Follows from D-19. The previous $30/$75 figures were sized for a credit-funded course, not a free-tier one. |

---

## B2. DevOps added to the curriculum (2026-09-22)

Instruction: the course must cover DevOps for cloud engineers, including CI/CD and
environment management. Fifteen weeks and ~180 min/week are fixed, so this is a
re-sequencing, not an addition on top.

| ID | Decision | Rationale |
|---|---|---|
| D-23 | **CI is a thread from week 3, not a topic in week 12.** A GitHub Actions workflow runs the existing test suite on every push, starting as Part 6 of Lab 1. Students live with a pipeline for ten weeks before they are taught what one is. | The tests already exist from Lab 1, so CI costs about 20 minutes to set up and roughly 15 minutes of teaching. By week 13 "the pipeline" is something they have experience of rather than a diagram. Same reasoning as introducing idempotency in week 2 and the queue in week 10. |
| D-24 | **Lab 6 becomes a two-week lab across weeks 12–13: "Delivery, environments and reproducibility."** Week 12 is declarative infrastructure and environment management; week 13 is the delivery pipeline and pipeline security. The former week-13 architecture-synthesis lecture folds into week 14. | CI/CD and environment management are one subject — a pipeline that cannot target a named environment is a script, and an environment you cannot deploy to is a diagram. Splitting them across two labs would teach both badly. |
| D-25 | **CLO-9 added:** build and operate an automated delivery path across environments, and explain what each gate protects. | Chosen over folding it into CLO-7. An outcome that is taught but not separately assessed becomes decorative, and this is the part of the course an employer most directly means by "cloud engineer". Quiz 6 and Quiz 7 both cover it, and it has its own rubric line in Lab 6 and the project. |
| D-26 | **CI platform: GitHub Actions, authenticating to Google Cloud with keyless Workload Identity Federation.** No service-account key is ever created. | Actions minutes are **free for public repositories** (R-13), and this course repository is already public, so CI costs nothing. WIF is Google's own recommended method and the `google-github-actions/auth` documentation explicitly warns against exporting service-account keys (R-14). That turns the course's standing "never embed credentials" rule into something students implement rather than recite, and OIDC federation is a pattern that transfers to every other provider. Cloud Build remains available and is discussed; it is not the taught path. |
| D-27 | **Two environments: `dev` and `prod`.** One Terraform configuration, two variable files. | Enough to teach parameterisation, promotion, config/secret separation and why prod is not dev with a different name. A third environment would double the resources for no new concept, and risks pushing past the single free `e2-micro` and the single free Firestore database per project (D-19, D-20). |
| D-28 | **The project's reproducible-deployment requirement is satisfied by reusing the Lab 6 pipeline**, not by building a new one. | Protects A-07: the project must not become a second implementation workload. Weeks 13–15 give the project ~345 minutes of independent time (down from ~455 before this change), which is workable **only** because the delivery path already exists. If a pilot shows otherwise, the first remedy is to reduce the project's experiment requirements, not to extend the week. |

**Consequences recorded elsewhere:** `course/learning-outcomes.md` (CLO-9 and a revised map),
`course/weekly-schedule.md` (weeks 12–14), `course/assessment-plan.md` (quiz coverage, Lab 6
spans two weeks), `course/workload-budget.md` (weeks 2, 3, 12, 13 re-balanced; every week
still totals exactly 180), `labs/lab-06/`, `infra/`, and `.github/workflows/`.

---

## B3. Decisions taken while authoring Lab 4 (2026-09-22)

| ID | Decision | Rationale |
|---|---|---|
| D-29 | **The Lab 4 service is deployed private (`--no-allow-unauthenticated`) and stays private**, with the load generator carrying an identity token. `measure.py` and the new `tools/instances.py` gained a generic repeatable `--header` flag to make that possible. | Every tutorial for this service makes it public with one flag, and a course that teaches least privilege and then opens a public endpoint for convenience has taught the opposite of what it said. Keeping it closed also removes a real risk: a bounded 40-request experiment stops being bounded if anyone on the internet can contribute to it. The flag is generic rather than Google-specific so the tool stays honest about being a plain HTTP client. |
| D-30 | **Lab 4 compares against the students' recorded Lab 2 and Lab 3 numbers rather than re-creating the VM.** Re-creating it is offered as an optional extra costing ~$0.01, which must be declared. | Re-creating the VM would put a billed external IP back into a lab whose cost table says $0.00, for a comparison that can be made from data students already have. The confounds that come with comparing across weeks are then turned into the assessed content of band B4 — which is more valuable than a clean table, and is the same skill week 14 and the project need. |
| D-31 | **The first Lab 4 deployment is deliberately half-correct**: documents in Cloud Storage, job records in each instance's memory. | A fully-broken configuration (local storage as well) makes job creation fail with a 400 before the interesting failure can happen, because the second instance cannot see the document. Sharing the documents isolates the variable, so the student sees two kinds of state treated identically by the code and behaving differently — which is the lesson — rather than a confusing cascade. |
| D-32 | **Session plans are checked mechanically against the 180-minute contact block** (`audit.py` check 6). | Found by authoring week 8: the session plans in weeks 1, 2, 3, 5, 6 and 7 summed to between 190 and 220 minutes. Nothing caught it, because the existing workload check covers independent study only. An over-long plan is not a plan — the block that gets cut on the day is whichever is last, and in every guide that is the practical. All six were rebalanced by trimming concept blocks; the 60-minute practical and the quiz were left untouched in every case. |
| D-33 | **The container image creates `/app/data` and gives it to the unprivileged user.** | Found while authoring Lab 4, not by running it: `/app` is owned by root, the process is not, and the local storage backend calls `os.makedirs` at startup. The container would have failed to start on Cloud Run with a permission error arriving from Iowa. The Dockerfile has still never been built (no container runtime has been available in any authoring session), so this is a reviewed fix, not a verified one. |

---

## B4. Decisions taken while authoring Lab 5 (2026-09-22)

| ID | Decision | Rationale |
|---|---|---|
| D-34 | **Lab 4's teardown stays absolute; Lab 5 rebuilds the service from source.** The registry, the service and the runtime identity are all recreated by Lab 5's scripts. | The alternative was to have Lab 4 keep its registry so Lab 5 could reuse the image, which would mean teaching "tear everything down" and then making an exception for the resource that actually accrues. Rebuilding costs a few minutes of free Cloud Build and buys the first real test of whether a deployment is reproducible rather than remembered — which is precisely the gap Lab 6 exists to close, met here as an experience first. |
| D-35 | **A supplied local queue backend, `ThreadQueue` (`DOCAPP_QUEUE=thread`), with duplicate injection under a configuration flag.** Lab 5 Parts 0–2 are done entirely on a laptop. | A real broker duplicates when it feels like it, which is a terrible way to learn what at-least-once means. With `DOCAPP_QUEUE_DUPLICATE_PERCENT=100` every message arrives twice, every time, and the lesson is reproducible in seconds. It is also the fallback path the lab placeholder required, and it means a student blocked on cloud access still meets the entire conceptual content of the lab. Its limits are stated in its own docstring rather than glossed. |
| D-36 | **Push subscription, not pull.** The consumer is an HTTP route on the existing service; there is no worker process. | A pull consumer on managed execution needs something always running to do the pulling, which means `--min-instances=1`, which is the one thing the cost policy forbids (D-19). Push also forces the identity lesson to the surface: the broker must authenticate to a service that refuses anonymous callers, so a *second* service account exists and the difference between "the identity it runs as" and "the identity that calls it" becomes concrete rather than abstract. |
| D-37 | **Lab 5 demonstrates duplicate handling by publishing the same message repeatedly, and says plainly that this is not the broker redelivering.** | A broker cannot be made to redeliver on demand, and pretending otherwise would teach students to overclaim from their evidence. Publishing twice exercises the identical code path, so it is a fair test of *the service*; it is not evidence about *Pub/Sub*. Distinguishing the two is assessed in band B1 and is the same skill as Lab 4's confounds paragraph, one level harder. |
| D-38 | **The check-then-act race in `run_job` is described in the lab and deliberately not fixed.** | Fixing it needs a conditional write, which is week 7's transaction material. Naming a race you are not going to fix, and costing the fix, is a more useful and more honest skill than a `# TODO: fix race` that students copy. |
| D-39 | **`decode_push_envelope` is a student exercise with fourteen offline acceptance tests**, separate from the two that need a real topic. | The base64 trap is the single most expensive mistake in this lab and costs two seconds to find locally versus an hour to find as a 404 against a live broker. Verified 2026-09-22: all fourteen fail against the shipped stub and pass against the instructor reference, so the specification is satisfiable. |

---

## B5. Decisions taken while authoring week 12 (2026-09-22)

| ID | Decision | Rationale |
|---|---|---|
| D-40 | **`infra/` brought up to date with Labs 3, 4 and 5.** It now declares the queue, the dead-letter topic, the push subscription, the push service account, the two grants Pub/Sub makes on its own behalf, and the Firestore and job-store configuration the service needs. Fourteen resources. | The configuration predated Labs 4 and 5 and would have deployed a service with `DOCAPP_JOBSTORE` unset — that is, on the in-memory job store, which is precisely the bug Lab 4 spends a week teaching students to find. Week 12's practical would have handed them a broken environment and called it reproducible. |
| D-41 | **The Terraform-managed service is private.** No `allUsers` binding exists anywhere in `infra/`; the only `run.invoker` grant is for the push identity, on one service. A `TODO` asks the student to grant themselves or their pipeline the narrowest invoke permission that works. | Labs 4 and 5 both insist on a private service and make the student carry a token. Lab 6 publishing the same service to the internet for convenience would retract the course's own standard at the last opportunity to reinforce it. Lab 5's architecture also forces the right answer: a push subscription needs an authenticated caller, so the identity lesson is structural rather than exhortative. |
| D-42 | **`infra/` is validated with OpenTofu 1.12.6, and the status is recorded with that caveat named.** Terraform remains the taught tool (D-03). | Homebrew no longer distributes Terraform, which is now BUSL-licensed; OpenTofu is the drop-in this course already nominated as its fallback and accepts the same HCL and the same `hashicorp/google` provider. Validating with it is far better than not validating, and overstating it as "terraform validate passes" would be the kind of claim this repository exists not to make. Lab 6 now tells students either tool works. |

**What validation found, having been deferred through three sessions:** a genuine **dependency
cycle**. The push subscription declared `depends_on` both dead-letter IAM grants, and one of
those grants is made *on the subscription* — so the subscription depended on something that
depended on it. `validate` rejected it outright. Review had not, across two readings, because
the cycle is only visible once you trace the resource graph rather than read the file top to
bottom. The fix is one line; the explanation of *why* one grant can be ordered and the other
cannot is now a prediction question in Lab 6 Part 1.

Also confirmed by validating: the `~> 8.0` provider pin resolves to **8.3.0**; every resource
type and argument name in the directory matches the real provider schema; both example
variable files pass every `validation` block; and deliberately bad values are rejected by
them. `plan` and `apply` remain **NOT run** — they need a project and credentials.

---

## B6. Decisions taken while authoring week 13 (2026-09-22)

| ID | Decision | Rationale |
|---|---|---|
| D-43 | **Remote Terraform state becomes a requirement in week 13, not an optional extra**, and the state bucket is bootstrapped by hand. `deploy.yml` carries a `TODO` for the backend and `versions.tf` explains the chicken-and-egg. | `deploy.yml` as written would have applied with **local** state on a fresh runner every run: the first deploy succeeds and the second fails on resources that already exist. That is a real defect, and it is also the best possible motivation for a shared backend — week 12 argues the case abstractly, week 13 makes the pipeline the second actor that forces it. The bootstrap step is kept manual and named, because "Terraform needs somewhere to put state before it can create anything, including that somewhere" is a genuine constraint every team meets once. |
| D-44 | **The workflow selects a Terraform workspace, and not doing so is left as a `TODO` that fails on the second run.** | Same class of bug as D-43 and deliberately paired with it: without a workspace, `dev` and `prod` share one state file. Both defects are invisible on a first run and obvious on a second, which is exactly how this family of mistake behaves in practice. Lab 6 Part 5 now asks students to merge **twice** before concluding anything works, and to name what the two bugs have in common. |
| D-45 | **The pipeline's smoke test authenticates**, with an explicit `--audiences`, and Lab 6 asks why that is needed for a service account and not for a human. | Follows from D-41: the Terraform-managed service is private, so the previous unauthenticated `curl` would have returned 403 on every healthy deployment. Fixing it surfaces a genuinely non-obvious distinction — a token minted for a service account is issued *for* something and Cloud Run checks it — that students would otherwise meet as an inexplicable 401. |
| D-46 | **The breadth of the deployer identity is named in the material rather than quietly minimised**, in `deploy.yml`, Lab 6 Part 4 and the week 13 notes, with three acceptable answers offered including "nothing, and here is why". | The deployer account must create service accounts and grant project-level IAM, so by the end of Lab 6 it is close to the most powerful principal in the project, acting on whatever is on the main branch. Pretending otherwise would teach least privilege for eleven weeks and then abandon it silently at the one point where it is genuinely hard. Naming the tension, and accepting a reasoned "this is acceptable here", is the honest treatment. |
| D-47 | **Week 13's session is 90 concepts / 40 design review / 40 practical**, rather than the usual 60-minute practical. | The design review is CLO-8 evidence and is the only scheduled point at which a project's scope is checked before it is built. It cannot move to week 14, which already carries Quiz 7 and peer review. The practical loses 20 minutes instead, which is affordable because most of Lab 6 Parts 4–6 is independent work either way — and recorded here rather than absorbed silently. |

---

## B7. Decisions taken while authoring week 14 (2026-09-22)

| ID | Decision | Rationale |
|---|---|---|
| D-48 | **Week 14 runs 60 concepts · 15 quiz · 95 practical**, the largest practical block in the course. | `course/weekly-schedule.md` already called this "the extended practical"; this is what it means in minutes. Almost all of week 14's conceptual content is assembly of things taught earlier, and the actual skill — applying it to somebody else's design — cannot be lectured. Ninety-five minutes buys a real peer review plus supervised project work in the last week where cutting scope is still possible. |
| D-49 | **The peer review is four written questions answered in silence before anyone speaks, and the author may not defend.** It is not graded. | Unstructured peer review produces politeness. The four questions force the three-pass reading method onto a design the reviewer did not build, and question 3 — "what would have to be true for this claim to be wrong?" — is the evidence standard from Labs 4 and 5 applied to someone else's work. The no-defence rule is the load-bearing part: the entire value is hearing how a design reads to an outsider, and a defence ends that in one sentence. Not graded because grading it would turn it back into a performance; it is CLO-8 evidence of engagement and preparation for the week 15 defence. |
| D-50 | **Lock-in is taught as an estimate in weeks, with a per-component table for the course's own application**, not as a yes/no property or a warning. | "Are we locked in?" has no useful answer and invites either complacency or a cloud-agnostic architecture nobody needs. "Roughly how many weeks, and which component dominates?" is answerable, is the question a team is actually asked, and lets students see that their own `Protocol` seams made some pieces cheap and that Terraform and the queue's semantics are the expensive ones. It is also deliberately not an argument against managed services — they have spent Lab 2 and every teardown since learning what operating things yourself costs. |

---

## B8. Decisions taken while authoring week 15 (2026-09-22)

| ID | Decision | Rationale |
|---|---|---|
| D-51 | **Week 15 is 120 min demonstrations · 30 synthesis · 30 cleanup and reflection**, with no break block and no lecture. The placeholder's standard 90/30/60 plan was wrong and is corrected. | `course/weekly-schedule.md` has specified this shape since Stage A; the placeholder contradicted it and nothing caught the contradiction, because `audit.py` skipped files marked "not yet authored". Twelve minutes × ten groups is 120 exactly, with nothing spare, so the timing is a real constraint rather than a guide. |
| D-52 | **Teardown is done together, in the session, and watched** — not assigned as homework. | It is the last opportunity before the trial lapses, a student who leaves with a running resource will not return to it, and the teardown order for Lab 6 (state bucket last) is the one thing in the course where getting the sequence wrong leaves someone doing cleanup from memory in a console. Twenty minutes of supervised time is cheap insurance, and it produces the cleanup evidence the project rubric requires. |
| D-53 | **A student who finds a resource still running is told, explicitly, that this is a good outcome**, and is asked how it survived. | The alternative is a cohort with an incentive to not look. The explanation — created by clicking, a script that failed partway, a resource type nobody checked — is the most useful thing anyone says in that session, and it is the same reasoning `operations/cleanup.md` has carried since Lab 2. |
| D-54 | **`audit.py` check 6 now requires all 15 weeks to have an authored teaching guide and authored student notes**, and reports a reverted placeholder as a problem rather than skipping it. | The week 15 contradiction survived three sessions precisely because the check skipped unauthored files. Now that every week is authored, a placeholder reappearing is a regression, and the check that let the defect through is the one that should catch it. Verified by deliberately reverting two files and confirming three problems are reported. |

## B9. Decisions taken while authoring the quizzes (2026-09-30)

| ID | Decision | Rationale |
|---|---|---|
| D-55 | **Quiz 4 assesses CLO-2 through the VM students operated in Lab 2**, asking them to cost a machine for a stated workload. | Quiz 4 sits in week 8, which introduces managed execution, so that material is off limits under the same-day rule. CLO-2's evidence is "a recommendation that names a concrete cost of the choice", and Lab 2 is the one execution model every student has now run end to end, including deleting it. The key does not require managed execution by name. |
| D-56 | **Quiz 7 gives CLO-8 six of its fifteen marks (Q5–Q6)**, drawn from the "what transfers / what does not" sections of weeks 8, 10, 12 and 13 and from the Lab 6 shared-Firestore compromise. If the quiz overruns in practice, Q4 (error budget) is cut, never Q5 or Q6. | Quiz 7 is the only quiz evidence for CLO-8, and it runs after week 14's concept block on the same day, so it cannot use that framing. Every student has already written about the Firestore compromise in Lab 6; a question on it assesses defence of a real decision rather than recall of a lecture. |
| D-57 | **`audit.py` check 7**: every quiz authored, states its weeks in the opening lines, has per-question marks summing to its stated total, and Quiz 6's questions contain no week 12 infrastructure vocabulary. | The first three are the mechanical halves of promises `course/assessment-plan.md` already makes. The Quiz 6 term check guards the one assessment defect this repository has made before. It is a tripwire, not a proof: it catches the vocabulary, not a question that assesses the idea in other words. |

## B10. Decisions taken while authoring the project brief (2026-09-30)

| ID | Decision | Rationale |
|---|---|---|
| D-58 | **The project is a fixed baseline (B1–B7) plus exactly one extension**, chosen from four options (close the check-then-act race, make dead letters useful, compute-bound work, protect the service from its callers) or proposed by the student and approved at the week 13 design review. | A fully open brief makes scope unmanageable without a TA and makes projects hard to mark comparably. A single prescribed feature gives the defence nothing to probe. Each menu option is a "describe, don't build" question from Labs 3–5 or weeks 7–9, so it is small in code and large in reasoning, and it is already motivated. A pair chooses one extension too (A-11): depth, not a second feature. |
| D-59 | **The cost model is priced at the stated workload and at ten times it**, and must name the setting that bounds the worst overnight bug. | One price point cannot show which cost grows with use and which does not, and that difference is the cost reasoning the course has taught since week 4. Naming an actual setting, not "we'd notice", turns week 14's question into something a marker can check. |
| D-60 | **The brief names what an own-proposal may not be**: Kubernetes, multi-region or multi-provider deployment, canary or blue-green machinery, a second cloud project, or a new service rather than a new behaviour. | Each is either listed in `learning-outcomes.md` as deliberately excluded or would break the free tier (a second project gets no second free tier). Saying so in the brief saves a design-review conversation per student. |
| D-61 | **Only the final project submission is marked.** The proposal, design review and peer review are required checkpoints but carry no marks. | Marking the proposal would make week 11, already the tightest week, heavier, and would reward polishing a plan over changing it. The checkpoints exist to find scope problems while they are cheap to fix. The milestones say so plainly, and they tell students to protect Lab 5's teardown over the proposal if week 11 runs out. |
| D-62 | **The project rubric splits each D-16 band into named criteria tied to the brief** (for example A3, "what leaving would cost", 10 marks; C3, "what the evidence does not show", 5). It carries the Lab 6 rubric's key cap and automatic-zero rules into the project unchanged. | A band with one descriptor cannot be marked consistently without a TA. Tying criteria to B1–B7 means students can check their own work against the brief. Reusing Lab 6's caps means the project never relaxes a standard a lab already enforced. A3 at 10 marks makes the written migration discussion real CLO-8 evidence alongside the defence. |
| D-63 | **Falling back to the week 13 smallest version is marked against that version, not against the proposal**, and band E is marked per student, with bands A–D shared unless the contribution record shows a partner could not explain a part. | The milestones promise that falling back is "a decision, not a failure"; the rubric has to keep that promise or students will not use it. The per-student rule implements A-11 without making pairs sit two separate projects. |
| D-64 | **`project-guidance.md` lives in the private repository and carries the design-review script, per-option interventions, option-specific defence questions, and calibration examples for bands A3, C3 and E.** Its calibration examples are labelled **constructed illustrations, not student work**, to be replaced with real anonymised answers after the first offering. | The three judgement-heavy bands cannot be marked consistently by one instructor without worked examples, and inventing them at the marking desk is how two students doing equivalent work get different marks. Labelling them as constructed keeps the repository's rule that nothing is presented as observed when it was not — the same rule that governs pilot measurements. |
| D-65 | **Slide decks are Marp Markdown, one `slides.md` per week in `weeks/week-NN/`, with a shared theme in `course/slides/theme.css`.** Rendered output is gitignored. Each deck covers the whole three-hour session and carries the guide's block timings; `audit.py` checks they sum to 180. Presenter notes carry only commands, timing and a guide pointer — never duplicated prose. | Narrows D-09 rather than breaking it: the authority stays in Markdown, which diffs in review, keeps binaries out of a public repo, and can be checked by `audit.py`. Marp renders both PDF for the projector and HTML for sharing, and `--pdf-notes` puts the notes in the PDF so no second screen is needed. Notes are kept minimal because the teaching guide is authoritative for the teaching, and two copies of the same prose diverge — the deck is what goes on the wall, the guide is what you teach from. |

---

## B11. The calendar compressed to twelve teaching weeks (2026-11-05)

Instruction: *"the total week is still 15 weeks but the actual course should not exceed 12
weeks; the rest would keep for exam + project presentation."* Asked and answered the same day:
**a midterm and a final exam**; **one exam week mid-semester and two weeks at the end**;
**compress the end of the course and keep the foundations**.

| ID | Decision | Status | Rationale |
|---|---|---|---|
| D-66 | **Twelve teaching weeks (1–7, 9–13), a midterm in week 8, the final exam in week 14, demonstrations in week 15.** Former weeks 8–11 move to 9–12; former weeks 12 and 13 merge into week 13; the former week 14 synthesis lecture becomes week 14 reading, used by the peer review and by the week 15 synthesis. **Quiz 7 is dropped**, leaving six quizzes in weeks 2, 4, 6, 9, 11, 13. Supersedes A-10, D-24, D-47's week 13 shape and D-48. | CONFIRMED | Week 8 is the only point an exam can sit between labs rather than inside one (Lab 3 closes in week 7, Lab 4 opens in week 9), and it is the seam between "one machine with its state moved out" and "managed, scaled, asynchronous, delivered". Weeks 1–11 keep their content and their order — the foundations the instructor asked to keep. The end is where the course could give: the synthesis lecture assembled material taught earlier, and infrastructure and pipelines were already one subject taught as one lab (D-24). The trial window is unchanged: the last billable lab work still ends at the start of week 14. Week 13's concept time halves (185 → 75 minutes); the notes keep everything and its reading budget rises to 30 minutes. |
| D-67 | **Lab 6 becomes a one-week lab** (40 min guided + ~150 min independent, due at the start of week 14). The federation pool, deployer account, roles and state bucket come from a supplied script (`labs/lab-06/starter/`); the two second-run pipeline bugs are **predicted, then fixed from the supplied lines**, not found by failing; Part 4's state-bucket questions shrink to one and the pipeline-identity question becomes optional; Part 5's questions go from six to the four the rubric already marked. | CONFIRMED in gist (part of the option chosen); details DEFAULT | Cut to fit rather than squeezed: a 6.3-hour lab in a 3.2-hour envelope only works if the cut lands on what is not marked. Setting up federation from documentation mostly taught debugging an attribute condition; the marked work — the environment differences, the gate, the fork question, the teardown — is untouched. The bootstrap script has **not been run against a real project** and says so in its header, like everything else in this course that touches GCP. |
| D-68 | ~~**Weights: quizzes 10% · labs 30% (6 × 5%) · project 30% · midterm 15% · final 15%.**~~ **Weights and the midterm superseded by D-74**; the exam format (written, in the room, one A4 sheet, the quiz question style) still holds. Both exams are 120 minutes, written, in the room, 60 marks, one A4 handwritten sheet allowed, question style as the quizzes (`exams/README.md`). The midterm covers weeks 1–7; the final is cumulative, weighted about 3:1 towards weeks 9–13, with one CLO-8 design-defence question. | **DEFAULT** — chosen while the instructor was away; revisable without redesign | Exams at 30% together give individual, invigilated evidence for every outcome, including CLO-7 and CLO-9, without dominating a course built on "measure then explain". Labs keep the largest share of the coursework (30%); quizzes fall to 10% because there are fewer and the exams now carry their purpose; the project falls by 5 because it lost build time (D-69). `audit.py` checks the weights sum to 100 and that every lab states the same per-lab share, so changing them is a one-line edit plus a re-run. |
| D-69 | **The project runs one experiment and designs the other**, the student's choice of which. Rubric band C becomes C1 "the experiment that was run" (13), C2 "the experiment that was designed" (7), C3 unchanged (5). | DEFAULT | The compression took about 3.5 hours from the project (≈9.5 h → ≈6 h). D-28 named the remedy in advance — reduce the experiment requirements to one — and this applies it rather than leaving the project to absorb the loss, which would break A-07. A design scored on its prediction, method, bounds and "the result that would change a decision" keeps the reasoning that the second experiment carried. Results for a design that was not run are fabrication, and C2 says so. |
| D-70 | **Quiz 7's questions become `exams/final-practice.md`**, unassessed; its private key is the starting point for the final paper, which must use different scenarios. `audit.py` gains a check that weeks 8 and 14 each give the exam 120 minutes, that `exams/README.md` exists, and that no `quiz-07.md` reappears. | DEFAULT | The CLO-8 questions in Quiz 7 (D-56) were the best-calibrated material the course had for the defence-style question the final now asks; discarding them would waste it. The audit check guards the one structural claim of D-66 a script can verify: if an exam week's plan stops giving the exam its two hours, teaching has crept back in. |

**Not yet done, and named so it is not forgotten:** the midterm and final papers and keys
(instructor repository, `exam-papers/`); re-timing the week 13 session in a pilot, since 75
minutes for infrastructure, environments and pipelines is the least-tested number in the
course; and a first run of the Lab 6 bootstrap script against a real project.

**Consequences recorded elsewhere:** `course/weekly-schedule.md`, `course/workload-budget.md`
(weeks 8, 13, 14 rebalanced; every week still 180), `course/assessment-plan.md`,
`course/syllabus.md`, `course/learning-outcomes.md`, `planning/calendar-worksheet.md`,
`exams/`, `weeks/week-08/` (new), `weeks/week-09` … `week-13` (renumbered, 13 merged),
`weeks/week-14/` and `week-15/`, `labs/lab-06/`, `project/`, `quizzes/quiz-05.md`,
`planning/audit.py`, and every week reference in the repository, remapped mechanically.

---

## B12. Assessment papers leave the public repository (2026-11-12)

| ID | Decision | Rationale |
|---|---|---|
| D-71 | **Quiz papers and the final practice set are private.** `quizzes/quiz-01…06.md` moved to the instructor repository's `quizzes/`, and `exams/final-practice.md` to its `exam-papers/`. Quizzes are printed for the room; the practice set is handed out before week 14. `exams/README.md` stays public: it states the format, coverage and rules and contains no questions. Supersedes the "student version is public" row of the publishing checklist and the location in D-70. | The instructor's call: a question readable before it is asked is a leaked question. The papers were public from 2026-09-30 to 2026-11-12, so they remain in this repository's history; see `planning/progress.md`. |

---

## B13. Each week's folder is a student's starting point (2026-11-13)

| ID | Decision | Rationale |
|---|---|---|
| D-72 | **`weeks/week-NN/` holds everything a student needs that week**, opening with a `README.md` of what to read, what to do and what is due. Each lab moves into the week it starts: Lab 1 in week 2, Lab 2 in week 4, Lab 3 in week 6, Lab 4 in week 9, Lab 5 in week 11, and Lab 6 in week 13. `exams/README.md` becomes `weeks/week-08/exams.md`, and `project/` becomes `weeks/week-11/project/`. The teaching guides leave the week folders for `course/teaching-guides/week-NN.md`; they stay public, which keeps D-12's rule and changes only its location. `application/`, `infra/`, `.github/` and `operations/` stay course-wide. `audit.py` check 10 fails if anything is at, or points to, a retired path. | The instructor's call: material was scattered, and the student's question each week is "what do I read, do, and hand in". Design in `planning/2026-11-13-week-folders-design.md`. Starter scripts now sit one level deeper, so their paths to `application/` gained a `../`. |

---

## B14. Labs are handed in from a private GitHub repository, through Teams (2026-11-20)

| ID | Decision | Rationale |
|---|---|---|
| D-73 | **Each student keeps one private GitHub repository for all six labs**, made by cloning the course and pushing to a new private repository, not by forking. The instructor is added as a collaborator. **Each lab's write-up is `submissions/lab-0N/README.md`**, with one numbered section per item in the lab's **What to submit** list. Code stays where the lab put it. **Students hand in a link to one commit** of that folder on the lab's Microsoft Teams assignment, and only the link turned in at the deadline is marked. `operations/check_submission.py` checks a write-up and prints that link. The guide is `operations/lab-submission.md`, and `submissions/TEMPLATE.md` is the skeleton. This resolves Q-06. | The instructor's call: GitHub for the work, Teams as the portal. A private copy rather than a fork, because a fork of a public repository is always public, and classmates could read open labs. A commit link rather than a repository link, because it fixes the content in time while the student keeps working in the same repository. Cost: Actions in a private repository draws on GitHub Free's monthly allowance (R-13, re-checked 2026-11-20), and a CI run costs 2 minutes of about 2,000; with no payment method, an exhausted allowance blocks runs rather than billing. Collaborators on a personal repository get write access, because there is no read-only level, so the instructor must not push. **The project is handed in the same way** (added 2026-11-21, the instructor's call): `submissions/project/proposal.md` in week 12 and `submissions/project/README.md` in week 15, checked by `check_submission.py proposal` and `project`. A pair works in the **owner's** repository, because that is the one the owner's Lab 6 pipeline trusts. The owner adds the partner as a collaborator only after Lab 6 is handed in, and **both partners turn in the same link**, because Teams records hand-ins per student. |

---

## B15. No midterm: one cumulative final, and quizzes worth more (2026-11-21)

| ID | Decision | Rationale |
|---|---|---|
| D-74 | **Weights: quizzes 15% · labs 30% (6 × 5%) · project 30% · final 25%. There is no midterm.** **The final** (week 14) is 150 minutes and 75 marks, cumulative, with about half its marks on weeks 1–7 and half on weeks 9–13. It covers all nine outcomes, with one CLO-8 design-defence question. Its rules moved from `weeks/week-08/exams.md` to `weeks/week-14/exams.md`. **Week 8 teaches nothing new.** It holds Quiz 4, moved from week 9 with its paper unchanged (weeks 5–7), then the quiz answers, 50 minutes of unmarked practice questions on weeks 1–7 in the final's style, the trial and cost check, and a 70-minute lab clinic. **Week 9's** freed 15 minutes go to its "my thing vanished" discussion. **Week 14's peer review** shrinks from 50 to 20 minutes: questions 1 and 3 are answered in the room, and questions 2 and 4 in writing within two days. Still six quizzes, in weeks 2, 4, 6, 8, 11 and 13. Supersedes D-68's weights and D-66's midterm. | The instructor's call: quizzes 15, labs 30, project 30, final 25, no midterm. A cumulative and longer final was chosen so that CLO-1, CLO-3 and CLO-4 still get invigilated evidence. Quiz 4 moved rather than adding a new week-8 quiz, because Quiz 4 already covered weeks 5–7, and a new one would have re-tested them a week apart. In week 8 both of its labs have closed and no lecture competes with it. Revision for the final is split: 180 minutes in week 8 for weeks 1–7, and 60 in week 14 for weeks 9–13, so the weekly budget is unchanged. `audit.py` checks the four weights, the 150-minute final, Quiz 4's block in week 8, and that no exam block returns to week 8. The week 8 practice questions and the final paper are still to be written (private, `exam-papers/`). |

## B16. Semester dates fixed, and the trial window checked (2026-12-03)

| ID | Decision | Rationale |
|---|---|---|
| D-75 | **Sessions are on Saturdays, from 14 Nov 2026 to 20 Feb 2027**, with a Tuesday make-up for week 3 (1 Dec) and no class on 12 Dec. Students activate the trial in **week 4, Sat 5 Dec**; it expires on **5 Mar 2027**. Everything finishes by **20 Feb** (week 14, day 77): **13 days of slack**, accepted although the worksheet's rule asks for 14. **Week 15 is not yet fixed**: it needs a make-up session before 20 Feb, or to share that day with week 14. Full table: `planning/calendar-worksheet.md`. Answers Q-01. | The instructor's dates. Activating a week later (19 Dec) would give 27 days of slack, but Lab 2 would then start in week 5 and be due in week 6, alongside Lab 3's start, and both labs would slip into week 8. A fixed calendar ending on 20 Feb cannot drift past the trial, so 13 days is enough. The 12 Dec gap gives Lab 2 two weeks. |

## C. Adopted defaults (revisable)

| ID | Default | Why this default | What would change it |
|---|---|---|---|
| D-05 | Course title: **Cloud Computing: Principles and Practice** | Matches the brief's working title | An institutional catalogue title |
| D-06 | Teaching materials in **English** | Brief's proposal | A bilingual cohort requirement |
| D-07 | ~~Seven quizzes in weeks 2, 4, 6, 8, 10, 12, 14~~ **Six quizzes in weeks 2, 4, 6, 9, 11, 13** (D-66) | Biweekly, each assessing only already-taught outcomes | Calendar gaps (D-04) may shift a quiz by one week |
| D-08 | **Six labs**, each spanning two weeks except Lab 6, all building on one application | Two-week labs fit the 60-min in-class + homework budget without a second implementation workload | Pilot timings showing a lab overruns |
| D-09 | **Markdown is authoritative.** No LMS integration and no website. | Brief's proposal; keeps the repo the single source of truth | An institutional LMS requirement. **Narrowed by D-65**: slide decks exist, but as Markdown rendered by a tool, so the authority still lies in Markdown. |
| D-10 | One consistent **Linux-oriented container environment** across Windows and macOS, plus a documented non-container fallback | Avoids two divergent lab instruction sets | Evidence that student machines cannot run containers |
| D-11 | Week 1 runs an **ungraded environment check** that must actually be executed by every student | A-04 is a planning assumption, not evidence. This is how it gets verified early enough to fix. | — |
| D-12 | Weekly **teaching guides stay in the public repo**; only answer keys, solutions and grading guidance move to the private repo. | Teaching guides contain no assessable answers, and publishing them helps reuse by other instructors. | An instructor preference for private teaching notes |
| D-13 | The course application is a small **document/job-processing service in Python**: submit a synthetic input, store it, request processing, poll status, read the result. | Gives a natural, honest reason to introduce object storage (Lab 3), managed execution (Lab 4) and a queue (Lab 5) without inventing new domain features. No AI APIs, no complex frontend. | — |
| D-14 | ~~Lab 3's managed data service is not yet fixed.~~ **Superseded by D-20** — resolved to Firestore on idle-cost grounds. | — | — |
| D-15 | Lab rubric balance: 35% working implementation · 40% concepts + experimental evidence · 15% reproducibility/security/resource handling · 10% communication | Brief's proposal; keeps reasoning worth more than a working deployment | Per-lab adaptation, kept explicit in each rubric |
| D-16 | Project rubric: architecture/reasoning 25% · implementation 20% · experiments/interpretation 25% · reproducibility/security/cost 20% · communication & individual understanding 10% | Brief's proposal | — |
| D-17 | Quizzes and labs are **individual submissions**; only the project may be done in a pair. | A-11 confirms group size but not submission mode; individual labs preserve individual evidence for A-09. | — |
| D-18 | Primary lab region: **`us-central1`** | **Required, not preferred, under D-19.** The Always Free `e2-micro` and Cloud Storage allowances exist only in `us-west1`, `us-central1` and `us-east1`. A lab run in any other region leaves the free tier and starts billing. Latency from Thailand is irrelevant to the measurements taught, and every latency experiment compares against itself. | A cohort requirement to use a nearer region; the cost model would then be re-computed |

---

## D. Explicit non-goals

Recorded so they are not quietly re-added later:

- Kubernetes **cluster administration**. Orchestration is covered conceptually only.
- Formal consensus proofs, service meshes, multi-cloud deployment, ML platforms, large data pipelines.
- A second cloud provider account. Provider-independence is taught by analysis, not by porting.
- Vendor certification preparation or service-name memorisation.
- Turning weeks 1–3 into a full prerequisite course in OS, networking and databases.
- Any grading or support design that implicitly assumes a TA exists.

---

## E. Deviations from the original brief

| Deviation | Reason |
|---|---|
| Instructor material is a **separate repository**, not an `instructor/` folder inside the deliverable tree. | The brief's own warning about public-repo history, applied to a remote that is in fact public. The folder names from the brief are preserved *inside* that private repo. |
| `operations/publishing-checklist.md` added (not in the brief's tree). | The brief requires documenting how to publish a clean student package; that needed a home. |
| `planning/calendar-worksheet.md` added. | D-04 needs one place where real dates are entered and the trial arithmetic is re-checked. |
