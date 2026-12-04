# Lab 2 — The local path (no cloud trial)

**For you if you cannot activate the Free Trial** (eligibility, payment method, or a previous
account). You start this **in the week 4 session**, at the same time as everyone else, and
you are not disadvantaged in grading: the rubric marks reasoning and evidence, and this path
produces both ([`operations/cloud-access-and-fallback.md`](../../../operations/cloud-access-and-fallback.md) §4).
**Never create a second Google account to get a trial.** It breaks Google's terms, and the
course does not offer it.

Read [the main brief](README.md) first: the questions, predictions and submission are the
same. This page tells you what to run **instead of** each cloud step. Your "machine you do not
own" is a container, its "firewall" is a packet filter placed in front of it, and the parts
the local path cannot show are covered by **labelled instructor evidence** from a real run,
posted on Teams.

| | |
|---|---|
| **You need** | The container runtime from Lab 1. Nothing else. No account, no cost |
| **Downloads** | The course image (built locally) and `alpine:3.20` (~4 MB) for the packet filter |
| **Tested** | Docker 29 on macOS (Docker Desktop), 2026-12-05. On Windows, run everything **inside WSL** |

> **Your results may differ from the ones quoted here**, especially on Linux or WSL with
> Docker Engine rather than Docker Desktop. That is not a failure. Record what you got and
> explain it: it is evidence about the path your request took.

**Honest gaps** (say so in your write-up, don't paper over them): there is no provider
network, no public address, no cloud identity or metadata server, no cross-continent
distance, and no bill. Where the brief asks about those, answer from the instructor's
evidence, **labelled as such**, never as your own measurements.

---

## Part 0 — Instead of activating

Skip the trial, project, `gcloud init` and budget alert. Check your runtime and build the
image from the repository root:

```bash
docker version
cd application
docker build -t docapp:lab2 .
cd ..
```

Still answer for yourself: **why is a budget alert a notification, not a cap?** It is on the
quiz and the final whether you have a trial or not.

## Part 1 — A machine you do not own

Start the application in a container with **no published port**, named like the VM:

```bash
docker run -d --name docapp-vm docapp:lab2
```

**Checkpoint, from "inside the machine"** (the slim image has no `curl`, so use Python):

```bash
docker exec docapp-vm python3 -c \
  "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8080/healthz').read().decode())"
```

That works. Now from your laptop:

```bash
curl -sS -m 5 http://127.0.0.1:8080/healthz
```

**It does not work.** As in the main brief, write down **why** before you investigate. The
image sets `DOCAPP_HOST=0.0.0.0`, so the binding address is not the reason this time.

## Part 2 — Open exactly one door

Write the three predictions from the main brief first, reading "firewall rule" as "published
port" for 1 and 2, and "narrow the rule to your own IP" as "publish on `127.0.0.1` only" for 3.

**The door.** Replace the container with one that publishes the port, to your machine only:

```bash
docker rm -f docapp-vm
docker run -d --name docapp-vm -p 127.0.0.1:8080:8080 docapp:lab2
curl -sS http://127.0.0.1:8080/healthz          # works
```

`-p 127.0.0.1:8080:8080` is your "/32 rule". `-p 8080:8080` publishes on every interface of
your laptop, which is your "`0.0.0.0/0`": anyone on the same network can now reach it. **Don't
leave that running on public Wi-Fi.** In the session you may try it with a classmate's laptop
(`curl http://<your-laptop-ip>:8080/healthz`), then put it back to `127.0.0.1`.

**A firewall in front of the process.** A small helper container joins the application's
network namespace and installs packet-filter rules, much as a VPC firewall sits in front of
the VM without the application knowing. Define it once in your shell:

```bash
fw() { docker run --rm --cap-add NET_ADMIN --network container:docapp-vm alpine:3.20 \
         sh -c "apk add -q iptables >/dev/null; iptables -F INPUT; $1"; }
probe() { curl -sS -m 5 -o /dev/null \
            -w 'connect=%{time_connect}s total=%{time_total}s code=%{http_code}\n' \
            http://127.0.0.1:8080/healthz; echo "exit=$?"; }
```

Then change one variable at a time, and run `probe` after each:

```bash
fw 'true'                                                                          # no rules
fw 'iptables -A INPUT -p tcp --dport 8080 ! -s 198.51.100.0/24 -j DROP'            # a range you are not in, silent
fw 'iptables -A INPUT -p tcp --dport 8080 ! -s 198.51.100.0/24 -j REJECT --reject-with tcp-reset'   # same, but answers
fw 'GW=$(ip route | awk "/default/ {print \$3}"); iptables -A INPUT -p tcp --dport 8080 -s $GW -j ACCEPT; iptables -A INPUT -p tcp --dport 8080 -j DROP'   # only the address your laptop arrives from
```

For the last one, also try from **another machine on the network**, here a second
container:

```bash
IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' docapp-vm)
docker run --rm docapp:lab2 python3 -c "import urllib.request
try: print(urllib.request.urlopen('http://$IP:8080/healthz', timeout=5).status)
except Exception as e: print(type(e).__name__, e)"
```

On Docker Desktop (macOS), the tested results were:

| Rule | From your laptop | From the second container |
|---|---|---|
| None, port not published (Part 1) | refused at once, `exit=7` | — |
| None, published | `200` | `200` |
| `DROP` | **connects in under a millisecond**, then hangs: `exit=28`, 0 bytes | — |
| `REJECT` | connects, then "Empty reply from server", `exit=52` | — |
| Allow the gateway only | `200` | **times out** |

**Record** each attempt and **exactly how it failed**, as the main brief asks. Then answer
the extra question the local path raises: **why does `DROP` connect instantly and then hang
here, when on a cloud VM a dropped packet hangs at connect?** Hint: something on your laptop
answered the handshake before the packet ever reached the filter. Name it. It is a hop in
your Part 3 trace.

**The question to answer properly** is the main brief's, with the published port standing in
for the firewall rule: `DOCAPP_HOST` is `0.0.0.0` *and* a port is published. What does each
control, and why does removing either break access?

## Part 3 — Trace the path, and name the identity

Trace one request from your terminal to the process and back, with **what permitted it** and
**which identity it acted as** at each hop. Hops to account for: your terminal, `127.0.0.1` on
your laptop, the runtime's port forwarder (and on macOS/Windows, the Linux VM the runtime runs
in), the bridge network, the filter rules, the container's socket, the process.

