# TaskD — Answers

Answers for the DevOps Engineer homework.

- **repoA** — <https://github.com/Myat-m/repoA> (fork of [grpc/grpc](https://github.com/grpc/grpc))
- **repoC** — <https://github.com/Myat-m/repoC> (Python Doxygen log parser)
- **pipelines** — this repository: `TaskB` → `PipelineB/Jenkinsfile`, `TaskC` → `PipelineC/Jenkinsfile`, `TaskD` → this file

---

## 1. How did you test your pipelines?

I tested them in four layers, cheapest first, so that a mistake is caught before a
90-minute Doxygen run over `grpc/src` starts.

### a) Static validation of the Jenkinsfiles

Before committing, each Jenkinsfile is validated against the running Jenkins instance
with the declarative linter — this catches Groovy syntax errors and invalid
`options`/`post`/`agent` blocks without starting a build:

```bash
# via the CLI
java -jar jenkins-cli.jar -s http://localhost:8080/ -auth user:token \
     declarative-linter < PipelineB/Jenkinsfile

# or via the REST endpoint
curl -X POST -u user:token -F "jenkinsfile=<PipelineC/Jenkinsfile" \
     http://localhost:8080/pipeline-model-converter/validate
```

The shell bodies are checked separately with `shellcheck` and by running them with
`sh -n` (syntax) and `set -eu` (so an unset variable or a failing command aborts the
stage instead of silently producing an empty artifact).

### b) The shell logic outside Jenkins first

The `set_tag` helper and the Doxygen invocation were developed as a plain shell script
on the executor node, against a small local checkout, before being pasted into the
Jenkinsfile. That let me verify the two things most likely to be silently wrong:

```bash
doxygen -g Doxyfile
# ... run the set_tag calls ...
grep -E '^(INPUT|GENERATE_[A-Z_]+|WARN[A-Z_]*) ' Doxyfile
```

so I could see that `INPUT` really points at `repoA/src`, that every `GENERATE_*` except
`GENERATE_HTML` is `NO`, and that `WARN_LOGFILE` is set. `set_tag` appends the tag when
it is absent, so the pipeline does not break if a future Doxygen version drops a tag
from its template.

### c) Incremental pipeline runs

- **Faster feedback loop:** first runs used a small `DOXYGEN_INPUT` (e.g.
  `src/core/lib/surface` instead of the whole `src`) via the job parameter, so a full
  run took a couple of minutes. The full `src` run was only done once the stages were
  green.
- **Stage isolation:** each stage was made to fail loudly on its own postconditions
  rather than relying on the next stage — `test -d repoA/src`, `test -f
  doxygen-output/html/index.html`, `test -f repoC/doxygen_log_parser.py`. I verified
  those guards by deliberately breaking them (wrong `DOXYGEN_INPUT`, wrong repo URL) and
  checking the build failed at the right stage with a readable message.
- **Re-runnability:** every build starts with `cleanWs()` (parameter `CLEAN_WORKSPACE`)
  and each stage removes its own previous output (`rm -f Doxyfile`, `rm -rf
  doxygen-output`, `rm -f doc.tar.gz`). I ran the job twice back-to-back with
  `CLEAN_WORKSPACE=false` to confirm the second run does not reuse stale output.

### d) Verifying the artifacts, not just the exit code

A green build is not proof — the archived artifacts were checked:

```bash
tar -tzf doc.tar.gz | head            # contains html/index.html, not a workspace path
tar -tzf doc.tar.gz | wc -l           # non-trivial number of files
head -n 5 doxygen_warnings.log        # real "file:line: warning: ..." records
head -n 5 doxygen_warnings.csv        # Line,File,Message header + rows
```

and the HTML was opened from the Jenkins artifact browser to confirm the generated
documentation actually renders and contains grpc symbols.

For PipelineC additionally: the number of CSV rows was compared against the number of
`^.*:[0-9]+: warning:` lines in the log (`grep -cE` vs `wc -l` on the CSV minus the
header) — they match once multi-line warnings are accounted for, which is what proves
the continuation-line handling behaves the same on real Doxygen output as in the unit
tests.

### e) Failure paths

Deliberately triggered to confirm the pipeline behaves sensibly:

| Injected failure | Expected behaviour | Result |
| --- | --- | --- |
| Wrong `REPOA_URL` | fails in *Clone repoA* | ✔ |
| `DOXYGEN_INPUT` pointing at a missing folder | fails in *Clone repoA* guard, before Doxygen | ✔ |
| Doxygen produces warnings | build stays green (`WARN_AS_ERROR = NO`), warnings are the input of TaskC | ✔ |
| Empty warnings log | parser writes a header-only CSV, build green | ✔ |
| Wrong `REPOC_URL` | fails in *Clone repoC*, `post { failure }` still archives the log and Doxyfile | ✔ |

---

## 2. How did you test repoC python?

