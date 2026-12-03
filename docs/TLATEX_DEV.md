# TLATeX overhaul — developer workflow

This guide sets up a reproducible loop for overhauling the **TLATeX typesetter**.
The short version for agents and new teammates is [CLAUDE.md](../CLAUDE.md)
(also reachable as `AGENTS.md`); this document is the full reference.

## What you're actually editing

TLATeX (`tla2tex.TLA` / `tla2tex.TeX`) is **Java** and lives in the
[`tlaplus/tlaplus`](https://github.com/tlaplus/tlaplus) repo under
`tlatools/org.lamport.tlatools/src/tla2tex/`. It ships compiled inside
`tla2tools.jar`. This VS Code extension does **not** contain the typesetter — it
only shells out to the jar (see `runTex` in [src/tla2tools.ts](../src/tla2tools.ts),
which runs `java -cp tools/tla2tools.jar tla2tex.TLA …`).

So the loop is: **edit the Java source → rebuild `tla2tools.jar` → run the
tla2tex tests and/or swap the jar into this extension and use *Export module to
LaTeX/PDF*.** The [scripts/tlatex-dev.sh](../scripts/tlatex-dev.sh) helper (and
matching `npm run tlatex:*` scripts) automate every step.

## Where the source lives

The Java source is the **`tlaplus/` git submodule**, our fork
[`tdcinaz/tlaplus`](https://github.com/tdcinaz/tlaplus) on branch
**`tlatex-overhaul`** (see [.gitmodules](../.gitmodules)). This repo records the
exact submodule commit it builds against, so checking out any extension commit
also tells you which Java source goes with it.

Inside `tlaplus/`, `origin` is our fork and `upstream` is `tlaplus/tlaplus`.

## One-time setup

1. **Open in the Dev Container** (`Dev Containers: Reopen in Container`). The
   container includes a **JDK 17**, **Ant**, **TeX Live**, **Node 22**, the
   **GitHub CLI**, **poppler-utils** (PDF to PNG/text), **ImageMagick**,
   **shellcheck**, and **Claude Code**, plus the recommended VS Code extensions
   (Java pack, LaTeX Workshop, Claude Code). On create it marks only the
   mounted workspace as a Git safe directory, then runs
   `npm install && npm run tlatex:setup`; this avoids Git's dubious-ownership
   error without disabling that protection for other repositories. This is the
   reproducible environment, so every teammate and every agent session gets the
   same toolchain. The
   host's `~/.claude` is not mounted (that setup broke on Windows and fresh
   machines), so sign in to Claude Code once inside the container.

2. **Verify prerequisites and set up the submodule:**

   ```sh
   npm run tlatex:doctor   # confirms JDK/Ant/git are present
   npm run tlatex:setup    # inits ./tlaplus at the pinned commit, on branch tlatex-overhaul
   ```

   `setup` is safe to re-run. It also configures the shallow clone so it can
   fetch/push `tlatex-overhaul` and fetch `upstream/master`, and it installs the
   guard hooks described under [Guard hooks](#guard-hooks).

3. **Check where you stand** at any time:

   ```sh
   npm run tlatex:status   # branch/commit of both repos, pushed?, dev jar installed?
   ```

## Inner loop

Edit Java under `tlaplus/tlatools/org.lamport.tlatools/src/tla2tex/`, then:

| Goal | Command |
| --- | --- |
| Fast unit-test feedback | `npm run tlatex:test` |
| Rebuild jar + swap into the extension | `npm run tlatex:dev` |
| Just rebuild the jar | `npm run tlatex:build` |
| Just copy the built jar into `./tools` | `npm run tlatex:install` |
| Typeset spec(s) from the CLI (no VS Code); fails on LaTeX errors | `bash scripts/tlatex-dev.sh typeset path/to/Spec.tla [...]` |
| Look at the result: render a PDF page to PNG (`all` for every page) | `bash scripts/tlatex-dev.sh render path/to/Spec.tla [page\|all] [dpi]` |
| Visual regression: pixel-compare two PDFs page by page | `bash scripts/tlatex-dev.sh pdfdiff before.pdf after.pdf` |
| Release jar vs built jar: `.tex` must be identical for the specs in `tests/tlatex-regress.txt` | `npm run tlatex:regress` (or `bash scripts/tlatex-dev.sh regress 20` for the first 20) |
| Regenerate the golden `.tex` files after an *intended* output change | `npm run tlatex:golden` |
| Full verification before pushing (what CI runs) | `npm run tlatex:check` |
| Restore the released jar | `npm run tlatex:restore` |

The same commands are available as VS Code tasks (`Tasks: Run Task` →
`tlatex: …`); `tlatex: test` is the default test task.

### Debugging the typesetter

The launch configuration **Debug tla2tex.TLA on current .tla file** runs
`tla2tex.TLA` under the Java debugger against the `.tla` file in the active
editor, with the same flags the extension uses. It needs the Java extension
pack (recommended in the container) and a prior `npm run tlatex:build` so the
language server has compiled classes.

### End-to-end check inside the extension

1. Select the **Extension** launch configuration and press **F5**. Its prelaunch
  task rebuilds and installs the local jar, then compiles the extension.
2. The Extension Development Host opens `tlatex_examples/`. That folder sets
  `tlaplus.pdf.styleFile` to `QueensPluscalStyle.sty`; the launch configuration
  also puts the source-tree `tlatex.sty` on `TEXINPUTS`, matching the CLI helper.
3. Open `QueensPluscalStyle.tla` and run **TLA+: Export module to PDF** (or
  **… to LaTeX**). The host runs your freshly built `tla2tex.TLA`.
4. After further Java changes, restart with **F5** to rebuild and reinstall.
  Alternatively, run `npm run tlatex:dev` and reload the host
  (`Developer: Reload Window`).

> `npm run tlatex:dev` overwrites `tools/tla2tools.jar` with your local build.
> Run `npm run tlatex:restore` to get the released jar back.

## Tests

The `tlatex:test` target runs, by default, the JUnit tests matching `tla2tex/*`:

```sh
npm run tlatex:test                 # all tla2tex tests
bash scripts/tlatex-dev.sh test "tla2tex/TokenizeSpecTest*"
```

Tests live in the fork under `tlatools/org.lamport.tlatools/test/tla2tex/`
(upstream has none there); their input specs and golden files live in
`tlatools/org.lamport.tlatools/test-model/tla2tex/`. They are compiled with
`ant … compile compile-test` (note: `-Werror`) and run through the `test-set`
Ant target, one JVM per test class, like the upstream `tlc2`/`tla2sany` suites.

| Class | What it covers |
| --- | --- |
| `TLA2TexTestSupport` | Helpers: `resetStatics()`, `tokenize()`, `analyze()`, `latexWithoutAlignment()`, `runCli()`, `runCliWithJvmArgs()` |
| `TokenizeSpecTest` | Token shapes the overhaul depends on (keywords vs identifiers, `WF_` split and `foo.WF_foo`, primes, parens) |
| `CommentFormattingTest` | English prose vs TLA tokens in comments; isolation between specs |
| `DirectivesTest` | The `@tlatex:` notation: parsing, warnings with line numbers, removal of directive lines, `-directives` file, declarations in a `-style` template and their precedence |
| `SymbolSubstitutionTest` | `symbol`/`preset` directives in the spec and in comments |
| `MacroSpansTest` | `macro` directives: SANY-located arguments, nesting, definitions, and every reason an application is typeset as usual |
| `CommandLineTest` | `-help`/`-info` return, output extension from `-latexCommand`, argument lists for external programs |
| `GoldenLaTeXTest` | For each `test-model/tla2tex/NAME.tla`, the LaTeX body must equal `NAME.golden.tex` |
| `TypesetWithLaTeXTest` | Runs the real CLI with `pdflatex`: every test spec, spacing after macros, LaTeX-error exit code, UTF-8, spaces in names; skipped if `pdflatex` is absent |

### Writing a test

TLATeX keeps all state in static fields and normally runs once per JVM, so:

- Call `TLA2TexTestSupport.resetStatics()` in `@Before`. It restores every
  `Parameters` option to its default and resets the tokenizer tables, the
  comment tokenizer's quote state and the active directive table
  (`TokenizeSpec.reset()`, `TokenizeComment.reset()`, `Directives.reset()`),
  which otherwise leak from one spec to the next.
- Use `latexWithoutAlignment(specText, dir)` for output tests. It runs the
  whole pipeline except the two LaTeX runs, so every alignment space is zero
  and no TeX installation is needed. `documentBody()` strips the inlined
  `tlatex.sty` preamble.
- Put new input specs in `test-model/tla2tex/`; `GoldenLaTeXTest` picks them
  up automatically. Generate the golden with `npm run tlatex:golden`, read the
  diff, and commit both files.
- Only tests that genuinely need LaTeX should run it; guard them with
  `Assume.assumeTrue(TLA2TexTestSupport.isOnPath("pdflatex"))`.

### Golden files

A golden file is a snapshot of current behaviour, so a diff in one is either
a regression or an intended change. For an intended change run
`npm run tlatex:golden`, review `git -C tlaplus diff` on the `.golden.tex`
files, and commit them with the Java change.

### Release-vs-built regression

`npm run tlatex:regress` typesets every spec listed in
[tests/tlatex-regress.txt](../tests/tlatex-regress.txt) (210 upstream
`test-model` specs, then the 26 real-world modules under
[tests/fixtures/tlatex/examples/](../tests/fixtures/tlatex/examples/)) twice,
with the committed release `tools/tla2tools.jar` and with the freshly built
jar, and requires the generated `.tex` to be byte-identical. A bare name in
the list is a `test-model` file; a name with a slash is a path from the
repository root. The overhaul's features are opt-in, so a spec that uses none
of them must typeset exactly as before. It needs `pdflatex` and takes a few
minutes; `bash scripts/tlatex-dev.sh regress 20` runs only the first 20 specs.

## Sample specs for operator parsing

Ready-made specs for the operator-to-TeX-macro work live in
[tests/fixtures/tlatex/](../tests/fixtures/tlatex/): Greek-letter substitution,
operator-application argument capture, nested/multi-line argument boundaries,
and the full range of operator fixities, plus copies of the first three that
use the phase 1 `@tlatex:` directives (`*Preset.tla`, `*Directives.tla`). All
parse cleanly with SANY. `ShowcaseStyle.tla` has no directives; its sibling
`ShowcaseStyle.sty` style template declares the operators, and any fixture
with a `.sty` of the same name is typeset with `-style` (the dev script puts
the stock `tlatex.sty` on `TEXINPUTS` for it). Typeset one with:

```sh
bash scripts/tlatex-dev.sh typeset tests/fixtures/tlatex/MacroOperators.tla
```

Real-world specs from [tlaplus/examples](https://github.com/tlaplus/examples)
live in [tests/fixtures/tlatex/examples/](../tests/fixtures/tlatex/examples/):
Paxos, Paxos Commit, Bakery and BinarySearch with their TLAPS proofs, PlusCal
in both syntaxes, Lamport's TLA+ grammar, the book's write-through cache, and
specs that use `delta` or `Sigma` as identifiers. Its `README.txt` records the
upstream commit and what each spec exercises. `tlatex:check` typesets them
all, and they are in the regression list.

## Inspecting typeset output

Typesetting produces a PDF, which neither a diff nor an agent can read
directly. Two commands turn it into something inspectable:

- `bash scripts/tlatex-dev.sh render Spec.tla [page|all] [dpi]` writes
  `Spec-p<N>.png` next to the PDF (gitignored under the fixtures). Open the
  PNG in the editor, or let an agent read it. 110 dpi is enough to judge
  layout and symbols; use 200 or more to check fine spacing.
- `bash scripts/tlatex-dev.sh pdfdiff before.pdf after.pdf` renders both page
  by page and counts differing pixels with ImageMagick. Pages that differ get a
  highlight image (red marks the changed pixels) in a kept temp directory, and
  the command exits non-zero. Typical use: typeset a spec with the release jar
  (`tools/tla2tools.jar`, or `git show HEAD:tools/tla2tools.jar`) and with the
  built jar, then compare the two PDFs.

`pdftotext Spec.pdf -` is handy for a quick textual look, and
`pdfinfo Spec.pdf` for page counts.

The GitHub CLI is authenticated per user (`gh auth login`); with it,
`gh run list --workflow tlatex.yml` and `gh run watch` follow the CI job that
mirrors `npm run tlatex:check`.

## Guard hooks

`npm run tlatex:setup` points `core.hooksPath` at [.githooks/](../.githooks/)
in both repos. The hooks only run on commit and enforce the mistakes that are
easiest to make in a two-repo setup:

| Repo | Blocks |
| --- | --- |
| extension | committing `tools/tla2tools.jar` (set `ALLOW_JAR_COMMIT=1` for a real release jar) |
| extension | bumping the `tlaplus` pointer to a commit that is not on `origin/tlatex-overhaul` |
| `tlaplus/` | committing Eclipse `.project` / `.classpath` / `.settings` files |
| `tlaplus/` | committing from a detached HEAD |

Bypass a single commit with `git commit --no-verify`.

## CI

[.github/workflows/tlatex.yml](../.github/workflows/tlatex.yml) runs on every
PR and push that touches the submodule pointer, the dev script, the fixtures,
or the regression list. It checks out the submodule, builds the jar with JDK
17, runs the `test/tla2tex/*` JUnit tests, typesets every fixture (failing on
a non-zero `tla2tex` exit or any LaTeX error in the `.log`), runs the
release-vs-built regression, and uploads the jar and the typeset output as
artifacts. Because the checkout uses `submodules: true`,
a pointer to an unpushed fork commit fails the job. Run `npm run tlatex:check`
locally to get the same result before pushing. The pre-existing `CI` and
`Release` workflows are untouched; they test the extension against the
official released jar.

## Committing Java changes (two steps)

A submodule is its own repo. Commit the Java change in the fork, then commit the
updated submodule pointer in this repo:

```sh
# 1. In the fork
cd tlaplus
git add -A && git commit -m "tla2tex: ..."
git push origin tlatex-overhaul

# 2. In the extension repo: record the new submodule commit
cd ..
git add tlaplus
git commit -m "Bump tlaplus submodule: ..."
git push
```

Always **push the fork first**. If you push the extension repo while it points at
a commit that only exists on your machine, teammates' `git submodule update`
fails.

To pick up a teammate's work, run `git pull` then `npm run tlatex:setup` (or
`git submodule update`). To move to the fork's latest `tlatex-overhaul`, even
if it's ahead of the pinned commit, run `git -C tlaplus pull` and commit the
bump as in step 2.

> `git submodule update` checks out the pinned commit as a detached HEAD. Run
> `npm run tlatex:setup` afterwards (or `git -C tlaplus switch tlatex-overhaul`)
> before you commit inside `tlaplus/`.

## Java IDE support (Extension Pack for Java)

Upstream commits Eclipse `.project`/`.settings` files. By default the Java
language server imports them through Maven and rewrites them, which dirties the
submodule. [.vscode/settings.json](../.vscode/settings.json) prevents this: it
disables Maven import, so `org.lamport.tlatools` is imported from its own
`.classpath`, and it excludes the Toolbox and other projects.

It also sets `java.autobuild.enabled` to `false`. The upstream `.classpath`
sends compiler output to `class/`, the same directory the Ant build uses, and
it does not list JUnit. With auto-build on, the language server compiles the
test sources into `class/` without JUnit resolved, and those broken copies
shadow Ant's `test-class` output (symptoms: `@RunWith` ignored,
`NoClassDefFoundError` for JUnit classes). Build with `npm run tlatex:build`
instead; use **Java: Force Java Compilation** only when you need the IDE's own
compile. The Ant `test-set` classpath in the fork also lists `test-class`
before `class` as a second line of defence.

The dev script never calls the Ant `info` target: it depends on a jgit
build-number task that walks the full commit history and fails on the shallow
submodule clone. The script passes the `git.*` manifest properties from plain
git instead.

`npm run tlatex:setup` also adds a per-clone entry to the submodule's
`.git/info/exclude` for the encoding prefs file the language server drops into
the sibling `org.lamport.tlatools.*` projects, so those never show up in
`git status`. Nothing is pushed to the fork for this.

If the submodule shows modified `.project` files or new `.settings/*.prefs`
anyway, they are generated, so discard them and reset the language server:

```sh
git -C tlaplus checkout -- . && git -C tlaplus clean -n   # review, then clean -f
```

Then run **Java: Clean Java Language Server Workspace** in VS Code.

## Syncing with upstream tlaplus

```sh
cd tlaplus
git fetch --depth 50 upstream master   # deepen as needed for the merge base
git merge upstream/master              # or: git rebase upstream/master
git push origin tlatex-overhaul
cd .. && git add tlaplus && git commit -m "Sync tlaplus with upstream"
```

The submodule is shallow (`--depth 1`) to keep clones fast. If a merge/rebase
complains about missing history, run `git -C tlaplus fetch --unshallow origin`.

## How it stays reproducible

- The toolchain (JDK, Ant, LaTeX) is baked into the Dev Container image.
- The exact Java source commit is pinned by the `tlaplus` submodule in this
  repo's history.
- Every action is a single `npm run tlatex:*` command. The submodule is excluded
  from the packaged `.vsix` (see [.vscodeignore](../.vscodeignore)).

A teammate reproduces the whole environment with:

```sh
git clone --recurse-submodules --shallow-submodules https://github.com/tdcinaz/vscode-tlaplus.git
# Reopen in Dev Container: runs npm install && npm run tlatex:setup for you
npm run tlatex:check
```

## Second repo: ReconTEXTualization

The TLATeX source, the sample specs, these docs, the helper scripts, the SanDisk LaTeX report, and the
shared deliverables are also tracked by the
private repo
[`chris-ortiz-sndk/ReconTEXTualization`](https://github.com/chris-ortiz-sndk/ReconTEXTualization),
in place and with the same paths:

- `tlaplus/tlatools/org.lamport.tlatools/src/tla2tex/`
- `tests/fixtures/tlatex/`
- `docs/`
- `scripts/`
- `deliverables/`
- `SanDiskLaTeX/`

[scripts/recon.sh](../scripts/recon.sh) keeps a second git dir in
`.git/recon.git` that uses this workspace as its work tree. Neither repo
sees the other. Sparse checkout limits it to those folders, so files that
repo has elsewhere (its `README.md`) never overwrite this workspace's files.
Ignore rules come from the usual `.gitignore` files, so typeset output and build
products stay untracked.

```sh
npm run recon -- init        # once per clone (idempotent); needs read access to the repo
git recon status             # any git command, run against the second repo
git recon add -A && git recon commit -m "..." && git recon push
git recon pull               # bring in teammates' changes (only the tracked folders are written)
```

Commits to the two repos (three, counting the `tlaplus` fork) are independent.
Commit here as usual, then `git recon add`/`commit`/`push` whenever you want
ReconTEXTualization to catch up. `git recon clean` and `git recon
sparse-checkout` (except `list`) are blocked, because everything outside the
tracked folders counts as ignored in the second repo. To change the tracked
folders, edit `TRACKED_DIRS` in the script and re-run `init`.

VS Code's Source Control panel cannot show ReconTEXTualization: VS Code
identifies a repository by its work-tree folder and runs git there, where it
finds this repo's `.git`. Use **Terminal → Run Task** instead; the `recon:`
tasks in [.vscode/tasks.json](../.vscode/tasks.json) cover status, diff, stage
all, commit (prompts for the message), stage all and commit, push, pull, log,
and init.

## Working with agents

- [CLAUDE.md](../CLAUDE.md) is the agent-facing summary: layout, commands, and
  the rules above. Keep it in sync when this workflow changes; `AGENTS.md` is a
  symlink to it for tools that look for that name.
- Run agent sessions inside the Dev Container so they have the Java toolchain.
- Ask agents to finish with `npm run tlatex:check` and `npm run tlatex:status`;
  the second confirms the fork is pushed before a pointer bump.
- The [PR template](../.github/PULL_REQUEST_TEMPLATE.md) lists the same
  checks for reviewers.
