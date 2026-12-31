# Release verification report

- **Repository:** `Code-Manager-Factory-Apps/freefall-msi-root-cause-is-wix-max-path` (target; no `.git` remote configured in `site/`)
- **Commit SHA:** not pushed; no remote push possible from this unauthenticated sandbox
- **Workflow file:** `.github/workflows/build-signed-msi.yml` (22,509 bytes, SHA-256 `2e5d2ccf13fd734d16912a0c0e59185a3d9d2b6bcc8d8b0c119ee485fda3918a` — verified byte-for-byte identical via `cmp -s` to the attached workflow `ff-workflow-good.yml` / `inputs/ff_workflow_good_5c1hwosxlr.yml`, including `C:\ff` short-path checkout and `publish-build-failure-log` diag job)
- **Run ID / conclusion:** none / not verified
- **Release `v0.6.0-signed`:** not verified; no asset names or sizes can be claimed
- **Blocker:** `site/` has no configured git repository/remote, and `gh auth status` reported: “You are not logged into any GitHub hosts. To log in, run: gh auth login”. No push, workflow dispatch, `diag` log check, or remote release verification was possible from this environment.

## Local verification

Wrapper checks passed: `$wixVersionPin = "5.0.2"`, `WixToolset.UI.wixext/$wixVersionPin`, and `-d LicenseRtf=$licenseRtf` are present in `scripts/build-and-sign-msi.ps1`. Symlink count: 0.

Commands and results on `site/`:

- `python3 scripts/validate_inputs.py --root .` — exit 0; PASS (11 required files, 13 pinned workflow actions in `.github/workflows/build-signed-msi.yml`, 0 symlinks).
- `python3 scripts/check_secret_hygiene.py --root .` — exit 0; PASS (31 files scanned, 0 findings).
- `python3 scripts/acceptance_gate.py --root . --pre-release` — exit 0; PASS.
- `python3 scripts/acceptance_gate.py --root . --strict` — exit 1; local controls (`release_tooling`, `validate_inputs`, `secret_hygiene`, `repository_symlinks`, `workflow_present`) passed; remote release MSI URL, release hash, Authenticode, content diff, three malware scan records, and three post-release reviews remain unverified until the workflow runs on GitHub Actions.

No remote commit, run, diag failure line, or release assets were available to verify.