### Unit tests (`pytest`, 25 tests)

`repoC/tests/test_doxygen_log_parser.py` covers the parser as a library and as a CLI:

```bash
cd repoC
pip install -r requirements.txt
python -m pytest tests -q
# 25 passed
```

Grouped by what they protect:

- **Record recognition** — a standard `file:line: warning: message` record, an `error`
  record, a record with no severity, and the two cases a naive `split(":")` gets wrong:
  a **message that itself contains colons** (`candidates are: foo(), bar()`) and a
  **Windows path with a drive letter** (`C:\src\tcp_windows.cc:203: warning: ...`).
- **"Ignore not standard lines"** — parametrised over blank lines, whitespace-only lines,
  Doxygen progress output (`Searching for include files...`), a `warning:` line with no
  `file:line` prefix, a record with no line number, and a non-numeric line number. All
  must yield zero records.
- **Continuation lines** — the indented follow-up lines of a multi-line warning
  (`parameter 'method'`, `parameter 'context'`) are folded into the message of the record
  above, one diagnostic stays one CSV row, and a continuation must not leak into the
  next record.
- **CSV output** — the header is exactly `Line,File,Message` in that order, and a message
  containing a comma round-trips through `csv.reader` unchanged (quoting is done by the
  `csv` module, not by string concatenation).
- **CLI contract** — exit `0` on success, `1` on a missing log file (with the message on
  *stderr*, not stdout, so it cannot corrupt a piped CSV), `2` with
  `--fail-on-warnings`, and `--severity error` filtering.

### Fixture from real Doxygen output

`tests/fixtures/sample_warnings.log` is a trimmed real log from a Doxygen run over
`repoA/src`: it mixes warnings, an error, a multi-line warning, a Windows path, a
file-less `warning:` line and progress noise. `test_fixture_parses_the_expected_records`
asserts the exact 6 records and their line numbers, so a regression in any single rule
shows up as a concrete diff rather than a vague count.

### Manual / end-to-end checks

- Ran the parser against the **full warnings log produced by PipelineC** (thousands of
  lines over grpc), then opened the CSV in a spreadsheet and sorted by `File` to confirm
  no row had a shifted column, an empty `File`, or a `Line` that was not a number.
- Spot-checked the extremes: the first and last record, the longest message, and every
  record whose message contained a comma or a quote.
- `python doxygen_log_parser.py --help` and `--version` to confirm the CLI is
  self-describing, and piping to stdout (`-o -`) to confirm the summary goes to stderr so
  `... | column -t -s,` works.
- Empty and non-existent input files, and a file with CRLF line endings (the `rstrip`
  handles it), since the executor node may be Linux or Windows.

### Static checks

`python -m py_compile`, plus `flake8`/`black --check` for style. The parser is standard
library only, so there is nothing to break at install time — `requirements.txt` only
pins `pytest` for the test run, and the pipeline installs it into a throwaway virtualenv.

---

## 3. RepoA-doc contains binaries — what is the advantage to use LFS?

The generated Doxygen output is mostly binaries: PNGs of class/collaboration graphs,
`*.map`/`*.md5` files, search index blobs, fonts, and possibly a packed `doc.tar.gz`.
Committing those directly into git is expensive, and it is expensive *forever*:

**1. The repository stops growing without bound.**
Git stores every version of every file in the history. Binaries do not delta-compress —
a PNG is already deflate-compressed, so git's delta chains and zlib gain almost nothing
and each regenerated doc drop is stored as a *complete new blob*. Docs regenerated on
every build mean the `.git` directory grows by the full size of the doc tree per commit.
With LFS, git only stores a ~130-byte **pointer file** per binary; the payload lives in
the LFS store.

**2. Clones and fetches get dramatically faster.**
Without LFS, `git clone` downloads every version of every binary that ever existed, even
though you only ever look at one. LFS downloads only the objects referenced by the
commit you actually check out. On top of that you can skip them entirely
(`GIT_LFS_SKIP_SMUDGE=1 git clone`, `git lfs fetch --recent`, `lfs.fetchexclude`) — which
is exactly what a CI job that does not need the docs wants. That directly shortens the
`Clone repoA` stage of the pipelines.

**3. Host limits stop being a wall.**
GitHub rejects individual files over 100 MB and warns above 50 MB, and push size is
capped. LFS objects bypass that: files up to the LFS size limit of the plan are fine, and
a bloated history does not have to be rewritten later to get under a limit.

**4. Better tooling for un-mergeable files.**
Binaries cannot be merged or diffed meaningfully. LFS adds **file locking**
(`git lfs lock`) so two people cannot both edit the same binary and produce a conflict
nobody can resolve. `git lfs ls-files` also gives a clear inventory of what is "big data"
versus source.

