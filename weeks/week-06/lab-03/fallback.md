# Lab 3 — The local path (no cloud trial)

**For you if you have no Free Trial.** You start this **in the week 6 session**, at the same
time as everyone else, and you are not disadvantaged in grading: the rubric marks reasoning
and evidence, and this path produces both
([`operations/cloud-access-and-fallback.md`](../../../operations/cloud-access-and-fallback.md) §4).

Read [the main brief](README.md) first. The questions, the two classes you write, the tests and
the submission are **the same**. You write the same Cloud Storage and Firestore client code
as everyone else. The only difference is what answers it: two
**emulators** in containers on your laptop, instead of Google.

| | |
|---|---|
| **You need** | The container runtime from Lab 1, and the Python packages below. No account, no cost |
| **Downloads** | Week 6: `fake-gcs-server` (~80 MB). Week 7: Google's Firestore emulator (**~1.5 GB**: fetch it at home, before the session) |
| **Tested** | Docker 29 on macOS (Docker Desktop), 2026-12-24. On Windows, run everything **inside WSL** |

**Honest gaps** (say so in your write-up, don't paper over them): no durability at all, no
replication, no access control, no distance, and no bill. Where the brief asks about latency to
Iowa, **work out an estimate yourself** and label it as one (Part 4). Never present it as a
measurement.

---

## Before you start

Install the packages in a virtual environment, from the root of your repository:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r application/requirements.txt -r application/requirements-dev.txt
```

You do **not** need `gcloud auth application-default login`. The client library sends no
credentials when it is pointed at an emulator.

## Part 1 — Choose, before you build

Identical to the brief. It is about access patterns, and you need no cloud for it.

## Part 2 — Documents into object storage

Start the object store and create your bucket:

```bash
docker run -d --name docapp-gcs -p 127.0.0.1:4443:4443 \
  fsouza/fake-gcs-server:1.56.1 -scheme http

curl -sS -X POST "http://127.0.0.1:4443/storage/v1/b?project=local" \
  -H 'Content-Type: application/json' -d '{"name": "local-docapp-lab3"}'
```

Then, **in every terminal you use for this lab**, point the client library at it:

```bash
export STORAGE_EMULATOR_HOST=http://127.0.0.1:4443
```

Implement `GcsStorage` as the brief says, and run the same contract:

```bash
cd application
DOCAPP_TEST_BUCKET=local-docapp-lab3 python3 -m pytest -m lab03 -q
```

Until you write the four methods, every test errors with `NotImplementedError`. That is the
starting point, not a fault.

**Checkpoint.** Run the application against the bucket, then do the brief's
`data/`-deletion demonstration:

```bash
DOCAPP_STORAGE=gcs DOCAPP_BUCKET=local-docapp-lab3 python3 -m docapp
```

**The two bucket flags.** Look up what each prevents, as the brief asks. Then see what a store
without them does. Create a document, copy its id, and read it back from the store directly,
with no credentials of any kind:

```bash
curl -sS "http://127.0.0.1:4443/storage/v1/b/local-docapp-lab3/o/YOUR_DOC_ID%2Fcontent?alt=media"
```

**Record what came back**, and say which flag would have made that impossible on the real
service.

**One more experiment, and only this path can do it.** Remove the store and start it again:

```bash
docker rm -f docapp-gcs
```

Run the `docker run` and bucket commands from the top of this part again, then fetch the
document you created. **Record what happened.** Use it in your "convince a sceptic" answer:
whose lifecycle did your bytes share this time, and what does the real service do that this one
does not?

## Part 3 — Job records into Firestore

```bash
docker run -d --name docapp-firestore -p 127.0.0.1:8085:8085 \
  gcr.io/google.com/cloudsdktool/google-cloud-cli:emulators \
  gcloud emulators firestore start --host-port=0.0.0.0:8085

export FIRESTORE_EMULATOR_HOST=127.0.0.1:8085
```

Give it about ten seconds. Implement `FirestoreJobStore`, then:

```bash
DOCAPP_TEST_PROJECT=local-lab3 python3 -m pytest -m lab03 -q
```

**Checkpoint**, both backends together:

```bash
DOCAPP_STORAGE=gcs DOCAPP_BUCKET=local-docapp-lab3 \
DOCAPP_JOBSTORE=firestore DOCAPP_PROJECT_ID=local-lab3 \
python3 -m docapp
```

Answer all five docstring questions for the **real** service. The emulator counts no reads and
enforces no quota, so questions 3 and 4 are arithmetic from the published quota, not something
you can observe here.

## Part 4 — The experiment

Measure all three configurations exactly as the brief says. Your differences will be **small**, a
few milliseconds to a few tens, because the network is inside your laptop. That is your finding:
it is the cost of the client library and the protocol, **with the distance taken out**.

Then put the distance back, **by estimate**. No numbers are supplied: working out how to get a
defensible figure for Bangkok to Iowa is part of your exercise. Show where the figure came from,
the arithmetic that turns it into an estimate for configurations B and C, and where that estimate
is weakest.

## Part 5 — Teardown and verification · **graded**

```bash
docker rm -f docapp-gcs docapp-firestore
docker image rm fsouza/fake-gcs-server:1.56.1 \
  gcr.io/google.com/cloudsdktool/google-cloud-cli:emulators
```

Then prove nothing is left, and **include the output**:

```bash
docker ps -a --filter name=docapp
docker images | grep -E "fake-gcs|google-cloud-cli" || echo "no emulator images"
```

Answer the versioning, soft-delete and Firestore questions **for the real service**: what would
still have been stored after the brief's teardown commands, and how would you have checked?

## What to submit

The same `submissions/lab-03/README.md` with the same eight sections, plus a first line saying
**"Local path"**. Differences:

- **Section 2:** what the anonymous read returned, and which flag prevents it.
- **Section 4:** the `data/` deletion **and** the store-removal experiment.
- **Section 5:** your measurements and your estimate for Iowa in separate, labelled columns, with the
  source of the estimate.
- **Section 7:** $0, with the reason, and what the cloud version would have used of each free
  allowance.
