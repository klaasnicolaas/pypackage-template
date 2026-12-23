# Python package maintenance

Changes under `template/` affect new Copier projects. Roll out changes to existing packages only on request. Keep distribution manual and leave automatic file sync disabled.

## Cross-repository rollouts

1. Read the [maintenance project](https://github.com/users/klaasnicolaas/projects/3) and [issue guide](https://github.com/klaasnicolaas/.github/blob/main/docs/maintenance-issues.md). Select affected active packages from the inventory. Preserve audit cards and reuse existing issues. Preview the manifest with `klaasnicolaas/.github`’s `scripts/maintenance.py` before applying it.
2. Track the rollout in one epic in `klaasnicolaas/.github`. Link a sub-issue in each affected repository, including this template. Use the existing pilot and batch conventions. Keep private project details out of public issues.
3. Validate a generated package using the [Copier smoke test](.github/workflows/generated-package.yaml). For dev container changes, also build and start the generated container and verify its tools.
4. Compare each default branch with the reviewed template. Preserve local settings and check overlapping dependency PRs. Skip unchanged files and record exceptions in the epic. Pilot on `python-gridnet` when applicable before continuing in batches.
5. Link each PR with `Closes #<local issue>` and apply a valid changelog label. When merging is authorized, respect required reviews and verify checks on the current head. Mark a task Done only after verifying the merged files and successful default-branch checks. Record PRs, merge commits, checks and remaining gaps in the epic.