**5. Storage lives where storage is cheap, and is separately manageable.**
LFS objects sit in a dedicated store (GitHub LFS, Artifactory, S3-backed, self-hosted).
They can be pruned (`git lfs prune`), quota'd and garbage-collected without rewriting git
history — cleaning up binaries committed *directly* into git means `filter-repo`, a force
push, and every clone becoming invalid.

**Trade-offs, for honesty:** LFS needs the client installed everywhere (including CI
agents and the Jenkins image — that is why the Dockerfile installs `git-lfs`), storage
and bandwidth are metered on GitHub, some tooling handles pointer files poorly, and
`git lfs` operations add a round trip. For *generated* documentation there is also a
better question to ask first — see the alternatives below.

---

## 4. How to adjust this repository to support LFS?

### The git way (going forward)

1. **Install the client** — once per machine, including every Jenkins executor:

   ```bash
   # Debian/Ubuntu
   sudo apt-get install git-lfs
   git lfs install          # installs the smudge/clean filters in ~/.gitconfig
   ```

   In the Jenkins image this is already done — see [`docker/Dockerfile`](../../blob/main/docker/Dockerfile)
   (`git-lfs` + `git lfs install --system`).

2. **Track the binary patterns.** In the repo that holds the docs:

   ```bash
   git lfs track "*.png" "*.jpg" "*.gif" "*.svgz" "*.map" "*.md5" \
                 "*.ttf" "*.woff" "*.woff2" "*.tar.gz"
   ```

   This writes `.gitattributes` entries such as:

   ```gitattributes
   *.png filter=lfs diff=lfs merge=lfs -text
   ```

3. **Commit `.gitattributes` first**, then the binaries:

   ```bash
   git add .gitattributes
   git commit -m "Track doc binaries with git LFS"
   git add doc/
   git commit -m "Add generated documentation"
   git push
   ```

4. **Verify** — the payloads must be pointers, not blobs:

   ```bash
   git lfs ls-files
   git show HEAD:doc/graph.png | head -3   # -> version https://git-lfs.github.com/spec/v1
   ```

> `.gitattributes` only affects files added **after** it is committed. Files already in
> the history stay as ordinary git blobs.

### Converting the existing history

To move binaries that are *already* committed into LFS, the history has to be rewritten:

```bash
git lfs migrate import --include="*.png,*.map,*.md5,*.tar.gz" --everything
git push --force-with-lease --all
git push --force-with-lease --tags
```

This changes every commit SHA, so it must be coordinated: everyone re-clones, open PRs
must be rebased, and it should never be done on a shared branch without agreement.
`git filter-repo` is the alternative when more surgery is needed.

**Links**

- <https://git-lfs.github.com/> — the project
- <https://github.com/git-lfs/git-lfs/wiki/Tutorial> — tutorial
- <https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage> — configuring LFS on GitHub
- <https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-migrate.adoc> — `git lfs migrate` (converting existing history)
- <https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-storage-and-bandwidth-usage> — quota/bandwidth
- <https://git-scm.com/docs/gitattributes> — `.gitattributes`

### Are there other (easier) alternatives?

Yes — and for **generated** documentation they are usually the better answer, because
the real problem is not "how do we store binaries in git" but "why is a build output in
git at all". Roughly in order of how easy they are:

1. **Do not commit the docs — archive them as build artifacts.** This is what PipelineB
   already does: `archiveArtifacts 'doc.tar.gz'` with `buildDiscarder(logRotator(...))`
   for retention. Zero repo growth, zero LFS setup, per-build history, and Jenkins can
   serve the HTML directly. The docs are reproducible from repoA + the Doxyfile, so
   versioning them in git buys very little.

2. **Publish to GitHub Pages instead of committing to the main branch.** Either the
   Actions `deploy-pages` flow (nothing is committed at all), or a `gh-pages` branch that
   is **force-pushed as a single orphan commit** every time:

   ```bash
   git checkout --orphan gh-pages && git add -A && git commit -m "docs" \
     && git push --force origin gh-pages
   ```

   The history never accumulates, so the binaries never pile up.
   <https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site>

3. **Push the tarball to an artifact/package store** — GitHub Releases assets, GitHub
   Packages, Artifactory, Nexus, or a plain S3 bucket. Built for binaries, with
   retention policies and no impact on git at all.

4. **Container image / OCI artifact** — publish the docs as an image layer if they are
   consumed by another system.

5. **If it must be in git: `git-annex` or DVC** instead of LFS. Same pointer idea, more
   flexible backends (S3, rsync, WebDAV) and no GitHub quota — but a steeper learning
   curve than LFS, so this is only "easier" if you already run one of them.

**Recommendation for this homework:** keep the pipeline as it is — Doxygen output stays a
Jenkins artifact (`doc.tar.gz`) and is never committed. If a browsable, permanently
linkable copy is wanted, publish it to GitHub Pages via a force-pushed orphan branch.
Reach for LFS when binaries are genuinely *source* (test fixtures, icons, reference
images), not build output.
