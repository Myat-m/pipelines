# DevOps Engineer Homework — pipelines

Jenkins pipelines and documentation for the DevOps homework.

## Repositories

| Repo | Purpose |
| --- | --- |
| [repoA](https://github.com/Myat-m/repoA) | Fork of [grpc/grpc](https://github.com/grpc/grpc) — the C/C++ sources that get documented |
| [repoC](https://github.com/Myat-m/repoC) | Python Doxygen warnings log parser (+ `requirements.txt`) |
| **this repo** | Pipelines and README, one branch per task |

## Branch layout

Artifacts of each task live in their own branch:

| Branch | Contents |
| --- | --- |
| `main` | This overview + the Jenkins Docker image (`docker/`) |
| `TaskB` | `PipelineB/Jenkinsfile` |
| `TaskC` | `PipelineC/Jenkinsfile` |
| `TaskD` | `README.md` with the answers |

## Pipelines

Both are **declarative pipelines**, no freestyle jobs and no shared libraries.

**PipelineB** (`TaskB` branch) — clone repoA → `doxygen -g` to generate the config →
adjust it (`INPUT = repoA/src`, HTML output only) → run Doxygen → pack the output as
`doc.tar.gz` → archive it.

**PipelineC** (`TaskC` branch) — PipelineB plus: Doxygen also writes a warnings file
(`WARN_LOGFILE`) → clone repoC → install its dependencies in a virtualenv → run the
parser with the warnings file as parameter → archive `doxygen_warnings.log` and
`doxygen_warnings.csv`.

### Required Jenkins plugins

| Plugin | Used for |
| --- | --- |
| `workflow-aggregator` (Pipeline) | declarative `pipeline { }`, `stages`, `post`, `options`, `parameters` |
| `git` | `checkout([$class: 'GitSCM', ...])` of repoA and repoC |
| `timestamper` | `options { timestamps() }` |
| `ws-cleanup` | `cleanWs()` |
| `pipeline-stage-view` | stage-by-stage run view (optional, used for screenshots) |
| `credentials-binding`, `ssh-credentials` | only if repoA/repoC are private |

`archiveArtifacts`, `buildDiscarder`, `timeout` and `disableConcurrentBuilds` are Jenkins
core / part of the Pipeline suite and need nothing extra.

The plugin list is also machine-readable in [`docker/plugins.txt`](docker/plugins.txt).

### Executor node requirements

The pipelines run on the controller (`agent any`) and need, on `PATH`:

- `python3` 3.x (with `venv` — Debian/Ubuntu: `python3-venv`)
- `doxygen` ([doxygen.nl](https://www.doxygen.nl/index.html))
- `git`, `tar`, `gzip`, GNU `sed`/`grep`

The `sh` steps are POSIX shell, so the node must be Linux (or a Windows node with a
POSIX shell). The Docker image below provides exactly this environment.

## Jenkins in Docker

[`docker/Dockerfile`](docker/Dockerfile) builds a Jenkins LTS controller (2.568.2) with
Doxygen 1.9.8, Graphviz, Python 3 (+ pip/venv), git and git-lfs already installed, and the
plugins above baked in.

```bash
# build + run
docker build -t als-jenkins:latest docker/
docker run -d --name als-jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  als-jenkins:latest

# or
docker compose -f docker/docker-compose.yml up -d --build
```

Then open <http://localhost:8080>. The setup wizard is disabled
(`-Djenkins.install.runSetupWizard=false`) so the instance is usable immediately —
remove that flag in `JAVA_OPTS` if you want the wizard and the initial admin password
(`docker exec als-jenkins cat /var/jenkins_home/secrets/initialAdminPassword`).

Verify the executor tooling once the container is up:

```bash
docker exec als-jenkins sh -c 'doxygen --version; python3 --version; git --version'
```

> **Security note** — with the setup wizard disabled and no security realm configured,
> this Jenkins has *no authentication*: anyone who can reach port 8080 has full
> permissions. The compose file additionally clears
> `hudson.model.DirectoryBrowserSupport.CSP` so archived Doxygen HTML renders in the UI.
> Both are fine for a throwaway instance bound to localhost, and both are unacceptable on
> anything reachable by others.

### Behind a TLS-inspecting corporate proxy

If your network terminates HTTPS with its own CA, the build fails at the plugin step with
`PKIX path building failed`, and later the pipelines cannot clone repoA over HTTPS. Export
the proxy's root CA and drop it into `docker/certs/` as a `.crt` (PEM) file before
building:

```bash
openssl s_client -showcerts -connect updates.jenkins.io:443 \
        -servername updates.jenkins.io </dev/null 2>/dev/null \
  | awk '/BEGIN CERT/,/END CERT/' > docker/certs/corporate-ca.crt
```

The Dockerfile installs anything in that directory into **both** the Debian trust store
(for git/curl/pip) and the JVM keystore (for Jenkins itself). The directory is committed
empty and `*.crt` is gitignored, so clean networks are unaffected and no corporate
certificate ends up in a public repo.

### Creating the jobs

For each pipeline: **New Item → Pipeline** → *Pipeline script from SCM* → *Git* →
this repository URL →

| Job | Branch specifier | Script Path |
| --- | --- | --- |
| `PipelineB` | `*/TaskB` | `PipelineB/Jenkinsfile` |
| `PipelineC` | `*/TaskC` | `PipelineC/Jenkinsfile` |

Both jobs expose parameters (`REPOA_URL`, `REPOA_BRANCH`, `REPOC_URL`, `REPOC_BRANCH`,
`DOXYGEN_INPUT`, `CLEAN_WORKSPACE`); the defaults point at the repos above. Run the job
once so Jenkins picks the parameters up from the Jenkinsfile.

## Answers (TaskD)

See the [`TaskD`](../../tree/TaskD) branch.

## Step-by-step guide

[`GUIDE.md`](GUIDE.md) walks through the whole homework end to end: repositories,
pushing to GitHub, running Jenkins in Docker, creating and testing both pipelines,
troubleshooting, and a submission checklist.
