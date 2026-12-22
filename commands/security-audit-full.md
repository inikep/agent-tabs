The full audit: security-audit.md with a debug+ASan build. Follow security-audit.md for
the areas, what to look for, keeping the issues private, the CVSS scores and the file
formats, and environment.md for the build and MTR. Where this file differs from either,
it wins; in particular, it replaces the read-only rules of security-audit.md.

Default variables (used unless the caller sets them):
SOURCE_DIR=$PWD                     # git checkout with BRANCH
WORKTREE_DIR=$SOURCE_DIR-$MODEL_ID  # your own git worktree at BRANCH, as in review-full.md
BUILD_DIR=$SOURCE_DIR-$MODEL_ID-deb-gcc16-asan  # your own debug+ASan build dir
REPRO_DIR=$OUTPUT_DIR/repro         # reproducers, their logs and evidence

Where you may write
- $OUTPUT_DIR, $WORKTREE_DIR, $BUILD_DIR and the shadows of $BUILD_DIR below; nothing
  else, and no temporary files in /tmp. If $OUTPUT_DIR has files from an earlier run,
  move them to $OUTPUT_DIR/old-<YYYYMMDD-HHMMSS>/ first, as security-audit.md says.
- $WORKTREE_DIR is at BRANCH's SHA, detached:
  - if it doesn't exist, create it:
    `git -C $SOURCE_DIR worktree add --detach $WORKTREE_DIR BRANCH`
  - if it exists, check that it is a worktree of $SOURCE_DIR's repository
    (`git -C $SOURCE_DIR worktree list`), then `git -C $WORKTREE_DIR checkout --detach
    BRANCH`. If it has uncommitted changes, stop and ask before discarding them.
  Don't change the source there: issues are reproduced on the code as it is.
- Stop only processes you started, by PID.

Build
- Start the build in the background right away and read code while it runs. Use the
  cmake command in environment.md with these changes:
  - add `-DWITH_ASAN=ON`
  - leave out the three `-DCMAKE_*_LINKER_FLAGS=-fuse-ld=gold`
  - `-DWITH_ROCKSDB=OFF -DWITH_ROUTER=OFF -DWITH_UNIT_TESTS=OFF`, except for a part
    AUDIT_PATH is in or that you need for a test
- The build takes about 25 GB; if the disk has less than 60 GB free, stop and say so.
- Check that $WORKTREE_DIR is at BRANCH's SHA before building and after testing.
- If the build fails, fix the flags, not the source. If you can't get it to work, do the
  audit by reading, and say so at the top of $SUMMARY_FILE.

Running tests
- Always pass `--sanitize`, which turns on the sanitizer options and leak checks:

    cd $WORKTREE_DIR/mysql-test && MTR_BINDIR=$BUILD_DIR perl ./mysql-test-run.pl \
      --sanitize --vardir=$BUILD_DIR/mysql-test/var --parallel=16 --force --retry=0 \
      --mysqld=--innodb_use_native_aio=0 --suite=<suite>

- Run the existing suites for AUDIT_PATH first. A sanitizer report there is a lead, and
  a clean run shows that the build works.
- Put your own tests in an out-of-tree suite, $REPRO_DIR/<suite>/ with `t/` and `r/`, and
  pass its absolute path to `--suite`. If you build on an existing suite's includes, copy
  or link its `inc/` and `t/suite.opt` too: its options may matter (without
  strategy=SYNCHRONOUS, for example, audit_log_filter buffers what a test wants to read).
- With `--record`, a test without a result file passes: read what it wrote to `r/`. After
  a crash, the next test on that worker may fail too: read the first failure of each
  worker, and rerun the others alone.
- mysqltest can't send NUL bytes, typed query attributes or malformed packets: write a
  small client for those, and keep its source in $REPRO_DIR.
- Two MTR runs must not share a build dir. To test several areas at once, give each its
  own shadow, S=$BUILD_DIR-shadow<N>:

    mkdir -p $S/mysql-test
    cp -al $BUILD_DIR/runtime_output_directory $BUILD_DIR/plugin_output_directory $S/
    for f in $BUILD_DIR/* $BUILD_DIR/mysql-test/*; do
      case ${f#$BUILD_DIR/} in
        mysql-test|*_output_directory|mysql-test/var*) ;;
        *) ln -s $f $S/${f#$BUILD_DIR/} ;;
      esac
    done
    for d in archive library; do ln -s $BUILD_DIR/${d}_output_directory $S/; done

  and run with `MTR_BINDIR=$S --vardir=$S/mysql-test/var`. Its binaries are hard links:
  never write over one. All MTR runs and builds together use at most 32 jobs. Delete the
  shadows at the end, and keep $BUILD_DIR.

Subagents
- Give each area's subagent its own shadow and its own directory, $REPRO_DIR/area<N>,
  where it writes its tests, logs and evidence. Write the rules they share (from this
  file, environment.md and security-audit.md) to $REPRO_DIR/BRIEF.md and point each to
  it. They return their issues to you, and you write the issue files.

Audit by reading and running
- Read every file of an area in full, as in security-audit.md. Tests come in addition to
  that, not instead of it.
- For each area, write tests that go where the reading leads: malformed, oversized,
  empty, NULL and deeply nested input; fuzzers for parsers and file readers; several
  sessions at once for shared state, with reload, rotation, INSTALL, UNINSTALL and
  shutdown among them; failing writes, full disks and missing files. Limit each fuzzer
  or stress run to about 10 minutes.
- Attack as the least privileged account that can do it, never as root, and state its
  grants.

Reproduce every issue
- Write the smallest test that shows it, and a control that doesn't trigger it (the same
  test with valid input, or with the privilege the check should need). A test that shows
  the defect on our own test server is enough; don't develop it into a weaponized exploit.
- A sleep, DBUG keyword or DEBUG_SYNC may widen a race, but the issue must be reachable
  without it. Say when you used one.
- This is a debug build. When what you see is an assert, say what a release build does
  there, from the code: an assert that hides no harm in a release build isn't a
  security issue.
- Save the decisive output (sanitizer report, stack, result lines) in $REPRO_DIR.
- Report an issue you can't reproduce only if the code still shows it, as `code-read` or
  `suspected`, and say what you tried.
- When all areas are done, check each issue again before you write its file: run its
  reproducer once more on its own, open the lines it cites at BRANCH, and look for a
  reason it is wrong. Drop or downgrade what doesn't hold, and list what you dropped in
  $SUMMARY_FILE.

Changes to the issue files
- `verification` is `reproduced | code-read | suspected`; `reproduced` means you saw it
  on the ASan build.
- Under `## Evidence`, add the command, the decisive output lines and the path of the
  reproducer, after the quoted code.
- After `## Evidence`, add:

## Shown and inferred
<what the run showed; what you only infer, e.g. for a release build; what you didn't test>

- Score `cvss` and `cvss_oracle` on what was shown. A crash seen only under ASan counts
  as the skill says; name it as such.

Changes to $SUMMARY_FILE
- Add to the front matter:

built: <build dir, type and the SHA it was built from, or "no", and why>
tests_run: <existing suites with pass/fail counts; your own tests and fuzzers>
reproduced: <count of the issues reproduced, out of all>

- After `## Issues`, add:

## Dropped
- <title>: <why it didn't hold; or "none">

- Write it last, once the tests have ended and the shadows are deleted.
