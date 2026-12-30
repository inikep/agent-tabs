Required variables (the caller must set these):
MODEL_ID=<Model-X.Y-level>          # your own model, version and reasoning level, e.g. Opus-5.5-high
AUDIT_PATH=<directory or file>      # code to audit, relative to the repository, e.g. components/audit_log_filter
BRANCH=<branch or commit>           # e.g. PS-11934-8.4-30c
OUTPUT_DIR=<directory>              # one file per issue goes here, e.g. /work/LLM-reviews/audit_log_filter-$MODEL_ID
SUMMARY_FILE=<path>                 # list of the issues, written last, e.g. $OUTPUT_DIR/summary.md

Default variables (used unless the caller sets them):
SOURCE_DIR=$PWD                     # git checkout with BRANCH
CVSS_SKILL_DIR=~/.claude/skills/oracle-cvss-scoring  # the oracle-cvss-scoring skill

If a required variable is missing, or AUDIT_PATH doesn't exist at BRANCH, stop and
say so.

This is a defensive audit of our own product, so that the issues can be fixed. Find
the security issues in AUDIT_PATH at BRANCH by reading the code, score each with
CVSS v3.1, and write each to its own file in $OUTPUT_DIR. Audit all the code there,
not only recent changes. Other models audit the same code at the same time: don't
read their directories.

The audit is read-only:
- Read with `git -C $SOURCE_DIR` only: `ls-tree -r BRANCH -- AUDIT_PATH`,
  `show BRANCH:path`, `grep BRANCH`, `log`, `blame`. Don't check out, create a
  worktree, fetch, build, or run tests or the server, and don't change anything in
  $SOURCE_DIR (another branch may be checked out there, and other agents use it).
- Write only in $OUTPUT_DIR (create it if needed). If it already has files from an
  earlier run, first move them, unread, to $OUTPUT_DIR/old-<YYYYMMDD-HHMMSS>/.
- Write each result file once, the issue files and $SUMMARY_FILE, when it is complete:
  write `<file>.tmp` next to it, then `mv` it to its name. Don't change it after that, as
  it may be read as soon as it is there. So finish checking, merging and numbering the
  issues before you write the first one.
- Record the start time with `date '+%F %T %Z'` before anything else, and run it
  again just before writing $SUMMARY_FILE.

The issues are unreported vulnerabilities: keep them in $OUTPUT_DIR. Don't search the
web for them, and don't post them to Jira, GitHub, Slack or any other service.

Split the code into areas
- List the files with their line counts first (`git -C $SOURCE_DIR grep -c '' BRANCH --
  AUDIT_PATH`), and group them into areas by what they do, not by directory or name
  alone, e.g. for a component: rule parsing and evaluation; log writing and encryption;
  record formatting; startup, variables, functions and tables; log reading. Use 3 to 8
  areas of up to about 5000 lines each, more for a larger path, and a single area below
  about 2000 lines. Every file belongs to exactly one area; tests and generated files
  need none, but say so in $SUMMARY_FILE.
- Audit the areas one by one, reading every file of an area in full before the next.
  If you can start subagents, give each area to its own, in parallel. A subagent
  doesn't see this file, so give it AUDIT_PATH, BRANCH, SOURCE_DIR, its files, what
  the other areas are, and the rules here on read-only work, on keeping the issues
  private and on how to audit. It returns its issues, what it checked and what it
  didn't read, and writes no files.
- Then make one pass over what crosses areas: data one area writes and another reads,
  state and locks they share, the order of startup, reload and shutdown, and a check
  each area expects the other to make.
- Number, score and write the issues yourself, after merging those from different
  areas that have the same root cause.

How to audit
- In each area, list the entry points an attacker can reach: SQL statements,
  functions and variables, network input, files the server reads or writes, and
  callbacks from other parts of the server. Note the privilege each one needs.
- Follow untrusted input from each entry point, into code outside AUDIT_PATH when it
  leads there. Look for memory errors (overflow, over-read, use after free, NULL
  dereference, integer overflow in sizes), missing or wrong privilege checks, races
  and locking errors, unbounded memory, recursion, disk or CPU use, injection into
  SQL, logs or paths, unsafe file handling, exposed secrets or data, misused
  cryptography, ways to bypass or silence a security feature, and errors that are
  ignored or leave it failing open.
- Report an issue only when you can say who triggers it, how, and what they gain.
  Look for a check in the callers, and for a test whose .result shows the case
  handled, before you report it.
- A bug without a security impact isn't an issue here: name it in one line under
  "Not security issues" in $SUMMARY_FILE.
- One issue = one root cause = one file. Don't bundle unrelated problems, and don't
  split one root cause into several files.
- Anchor locations to BRANCH's tree, with repo-relative paths and BRANCH's line
  numbers. Quote the code; don't claim anything ran.

CVSS: give every issue two CVSS v3.1 base scores, for the same facts. Score what the
code you quote allows; put an impact you only infer in the reasons, not in the score.
- cvss: a plain reading of the CVSS v3.1 specification. Score this one first, before
  you read the skill below, so that it is your own.
- cvss_oracle: the way Oracle scores MySQL in its Critical Patch Updates, made with
  the oracle-cvss-scoring skill. Claude can load the skill by name; any other model
  reads $CVSS_SKILL_DIR/SKILL.md (the rules table) and
  $CVSS_SKILL_DIR/scoring_brief.md. Use only their scoring rules: there is no Jira
  ticket to read, comment on or prioritize.
- Compute both with `python3 $CVSS_SKILL_DIR/cvss_tool.py calc <vector>`, not by hand.

Write each issue to $OUTPUT_DIR/S<NN>-<short-slug>.md, e.g.
S01-filter-json-unbounded-recursion.md, numbered across all areas. Format
(Markdown; keep the field names exactly):

---
id: <MODEL_ID>-S<NN>
title: <one line, at most 80 chars, states the defect, not the fix>
branch: <BRANCH> @ <full SHA>
area: <area name, as in $SUMMARY_FILE, or "cross-area">
location: <path>:<line>[-<line>] (<function>)
cwe: <CWE-id and name>
cvss: <vector> <score> (<rating>)
cvss_oracle: <vector> <score> (<rating>)
verification: code-read | suspected
---

## Problem
<2-5 sentences: the root cause in code terms>

## Attack
<who the attacker is, the privilege and configuration needed, the steps or input that
reach the code, and the result; enough to write a regression test, not a weaponized
exploit>

## Evidence
<the quoted code lines with path:line, from the entry point to the defect>

## CVSS
<one line per metric with its value and reason, then each metric where cvss_oracle
differs and the skill's rule that changes it>

## Fix
<smallest correct change; no patch unless it is under 10 lines>

## Test
<how a test can catch it>

When every issue file is written, write $SUMMARY_FILE, even if there are no issues.
The audit counts as done once it exists, so write it last:

---
model: <MODEL_ID>
branch: <BRANCH> @ <full SHA>
path: <AUDIT_PATH>
started: <YYYY-MM-DD HH:MM:SS TZ>
finished: <YYYY-MM-DD HH:MM:SS TZ>
duration: <finished minus started, e.g. 0h25m>
issues: <count>
---

## Issues
<table: id, title, location, cvss score and rating, cvss_oracle score and rating,
verification, file name; highest cvss first; or "none">

## Areas
<table: area, its files, lines, lines read, issue ids; a last row for the cross-area pass>

## Checked and correct
- <file or area>: <what was checked>

## Not reviewed
- <anything under AUDIT_PATH that was skipped, and why; or "none">

## Not security issues
- <path:line>: <one line; or "none">