```bash
docker inspect docapp-vm --format '{{json .NetworkSettings.Ports}}'
docker exec docapp-vm id                       # which user the process runs as
fw 'ip route; ip -4 addr show eth0'            # the container's address and its gateway
```

**The identity half has a gap.** Your container has no metadata server and no cloud identity.
Use the **instructor's labelled output** of the metadata query and the instance description
from the main brief's Part 3, and answer the brief's question about it: where does that
identity come from, and what happens if someone else can run code on the instance? Label
every line you use as instructor evidence.

## Part 4 — Give it less than it was given

The image already runs as an unprivileged user (`uid=10001`). Compare what the process
**could** gain with what it needs. Run the default container and a hardened one, and compare
the capability bounding set and what the filesystem allows:

```bash
docker exec docapp-vm grep -E 'CapEff|CapBnd' /proc/1/status
docker rm -f docapp-vm
docker run -d --name docapp-vm -p 127.0.0.1:8080:8080 \
  --cap-drop ALL --read-only --tmpfs /app/data:uid=10001,gid=10001 \
  --security-opt no-new-privileges docapp:lab2
docker exec docapp-vm grep -E 'CapEff|CapBnd' /proc/1/status
docker exec docapp-vm sh -c 'touch /app/x; echo ok > /app/data/t && echo data-ok'
curl -sS http://127.0.0.1:8080/healthz       # still works
```

**Checkpoint:** the hardened container still serves `/healthz`, cannot write outside
`/app/data`, and has an empty bounding set.

**Answer** the main brief's three questions in two layers:
1. **Locally:** for the container you just hardened.
2. **In the cloud:** using the instructor's labelled IAM policy output showing the default
   service account with **Editor**. Question 2 (what an attacker with remote code execution
   could do) must be answered for the cloud case. That is the point of the part.

Also note: `docker exec -u 0 docapp-vm id` gives you root inside it. Who is able to do that,
and what is the cloud equivalent of "whoever controls the runtime"?

## Part 5 — The experiment

You cannot change the distance, so change the **path** instead, with the same tool and
settings as Lab 1:

```bash
# Over loopback inside the container: no network between client and server
docker exec docapp-vm python3 tools/measure.py --url http://127.0.0.1:8080 --requests 12 --concurrency 1

# From your laptop, through the published port and forwarder
python3 application/tools/measure.py --url http://127.0.0.1:8080 --requests 12 --concurrency 1
```

Three runs each, then both again at concurrency 4. Record the same table as the main brief,
with `DOCAPP_PROCESSING_DELAY_MS` stated. Answer questions 2 and 3 from **your** numbers
("how much latency did the forwarder add?"). Answer questions 1 and 4 (distance and the
`us-central1` decision) from the **instructor's labelled cross-continent numbers**, and say
plainly which numbers are whose.

## Part 6 — Take it all down, and prove it · **graded**

```bash
docker rm -f docapp-vm
docker image rm docapp:lab2 alpine:3.20
```

Then write a short check that proves nothing is left, and **include its output**:

```bash
docker ps -a --filter name=docapp
docker images --filter reference='docapp*' --filter reference='alpine*'
docker volume ls
```

Answer the brief's **cost lesson** question anyway (the habit you need when you reserve a
static IP). It is assessed on everyone.

## What to submit

The same `submissions/lab-02/README.md` with the same eight sections, plus a first line saying
**"Local path"**. Differences:

- **Section 2:** your `fw`/`probe` table and the "why does `DROP` connect instantly" answer.
- **Sections 3–5:** every use of instructor evidence is labelled, with where it came from.
- **Section 7, the cost estimate:** $0, with the reason, and what the cloud version would
  have cost from the brief's own rates.
- The cloud starter scripts are not required. Your `fw` commands and your teardown check
  replace them.
