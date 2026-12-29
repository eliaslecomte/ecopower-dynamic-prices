---
name: apply-guidelines
description: Check completed Ecopower Dynamic Prices changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] Price formulas match `README.md` and the docstrings in
      `calculations.py`. VAT is a percentage (`6`), not a multiplier (`1.06`).
- [ ] Both source formats, EPEX Spot and Energi Data Service, still parse,
      including when tomorrow has no prices yet.
- [ ] Entity unique IDs and the sensor attributes used by the README chart
      examples stay the same.
- [ ] `strings.json` and `translations/en.json` describe the same fields in
      the same way.
- [ ] Price sensors with the monetary device class have no measurement state
      class; Home Assistant rejects that combination.
- [ ] Manifest keys are sorted the way hassfest requires, and `version` is
      unchanged unless a release was requested.

## Checks

Confirm that the checks relevant to the change passed: the HACS and hassfest
workflows on the pull request. GitHub pauses the scheduled hassfest workflow
after inactivity, so confirm that it ran. There are no tests, so say which
calculations or screens you checked by hand.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.
