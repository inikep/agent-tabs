Required variables (the caller must set these):
MODEL_ID=<Model-X.Y-level>          # your own model, version and reasoning level, e.g. Opus-5.5-high
OUTPUT_BRANCH_PREFIX=<name>         # what the new branches' names start with, e.g. PS-11299-trunk; not a branch itself
BASE_BRANCH=<branch>                # the existing branch to fork, e.g. percona/trunk
PLAN_FILE=<plan file>               # what to implement, e.g. /work/LLM-plans/PS-11299-port-vector-to-26.07/plan5-Opus-5.5-high.md
OUTPUT_FILE=<summary path>          # e.g. /work/LLM-implementations/PS-11299-trunk/implement-$MODEL_ID.md

Default variables (used unless the caller sets them):
BRANCH=$OUTPUT_BRANCH_PREFIX-$MODEL_ID  # your own branch with the implementation, forked from BASE_BRANCH
SOURCE_DIR=$PWD                     # git checkout with BASE_BRANCH and the models' branches
PROMPT_DIR=<the directory of this file>  # where implement.md and environment.md are
WORKTREE_DIR=$SOURCE_DIR-$MODEL_ID  # your own git worktree
BUILD_DIR=$SOURCE_DIR-$MODEL_ID-deb-gcc16-rocks  # your own build dir

If a required variable is missing, stop and ask for it.

Fork BASE_BRANCH to create BRANCH and implement PLAN_FILE there. Other models implement
the same plan at the same time, each in its own worktree and branch, and the branches
will be compared using your summaries, so keep to your own worktree, branch and build
dir, and make the summary accurate.

Environment rules: those in $PROMPT_DIR/environment.md, and
- Work only in your own git worktree $WORKTREE_DIR, on your own new branch BRANCH,
  forked from BASE_BRANCH:
  - if BASE_BRANCH doesn't exist (`git -C $SOURCE_DIR rev-parse --verify BASE_BRANCH`),
    stop and ask; don't create it or pick another base.
  - if BRANCH already exists (`git -C $SOURCE_DIR rev-parse --verify BRANCH`),
    stop and ask; it may hold an earlier run's work.
  - if $WORKTREE_DIR doesn't exist, create it:
    `git -C $SOURCE_DIR worktree add --no-track -b BRANCH $WORKTREE_DIR BASE_BRANCH`
  - if it exists, check that it is a worktree of $SOURCE_DIR's repository
    (`git -C $SOURCE_DIR worktree list`) and has no uncommitted changes (stop and
    ask if it has), then switch it, leaving the branch it was on as it is:
    `git -C $WORKTREE_DIR checkout --no-track -b BRANCH BASE_BRANCH`
  Make all source changes there, on BRANCH. Never change BASE_BRANCH or other
  models' branches.
- Build in $BUILD_DIR as environment.md says. An existing $BUILD_DIR is reused:
  ninja rebuilds what changed.

Implementation rules
- Read PLAN_FILE fully before changing anything, and follow it. Where it is wrong,
  unclear or doesn't match the code, make the smallest sensible change and record
  it under `deviations:` in the summary; stop and ask only if you can't go on.
- Commit in the steps PLAN_FILE describes (or in logical steps if it gives none), each
  commit building and passing its tests. Write commit messages in the style of
  BASE_BRANCH's history, and end each with the trailer
  `Implemented by <Model> <X.Y> <reasoning level>` (MODEL_ID with spaces, e.g.
  `Implemented by Opus 5.5 high`).
- Add or update the tests PLAN_FILE asks for, and tests for every behaviour you add or
  fix. Run them and the existing tests of the code you changed.
- Leave no uncommitted changes. Before finishing, check that $BUILD_DIR is built from
  BRANCH's HEAD (`git -C $WORKTREE_DIR rev-parse HEAD`) and that the tests pass there.

Summary (write it to $OUTPUT_FILE, creating its directory if needed, and print it as your
final answer; keep the field names exactly). Write each result file once, when it is
complete: write `<file>.tmp` next to it, then `mv` it to its name. Don't change it after
that, as the next step may read it as soon as it is there.

---
model: <MODEL_ID>
branch: <BRANCH> @ <full SHA>
base: <BASE_BRANCH> @ <full SHA BRANCH was forked from>
plan: <PLAN_FILE>
started: <YYYY-MM-DD HH:MM:SS TZ, when you received the prompt>
finished: <YYYY-MM-DD HH:MM:SS TZ, when you wrote the summary>
duration: <finished minus started, in hours and minutes, e.g. 1h05m>
status: done | partial | blocked
built: <build dir, type and the SHA it was built from, or "no">
tests_run: <exact MTR/gunit commands and pass/fail counts, or "none">
---

## Commits
- <short SHA> <subject>: <what it does, which PLAN_FILE step>

## Deviations
- <where you departed from PLAN_FILE, and why; or "none">

## Not done
- <anything in PLAN_FILE that is not implemented or not tested, and why; or "none">
