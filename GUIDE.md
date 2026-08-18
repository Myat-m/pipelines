# Homework guide — from zero to a green pipeline

Step-by-step walkthrough of the whole DevOps Engineer homework: repositories,
pushing to GitHub, running Jenkins in Docker, creating both pipelines, testing them,
and the checklist to hand in.

Every command below is written for **Git Bash on Windows** (PowerShell notes where they
differ). Paths assume the project lives at `d:\New folder\ALS`.

**Contents**

1. [Prerequisites](#1-prerequisites)
2. [The three repositories](#2-the-three-repositories)
3. [Push everything to GitHub](#3-push-everything-to-github)
4. [Build and run Jenkins in Docker](#4-build-and-run-jenkins-in-docker)
5. [Create the PipelineB job](#5-create-the-pipelineb-job)
6. [Run and verify PipelineB](#6-run-and-verify-pipelineb)
7. [Create and verify PipelineC](#7-create-and-verify-pipelinec)
8. [Test repoC on its own](#8-test-repoc-on-its-own)
9. [Fast local testing without Jenkins](#9-fast-local-testing-without-jenkins)
10. [Troubleshooting](#10-troubleshooting)
11. [Submission checklist](#11-submission-checklist)

---

## 1. Prerequisites

On the host machine:

| Tool | Why | Check |
| --- | --- | --- |
| Docker Desktop | runs Jenkins | `docker --version` |
| Git | repositories | `git --version` |
| Python 3.x | running repoC's tests locally | `python --version` |
| A GitHub account | publishing the three repos | — |

Nothing else needs installing on the host: **Doxygen and Python for the pipelines live
inside the Jenkins container**, not on Windows.

Make sure Docker Desktop is actually running (whale icon in the tray) before step 4.

---

## 2. The three repositories

The homework asks for three repositories:

| Repo | Role | Location |
| --- | --- | --- |
| `repoA` | fork of [grpc/grpc](https://github.com/grpc/grpc) — the C/C++ sources | `ALS/repoA` |
| `repoC` | the Python Doxygen log parser | `ALS/repoC` |
| `pipelines` | Jenkinsfiles + README, one branch per task | `ALS/pipelines` |

### 2.1 repoA — the fork

Done on GitHub, not locally: open <https://github.com/grpc/grpc> → **Fork** → creates
`https://github.com/Myat-m/repoA`. Nothing in it needs changing; the pipelines only read
its `src/` folder.

### 2.2 repoC — the parser

```
repoC/
├── doxygen_log_parser.py        # the CLI
├── requirements.txt             # pytest (the parser itself is stdlib-only)
├── README.md
├── .gitignore
└── tests/
    ├── test_doxygen_log_parser.py
    └── fixtures/sample_warnings.log
```

### 2.3 pipelines — one branch per task

The homework requires "store artifacts of each task in separate branch". The layout:

| Branch | Contents |
| --- | --- |
| `main` | overview `README.md`, `docker/`, this guide |
| `TaskB` | `PipelineB/Jenkinsfile` |
| `TaskC` | `PipelineC/Jenkinsfile` (branched off `TaskB`, so it has both) |
| `TaskD` | `README.md` — the answers |

> **This is why files seem to "disappear".** `PipelineB/` only exists on the `TaskB`
> branch. On `main` the folder is genuinely not there. Switch with
> `git checkout TaskB`, or in VSCode click the branch name in the bottom-left status bar.
> To read a file without switching: `git show TaskB:PipelineB/Jenkinsfile`.

Verify the layout at any time:

```bash
cd "d:/New folder/ALS/pipelines"
for b in main TaskB TaskC TaskD; do echo "-- $b"; git ls-tree -r --name-only $b; done
```

---

## 3. Push everything to GitHub

Create two empty repositories on GitHub first — `repoC` and `pipelines`. **Do not** let
GitHub add a README, .gitignore or licence; the local repos already have commits and an
initialised remote would need a merge.

```bash
# --- pipelines: pushes all four branches ---
cd "d:/New folder/ALS/pipelines"
git remote add origin https://github.com/Myat-m/pipelines.git
git push -u origin --all

# --- repoC ---
cd "d:/New folder/ALS/repoC"
git remote add origin https://github.com/Myat-m/repoC.git
git push -u origin main
```

If `git remote add` says *remote origin already exists*, the remote is set — skip that
line and just push.

Confirm all four branches arrived:

```bash
git -C "d:/New folder/ALS/pipelines" ls-remote --heads origin
```

After pushing, the files live at:

| What | URL |
| --- | --- |
| PipelineB | `github.com/Myat-m/pipelines/blob/TaskB/PipelineB/Jenkinsfile` |
| PipelineC | `github.com/Myat-m/pipelines/blob/TaskC/PipelineC/Jenkinsfile` |
| TaskD answers | `github.com/Myat-m/pipelines/blob/TaskD/README.md` |

In the GitHub UI, use the **branch dropdown** at the top-left of the file list to move
between `main` / `TaskB` / `TaskC` / `TaskD`.

> Make all three repositories **public** — the homework asks for public links.

---

## 4. Build and run Jenkins in Docker

The image in [`docker/Dockerfile`](docker/Dockerfile) is a Jenkins LTS controller that
also acts as the executor node, so it ships the tools the pipelines need:

- Jenkins **2.568.2 LTS** (jdk21)
- **Doxygen 1.9.8** + Graphviz
- **Python 3.13** with `pip` and `venv`
- git 2.47 + git-lfs
- the required plugins, baked in from [`docker/plugins.txt`](docker/plugins.txt)

```bash
cd "d:/New folder/ALS/pipelines"
docker compose -f docker/docker-compose.yml up -d --build
```

First build takes a few minutes (base image + apt + plugins). Then check it came up:

```bash
docker ps --filter name=als-jenkins
docker exec als-jenkins sh -c 'doxygen --version; python3 --version; git --version'
docker logs als-jenkins | grep -i "Failed to load:"     # must print nothing
```

Open <http://localhost:8080>. **No login is required** — the setup wizard is disabled.

> **Security:** with no setup wizard and no security realm, this Jenkins has *no
> authentication at all*; anyone who can reach port 8080 has full control. That is
> acceptable for a throwaway instance on localhost and unacceptable anywhere else. To get
> the normal wizard + admin password instead, remove
> `-Djenkins.install.runSetupWizard=false` from `JAVA_OPTS` in
> `docker/docker-compose.yml`, rebuild, and read the password with:
> `docker exec als-jenkins cat /var/jenkins_home/secrets/initialAdminPassword`

### 4.1 If your network inspects TLS (corporate proxy)

Symptom — the build fails at the plugin step:

```
Unable to retrieve JSON from https://updates.jenkins.io/update-center.json:
PKIX path building failed: unable to find valid certification path to requested target
```

Your proxy re-signs HTTPS with its own CA, which nothing in the container trusts. (`apt`
still works, because Debian's repositories are plain HTTP — so this only shows up at the
plugin step, and later when the pipeline tries to clone repoA.)

Export the proxy's root CA into `docker/certs/` and rebuild:

```bash
cd "d:/New folder/ALS/pipelines"
openssl s_client -showcerts -connect updates.jenkins.io:443 \
        -servername updates.jenkins.io </dev/null 2>/dev/null \
  | awk '/BEGIN CERT/,/END CERT/' > docker/certs/corporate-ca.crt

docker compose -f docker/docker-compose.yml up -d --build
```

The Dockerfile installs everything in `docker/certs/*.crt` into **both** the Debian trust
store (git, curl, pip) and the JVM keystore (Jenkins itself). `*.crt` is gitignored, so no
corporate certificate ends up in the public repo, and the directory ships empty so clean
networks are unaffected.

No `openssl` on the host? Run it in a container:

```bash
docker run --rm alpine sh -c \
  'apk add -q openssl && echo | openssl s_client -showcerts -connect updates.jenkins.io:443 2>/dev/null' \
  | awk '/BEGIN CERT/,/END CERT/' > docker/certs/corporate-ca.crt
```

### 4.2 Useful container commands

```bash
docker logs -f als-jenkins                                   # follow the log
docker exec -it als-jenkins bash                             # shell inside
docker compose -f docker/docker-compose.yml restart          # restart
docker compose -f docker/docker-compose.yml down             # stop, keep jobs+history
docker compose -f docker/docker-compose.yml down -v          # stop and WIPE everything
```

`down -v` deletes the `jenkins_home` volume: all jobs, builds and artifacts. Only use it
when you deliberately want a clean Jenkins (see [10.2](#102-a-plugin-is-not-loaded)).

---

## 5. Create the PipelineB job

There are two ways to give Jenkins a pipeline definition. **Pipeline script from SCM** is
the one the homework expects — the Jenkinsfile lives in the repository and Jenkins fetches
it on every build, so the pipeline is version-controlled and reviewable. *Pipeline script*
(inline) stores the script inside Jenkins, where nobody else can see it.

### 5.1 Create the job

**New Item** → name `PipelineB` → select **Pipeline** → **OK**.

You land on the configuration page. Scroll to the very bottom — the **Pipeline** section.

### 5.2 Set up "Pipeline script from SCM" — field by field

Change the **Definition** dropdown from `Pipeline script` to **`Pipeline script from
SCM`** *first*. The large script textarea is replaced by a set of SCM fields; everything
below only appears after this change.

| # | Field | Value | Notes |
| --- | --- | --- | --- |
| 1 | **Definition** | `Pipeline script from SCM` | change this first |
| 2 | **SCM** | `Git` | reveals the git fields |
| 3 | **Repository URL** | `https://github.com/Myat-m/pipelines.git` | the `.git` suffix is optional |
| 4 | **Credentials** | `- none -` | public repo needs none; see 5.5 for private |
| 5 | **Branch Specifier** | `*/TaskB` | **not** `main` — the Jenkinsfile lives on `TaskB` |
| 6 | **Script Path** | `PipelineB/Jenkinsfile` | relative to the repo root, case sensitive |
| 7 | **Lightweight checkout** | ✔ leave ticked | fetches just the Jenkinsfile, not the whole repo |

Click **Save**.

Two fields are worth understanding rather than copying:

- **Branch Specifier** — `*/TaskB` means "branch `TaskB` on any remote". Plain `TaskB`
  also works. This is the single most common mistake: leaving it at the default `*/master`
  or `*/main`, where `PipelineB/Jenkinsfile` does not exist.
- **Script Path** — a path *inside the repository*, not on the executor. For this repo it
  is `PipelineB/Jenkinsfile` on `TaskB`, and `PipelineC/Jenkinsfile` on `TaskC`. The
  default is `Jenkinsfile` at the repo root, which is not where ours are.

### 5.3 For PipelineC

Identical, with two values changed:

| Field | PipelineB | PipelineC |
| --- | --- | --- |
| Branch Specifier | `*/TaskB` | `*/TaskC` |
| Script Path | `PipelineB/Jenkinsfile` | `PipelineC/Jenkinsfile` |

### 5.4 Converting an existing inline job to SCM

If you already pasted the script in (handy before step 3's push), you do not need to
recreate the job:

**PipelineB** → **Configure** → scroll to *Pipeline* → change **Definition** to
`Pipeline script from SCM` → fill in the table in 5.2 → **Save**.

The pasted script is discarded when you switch, so make sure the repository copy is the
one you want first.

### 5.5 If the repository is private

Add credentials once, then select them in field 4:

**Manage Jenkins** → **Credentials** → **System** → **Global credentials** → **Add
Credentials**

| Field | Value |
| --- | --- |
| Kind | `Username with password` |
| Username | your GitHub username |
| Password | a **personal access token**, not your account password |
| ID | e.g. `github-pat` |

GitHub removed password authentication for git over HTTPS — a plain password fails with
`Authentication failed`. Generate a token at **GitHub → Settings → Developer settings →
Personal access tokens** with `repo` scope. (Making the repositories public, as the
homework asks, avoids all of this.)

### 5.6 Confirm it actually came from SCM

Build the job, then look at the **first line of the console output**:

```
Obtained PipelineB/Jenkinsfile from git https://github.com/Myat-m/pipelines.git
Checking out Revision c58c06b8... (refs/remotes/origin/TaskB)
```

That line is the proof the definition was fetched from the repository. If it is missing,
the job is still running an inline script.

> **The first build always runs with default parameters.** Jenkins only learns a job's
> parameters *by running the Jenkinsfile once*, so on the first run the "Build with
> Parameters" form does not exist yet. Build once, then the parameters appear.

### 5.7 SCM troubleshooting

| Error in the console | Cause | Fix |
| --- | --- | --- |
| `Unable to find Jenkinsfile ... PipelineB/Jenkinsfile` | wrong Script Path, or right path on the wrong branch | check field 5 and 6 together |
| `Couldn't find any revision to build. Verify the repository and branch configuration` | Branch Specifier names a branch that is not on the remote | `git ls-remote --heads origin` to list what is actually there |
| `Authentication failed` / `could not read Username` | private repo, no credentials | see 5.5 |
| `remote: Repository not found` | typo in the URL, or the repo is private and credentials are missing | — |
| Changes to the Jenkinsfile have no effect | you edited locally but did not push | `git push`; Jenkins reads the remote, not your disk |

---

## 6. Run and verify PipelineB

### 6.1 A fast first run

The full `src` tree of grpc takes a long time to document. For the first run, shrink the
input:

**Build with Parameters** → set `DOXYGEN_INPUT` to `src/core/lib/surface` → **Build**.

That finishes in a couple of minutes and exercises every stage. Once it is green, run it
again with the default `DOXYGEN_INPUT=src` for the real artifact.

### 6.2 What a good run looks like

Six stages, all green:

```
Prepare workspace → Clone repoA → Generate Doxygen config
→ Adjust Doxygen config → Run Doxygen → Pack documentation
```

Key lines in the console output:

```
repoA checked out at 162662c
generated Doxyfile (2863 lines)
--- effective configuration ---
INPUT = repoA/src
GENERATE_HTML = YES
GENERATE_LATEX = NO
...
generated 262 files
doc.tar.gz
```

### 6.3 Verify the artifact, not just the green tick

On the build page the **Build Artifacts** section should list `doc.tar.gz` and
`Doxyfile`. Check the tarball really contains the HTML docs:

```bash
docker exec als-jenkins sh -c \
  'tar -tzf /var/jenkins_home/jobs/PipelineB/builds/lastSuccessfulBuild/archive/doc.tar.gz | head'
```

Expect `./html/index.html` and friends — paths starting with `./html/`, **not** the
workspace path. Then download `doc.tar.gz` from the Jenkins UI, unpack it, and open
`html/index.html` in a browser to confirm grpc classes are actually documented.

Also read the *Adjust Doxygen config* stage output and confirm with your own eyes that
`INPUT` points at `repoA/src` and every `GENERATE_*` except `GENERATE_HTML` is `NO` —
that is exactly what TaskB asks for.

> Doxygen prints warnings to the console in PipelineB (they are only redirected to a file
> in PipelineC). A long list of `... is not documented` warnings is **normal** and does
> not fail the build.

### 6.4 Failure paths worth trying

Proving the pipeline fails *correctly* is part of testing it:

| Change a parameter to | Should fail at | Why it matters |
| --- | --- | --- |
| `REPOA_URL` = a nonexistent repo | *Clone repoA* | bad input is caught immediately |
| `DOXYGEN_INPUT` = `nope` | the guard in *Clone repoA* | fails in seconds, not after a 90-minute Doxygen run |
| `REPOA_BRANCH` = `no-such-branch` | *Clone repoA* | — |

---

## 7. Create and verify PipelineC

**New Item** → name `PipelineC` → **Pipeline** → **OK**, then the same SCM setup as
[5.2](#52-set-up-pipeline-script-from-scm--field-by-field) with two values changed:

| Field | Value |
| --- | --- |
| Branch Specifier | `*/TaskC` |
| Script Path | `PipelineC/Jenkinsfile` |

PipelineC is PipelineB plus four stages. Check `REPOC_URL` points at your real repoC
before running, or it fails at *Clone repoC*.

### 7.1 What is different

- **Adjust Doxygen config** additionally sets the message options —
  `WARNINGS`, `WARN_IF_UNDOCUMENTED`, `WARN_NO_PARAMDOC`, `WARN_AS_ERROR = NO` and
  `WARN_LOGFILE = doxygen_warnings.log`. Warnings now go to a *file* instead of the
  console.
- **Clone repoC** and **Install repoC dependencies** — the requirements are installed
  into a throwaway virtualenv (`python3 -m venv .venv`), which keeps the executor node's
  interpreter clean and avoids the PEP 668 *externally-managed-environment* error.
- **Parse Doxygen warnings** runs the parser with the log as its parameter and writes
  `doxygen_warnings.csv`.

Nine stages, and four artifacts archived: `doc.tar.gz`, `Doxyfile`,
`doxygen_warnings.log`, `doxygen_warnings.csv`.

### 7.2 Verify the CSV

Open `doxygen_warnings.csv` from the build artifacts. It must start with exactly:

```csv
Line,File,Message
42,/…/repoA/src/core/lib/surface/call.h,"Member … has @param documentation sections but no @brief"
```

Then cross-check the row count against the log — this is the one check the unit tests
cannot do for you, because it compares the parser against *real* Doxygen output:

```bash
docker exec als-jenkins sh -c '
cd /var/jenkins_home/jobs/PipelineC/builds/lastSuccessfulBuild/archive
echo "records in log: $(grep -cE "^.+:[0-9]+: (warning|error):" doxygen_warnings.log)"
echo "rows in csv:    $(( $(wc -l < doxygen_warnings.csv) - 1 ))"'
```

The two numbers must agree. A mismatch means multi-line warnings are being folded
differently than expected.

Sanity-check the columns too: every `Line` must be a number, no `File` may be empty, and
messages containing commas must be quoted.

---

## 8. Test repoC on its own

The parser is tested independently of Jenkins:

```bash
cd "d:/New folder/ALS/repoC"
pip install -r requirements.txt
python -m pytest tests -q
```

Expected: **25 passed**. The suite covers

- standard records, `error` records, records with no severity;
- the two cases a naive `split(":")` gets wrong — messages containing colons
  (`candidates are: foo(), bar()`) and Windows drive letters (`C:\src\x.cc:203:`);
- ignoring non-standard lines (blank, progress output, `warning:` with no `file:line`,
  non-numeric line numbers);
- folding indented continuation lines into one record;
- CSV header order and comma/quote escaping;
- CLI exit codes — `0` success, `1` missing file, `2` with `--fail-on-warnings`.

Try it by hand as well:

```bash
python doxygen_log_parser.py tests/fixtures/sample_warnings.log
python doxygen_log_parser.py tests/fixtures/sample_warnings.log -o out.csv -s error
python doxygen_log_parser.py --help
```

The summary line goes to **stderr** and only the CSV to stdout, so `-o -` can be piped
safely.

---

## 9. Fast local testing without Jenkins

The highest-value test in the whole homework: run the pipeline's shell logic in a
container in ~2 minutes instead of waiting on a full Jenkins build. It catches nearly
every mistake in the Doxyfile rewriting, which is the part most likely to be silently
wrong.

```bash
docker run --rm -v "d:/New folder/ALS/repoA:/src-ro:ro" -w /work debian:bookworm-slim sh -c '
  apt-get update -qq && apt-get install -y -qq doxygen git python3
  mkdir -p /work/repoA/src && cp -r /src-ro/src/core/lib/surface /work/repoA/src/
  cd /work
  doxygen -g Doxyfile
  sed -i -E "s|^[[:space:]]*INPUT[[:space:]]*=.*|INPUT = repoA/src|" Doxyfile
  sed -i -E "s|^[[:space:]]*GENERATE_LATEX[[:space:]]*=.*|GENERATE_LATEX = NO|" Doxyfile
  sed -i -E "s|^[[:space:]]*OUTPUT_DIRECTORY[[:space:]]*=.*|OUTPUT_DIRECTORY = doxygen-output|" Doxyfile
  doxygen Doxyfile
  tar -czf doc.tar.gz -C doxygen-output .
  ls -lh doc.tar.gz && tar -tzf doc.tar.gz | head'
```

Also lint the Jenkinsfile before committing — catches Groovy and declarative errors in
seconds without a build:

```bash
curl -X POST -F "jenkinsfile=<PipelineB/Jenkinsfile" \
     http://localhost:8080/pipeline-model-converter/validate
```

---

## 10. Troubleshooting

### 10.1 `No such DSL method 'cleanWs' found among steps [...]`

A plugin the pipeline needs is installed but **not loaded**. Confirm with:

```bash
docker logs als-jenkins 2>&1 | grep -A3 "Failed to load:"
```

The cause seen in this project was a dependency chain: an old `junit` →
`matrix-project` refused to load → `ws-cleanup` depends on it → also refused →
`cleanWs()` no longer exists. It came from passing `--latest false` to
`jenkins-plugin-cli`, which resolves the *minimum* version of every transitive dependency
and so produces a self-contradictory set. The Dockerfile no longer passes that flag.

Note Jenkins logs this at **startup** and then carries on, so the symptom only surfaces
mid-build.

### 10.2 A plugin is not loaded

Rebuilding alone is not enough — plugins already unpacked into the `jenkins_home` volume
are pinned and win over the image. Back the jobs up, recreate the volume, restore:

```bash
cd "d:/New folder/ALS/pipelines"
docker cp als-jenkins:/var/jenkins_home/jobs ./jobs-backup     # 1. save jobs
docker compose -f docker/docker-compose.yml down -v            # 2. wipe volume
docker compose -f docker/docker-compose.yml up -d --build      # 3. rebuild
# wait for http://localhost:8080 to answer, then:
docker cp ./jobs-backup/PipelineB als-jenkins:/var/jenkins_home/jobs/PipelineB
docker exec -u root als-jenkins chown -R jenkins:jenkins /var/jenkins_home/jobs
docker restart als-jenkins                                     # 4. reload config
```

### 10.3 `PKIX path building failed` during the image build

TLS-inspecting proxy — see [4.1](#41-if-your-network-inspects-tls-corporate-proxy).

### 10.4 Plugins require a newer Jenkins

```
git (5.10.1) requires a greater version of Jenkins (2.504.3) than 2.492.1
```

`jenkins-plugin-cli` installs current plugin releases, which declare a minimum Jenkins
version. Bump the `FROM` line in `docker/Dockerfile` to a recent LTS and rebuild. Find
the current one with:

```bash
docker run --rm jenkins/jenkins:lts-jdk21 sh -c 'echo $JENKINS_VERSION'
```

### 10.5 `PipelineB/` folder is missing from the working tree

You are on the wrong branch — see [2.3](#23-pipelines--one-branch-per-task).

### 10.6 The build has no parameters

Build once with defaults; Jenkins registers a job's parameters only after it has run the
Jenkinsfile once.

### 10.7 Port 8080 already in use

```bash
netstat -ano | findstr :8080
```

Either stop the other process, or change the mapping in `docker/docker-compose.yml` to
e.g. `"8081:8080"` and use <http://localhost:8081>.

---

## 11. Submission checklist

**Repositories — all public**

- [ ] `repoA` is a fork of grpc/grpc
- [ ] `repoC` contains the parser, `requirements.txt`, tests and a README
- [ ] `pipelines` has all four branches pushed: `main`, `TaskB`, `TaskC`, `TaskD`

**TaskB**

- [ ] `PipelineB/Jenkinsfile` on the `TaskB` branch
- [ ] declarative pipeline — no freestyle job, no shared library
- [ ] config generated on the node with `doxygen -g`, not hand-written
- [ ] `INPUT` set to `src`, HTML the only output
- [ ] output packed as `doc.tar.gz` and archived
- [ ] a green build to show for it

**TaskC**

- [ ] `PipelineC/Jenkinsfile` on the `TaskC` branch, extending PipelineB
- [ ] Doxygen writes a warnings file via `WARN_LOGFILE`
- [ ] repoC cloned and its dependencies installed
- [ ] parser run with the warnings file as its parameter
- [ ] CSV with `Line,File,Message` archived

**TaskD**

- [ ] `README.md` on the `TaskD` branch answering all four questions:
      how the pipelines were tested, how repoC was tested, the advantages of git LFS,
      and how to adjust the repository to support it (plus easier alternatives)

**Also worth including**

- [ ] the required Jenkins plugins listed — `README.md` on `main` and `docker/plugins.txt`
- [ ] screenshots of both pipelines' stage view, green
- [ ] the three public repository links in your reply
