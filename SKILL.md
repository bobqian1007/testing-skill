---
name: testing-skill
description: Plan and run deterministic tests for an OpenSpec change. Derive new and impacted regression cases, map them to test data, APIs, and tools, and report execution evidence.
---

# Verify deterministic behavior

## Operations

- `check --change <id>` resolves the change through [Verification](../verification-skill/SKILL.md) and uses its read-only readiness checks for Testing. Report the target, available prerequisites, approval status when applicable, and blockers, then finish.
- `run --change <id>` is the default for a testing request. Use the change and scope passed by Verification, or use its change resolution and initialization when invoked directly. Continue through the applicable stages below without separate invocations. Before executing, apply Verification's current readiness and approval checks even on a direct call. If execution is outside scope or blocked, preserve the completed preparation and report the pending work or blocker.

Write run artifacts under the selected change's `testing/` directory.

## Test cases

As soon as the PRD is available, read it and its acceptance criteria. Use the OpenSpec proposal and specs as the requirements source when the change has no standalone PRD. Review impacted interfaces and prior cases using [Verification's material lookup](../verification-skill/SKILL.md#find-verification-materials). Use the selected sources again when preparing fixtures, choosing the test target, and selecting tools. Identify affected regressions even when their expected behavior stays the same.

In `test-cases.md`, record each case's stable ID, new or regression coverage, requirement or previous-case reference, preconditions, scenario steps, and expected observable outcome. Link the source and ID of reused cases. Record any coverage gaps and their cause. Save the change's cases in version control and follow the documented component storage workflow for any shared library.

## Test data and execution

Once the requirements and the technical design are ready, write `test-datas.md`. Use the schema's technical design artifact. In this workspace, that can be `tech-design.md`, or `design.md` when it is the technical design. Map each case ID to its fixture or input and data source, setup and cleanup, target service or build, runner or tool, exact command or API method and path, and assertion. Use the repository's existing test tooling and fixtures when they cover the case. Reference protected fixtures and credential configuration through their runbooks.

Run the cases against the confirmed test target when execution is in scope and prerequisites are ready. Record the failing or blocked cases as well as successful ones.

## Test report

In `test-report.md`, record the run date, tested revision or build, environment, tool, and the actual steps or commands executed. For each case, report the expected result, actual result, status, and evidence or blocker. Cite accessible logs or CI run IDs and record any skipped cases. Keep prior run evidence identifiable when rerunning.

Use `Pass` when all required cases pass for the current revision, `Fail` when a required assertion fails, and `Blocked` when a missing prerequisite or incomplete result prevents a verdict. Use `Pending` while preparing an unexecuted run. Artifact generation alone leaves execution pending.
