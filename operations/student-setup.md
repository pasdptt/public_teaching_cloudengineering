# Student setup

What you need on your own machine, and how to get it there. Separate verified paths for
Windows and macOS.

**Do this before week 1.** The week 1 session includes an environment check, and its purpose
is to find problems while there is still time to fix them. A setup problem discovered in
week 4 costs you a lab.

> **Validation status.** The environment-check script and the application have been
> **executed** on Linux with Python 3.10. The Windows and macOS instructions below have been
> **reviewed but not executed** on those platforms — no Windows or macOS machine was
> available during authoring. Report anything that does not match what you see; that
> feedback is how this file becomes trustworthy.

---

## What you need

| | Why |
|---|---|
| **Python 3.10 or newer** | The course application. No packages needed to run it. |
| **A container runtime** | From Lab 1 onwards, to see the process boundary; in Lab 4 to build an image. |
| **`git`** | To get this repository and keep it up to date. New to git? Read [GitHub 101](github-101.md). |
| **A terminal you are comfortable in** | Every lab is command-line work. |
| **~10 GB free disk** | Container images in Lab 4. |

You do **not** need: a cloud account (not until week 4), a paid IDE, a database, or any
Python package beyond `pytest` for the Lab 1 tests.

**Before week 4** you also need the Google Cloud CLI, `gcloud`. It needs no account to
install, and you sign in with it in the week 4 session. See
[the Google Cloud CLI](#the-google-cloud-cli-before-week-4) below.

---

## macOS

### Python

macOS ships with a Python that is best left alone. Install your own:

```bash
# with Homebrew, if you have it
brew install python@3.12

# or download the installer from python.org
```

Check it:

```bash
python3 --version     # expect 3.10 or newer
```

### Container runtime

Either works. Pick one.

- **Docker Desktop** — <https://www.docker.com/products/docker-desktop/>. The most widely
  documented, which matters when you are searching for an error message. Note that Docker
  Desktop's licence terms depend on the size of the organisation you use it for; for
  coursework as an individual student it is free. Check the current terms yourself — they
  have changed before.
- **Podman Desktop** — <https://podman-desktop.io/>. Free and open source, no licence
  question. Commands are the same: `podman build`, `podman run`. Everywhere the labs say
  `docker`, `podman` works.

**Apple Silicon (M1/M2/M3/M4):** your machine is `arm64`. Most images have an `arm64`
variant and this is invisible most of the time. It stops being invisible in **Lab 4**, where
the image you build locally is deployed to a cloud service running `amd64`. Lab 4 tells you
exactly what to do; just know now that the architecture question exists.

Check which you have:

```bash
uname -m      # arm64 = Apple Silicon, x86_64 = Intel
```

### Verify

```bash
cd cloudengineering        # your private copy, set up in GitHub 101, section 3
python3 operations/check_environment.py
```

Set up your **private copy** first: [GitHub 101](github-101.md), section 3, clones the course
and connects it to your own private repository. Every lab is pushed to that repository and
handed in from it ([lab submission guide](lab-submission.md)).

---

## Windows

You have two routes. **We recommend WSL2**, and the reason is concrete rather than
ideological: every lab command in this course is written for a Unix-style shell, and with
WSL2 you run exactly the commands in the lab instead of translating them. Translation errors
are a real and avoidable way to lose an evening.

### Route A — WSL2 (recommended)

In PowerShell, as Administrator:

```powershell
wsl --install
```

Restart when asked. You get Ubuntu. Open it and work **inside** it from then on:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git
python3 --version     # expect 3.10 or newer
```

Then install **Docker Desktop for Windows** and enable its WSL2 integration
(Settings → Resources → WSL Integration → enable for your distribution). Your `docker`
commands then work from inside Ubuntu.

**Keep the repository inside the Linux filesystem**, not on `/mnt/c/`. Working across the
Windows/Linux filesystem boundary is noticeably slow and causes file-permission oddities:

```bash
cd ~                      # your Linux home, e.g. /home/you
# set up your private copy here, inside WSL: github-101.md, section 3
```

### Route B — native Windows

Workable, with more friction.

- Python from <https://www.python.org/downloads/> — **tick "Add python.exe to PATH"** during
  installation. Forgetting this is the most common Windows problem in week 1.
- Docker Desktop for Windows.
- Git for Windows, which brings Git Bash — use that rather than `cmd.exe`.

**The `curl` trap.** PowerShell aliases `curl` to `Invoke-WebRequest`, which takes completely
different arguments. Every `curl` command in the labs will fail in confusing ways. Either:

```powershell
curl.exe -sS http://127.0.0.1:8080/healthz    # note the .exe
```

or use Git Bash, or use WSL2 and stop thinking about it.

**Line endings.** Git on Windows may convert line endings on checkout, which breaks shell
scripts. This repository ships a `.gitattributes` that prevents it. If you see
`bad interpreter: /bin/bash^M`, that is what happened — re-clone with the `.gitattributes`
in place.

### Verify

```bash
python3 operations/check_environment.py
```

(On native Windows: `python operations\check_environment.py`.)

---

## The environment check

```bash
python3 operations/check_environment.py
```

It installs nothing, changes nothing, and contacts no cloud service. It checks your Python
version, disk space and outbound network; starts the real application on a spare port and
drives a document and a job through it; runs the test suite; and looks for a container
runtime.

Every result is `PASS`, `WARN` or `FAIL`.

- **All PASS** — you are ready.
- **WARN** — nothing is blocking you. Read them before Lab 1. A missing container runtime is
  a WARN, because the application itself runs without one.
- **FAIL** — bring the output to the week 1 session. **Do not spend an evening on it alone.**
  Diagnosing host setup problems is not what this course assesses, and it is not a good use
  of your 180 minutes.

Example of a healthy run:

```text
  PASS  Python 3.12.3
  PASS  Free disk space: 87.4 GB
  PASS  Application starts and answers /healthz
  PASS  Can store a document
  PASS  Can create and complete a job
  PASS  The application test suite passes
  PASS  Container runtime available: docker
```

## Running the application by hand

```bash
cd application
python3 -m docapp
# then, in another terminal:
curl http://127.0.0.1:8080/healthz
```

`application/README.md` has the full API and the configuration variables.

## Installing pytest (needed from Lab 1)

```bash
pip3 install -r application/requirements-dev.txt
```

That is one package, `pytest`. If `pip3` complains about an externally-managed environment
(common on recent Linux and on Homebrew Python), use a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r application/requirements-dev.txt
```

---

## The Google Cloud CLI (before week 4)

From Lab 2 onwards you drive Google Cloud from your terminal with `gcloud`. Every lab script
calls it.

**Install it before the week 4 session.** Installing needs no Google account, creates
nothing and costs nothing, and the download is a few hundred megabytes, which is the wrong
thing to start on classroom wifi. **Do not sign in or run `gcloud init` yet.** That happens
in the session, straight after you activate the trial (Lab 2, Part 0).

> **Validation status.** The **macOS Homebrew** route has been run (the CLI installs and
> `gcloud --version` answers). The **Ubuntu commands** for WSL were run in an Ubuntu 24.04
> container, which is the same distribution WSL installs, but not on a Windows machine.
> Both were checked against Google's install page on 3 December 2026. Signing in has not
> been run, because it needs a real account.

### macOS

**With Homebrew** (the easiest route; you may already have it from installing Python):

```bash
brew install --cask gcloud-cli
```

Open a **new** terminal window, then go to [check it](#check-it).

**Without Homebrew**, use Google's archive:

1. Find out which Mac you have: `uname -m` prints `arm64` (Apple Silicon) or `x86_64` (Intel).
2. Download the matching file from <https://cloud.google.com/sdk/docs/install-sdk>, in the
   macOS tab: `google-cloud-cli-darwin-arm.tar.gz` for `arm64`, or
   `google-cloud-cli-darwin-x86_64.tar.gz` for `x86_64`.
3. Unpack it in your home folder and run the installer:

   ```bash
   cd ~
   tar -xf ~/Downloads/google-cloud-cli-darwin-arm.tar.gz     # or the x86_64 file
   ./google-cloud-sdk/install.sh
   ```

   Answer **Y** when it offers to update your `PATH`. It may offer to install a Python for
   itself, which is fine: that Python is the CLI's own, separate from the one the course
   application uses.
4. Open a **new** terminal window.

### Windows: inside WSL, not with the Windows installer

Install `gcloud` **inside your WSL Ubuntu**, with the commands below. Do not use Google's
Windows installer, even though the download page offers it first. The lab scripts are bash
scripts that run inside WSL, and they can only call a `gcloud` that is installed there. A
Windows `gcloud` is invisible to them, and the error you get, `gcloud: command not found`,
does not say why.

Open Ubuntu (not PowerShell) and run these, one at a time:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates gnupg curl openssh-client
```

```bash
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
```

```bash
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
```

```bash
sudo apt-get update && sudo apt-get install -y google-cloud-cli
```

The first line adds Google's signing key. The second tells `apt` where Google's packages are.
The third installs the CLI. If the `gpg` command asks whether to overwrite the file, you have
run it before: answer `y`.

**Route B (native Windows) students:** set up WSL now (Route A above) and install `gcloud`
inside it. The Lab 2 scripts are bash, checked on Linux and macOS only, and on native Windows
`gcloud compute ssh` uses PuTTY rather than OpenSSH. Lab 2 is not the week to find out
whether they still work.

### Check it

On either system:

```bash
gcloud --version     # expect "Google Cloud SDK" and a version number
ssh -V               # Lab 2 connects to your VM over SSH; any OpenSSH version is fine
```

If both answer, you are done until week 4. Do not worry about a message saying that updates
are available.

### In the week 4 session: signing in

You do this in class, after the trial is active. It is written here so you can read it
first.

```bash
gcloud init
```

It opens a browser to sign in with the Google account you activated the trial on, asks you
to allow access, and then asks you to pick a project: pick the one you created for the
course. It may ask for a default zone; choose `us-central1-a`, or skip it, because the lab
scripts set their own.

**On WSL the browser may not open**, or it opens but the terminal never finishes waiting.
Press Ctrl-C and run this instead:

```bash
gcloud init --no-launch-browser
```

It prints a long URL. Copy it into your browser on Windows, sign in, and paste the code the
page gives you back into the terminal.

Then check that it took:

```bash
gcloud auth list       # your account, marked ACTIVE with a *
gcloud config list     # account = your account, project = your project id
```

**Two different sign-ins.** `gcloud auth login` (which `gcloud init` runs for you) lets
*you* run `gcloud` commands. In Lab 3 you will also run
`gcloud auth application-default login`, which lets *the application's code* on your laptop
call Google Cloud as you. They are separate credentials, stored separately, and signing in to
one does not sign you in to the other. Lab 3 explains why that matters.

### If something goes wrong

| What you see | Usual cause | Fix |
|---|---|---|
| `gcloud: command not found` straight after installing | The terminal was opened before the install changed your `PATH` | Open a new terminal window |
| `gcloud: command not found` in WSL, but it works in PowerShell | You installed the Windows version | Install inside Ubuntu, with the commands above |
| `NO_PUBKEY` or `not signed` from `apt-get update` | The key step failed or was skipped | Run the `curl … gpg --dearmor` line again, then the last line |
| The sign-in browser never returns to the terminal | Usual on WSL | Ctrl-C, then `gcloud init --no-launch-browser` |
| A command works on the wrong project | `gcloud init` picked a different project | `gcloud config set project YOUR_PROJECT_ID` |
| A university or work network blocks the download | A proxy or firewall | Install at home or on a phone hotspot. Do not spend the session on it. |

## If you get stuck

1. Read the error. This application tries hard to tell you what to fix — a configuration
   error names the variable and what it accepts.
2. Check the troubleshooting section of the lab you are on.
3. **Post it in the class issue log.** One person's solved problem is everyone's solved
   problem, and with one instructor and no teaching assistant that shared log is the only
   scaling mechanism this course has. Posting early is helpful to everyone, not an admission
   of anything.
4. Bring it to the next session.

## What is deliberately not here

No IDE is prescribed — use what you like. No virtual environment is required to *run* the
application, because it has no dependencies. No cloud account before week 4: install
`gcloud` beforehand, but sign in with it only in the week 4 session, after the trial is
active.
