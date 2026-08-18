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

[`docker/Dockerfile`](docker/Dockerfile) builds a Jenkins LTS controller with Doxygen,
Graphviz, Python 3 (+ pip/venv), git and git-lfs already installed, and the plugins above
baked in.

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

> The compose file also clears `hudson.model.DirectoryBrowserSupport.CSP` so archived
> Doxygen HTML renders inside Jenkins. That relaxes the content-security-policy for
> archived files — fine for a local homework instance, not for a shared server.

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
