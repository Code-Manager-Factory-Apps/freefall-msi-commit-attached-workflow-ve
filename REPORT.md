# Release verification report

- **Repository:** `Code-Manager-Factory-Apps/freefall-msi-root-cause-is-wix-max-path` (target; no remote configured)
- **Commit SHA:** not pushed; local base SHA was `0f071bf4995951a7f82d7f562e6808b931e8682e`
- **Workflow SHA-256:** `2e5d2ccf13fd734d16912a0c0e59185a3d9d2b6bcc8d8b0c119ee485fda3918a` (matches attached workflow byte-for-byte)
- **Run ID / conclusion:** none / not verified
- **Release `v0.6.0-signed`:** not verified; no asset names or sizes can be claimed
- **Blocker:** `git remote -v` returned no configured remotes. `gh auth status` reported: “You are not logged into any GitHub hosts. To log in, run: gh auth login”. No push or remote workflow check was possible.

## Local verification

Base checkout: `0f071bf4995951a7f82d7f562e6808b931e8682e`. Wrapper checks passed: `$wixVersionPin = "5.0.2"`, `WixToolset.UI.wixext/$wixVersionPin`, and `-d LicenseRtf=$licenseRtf` are present. Symlink count: 0.

Commands and results:

- `python3 scripts/validate_inputs.py --root .` — exit 0; PASS (11 required files, 13 pinned workflow actions, 0 symlinks).
- `python3 scripts/check_secret_hygiene.py --root .` — exit 0; PASS (33 files scanned, 0 findings).
- `python3 scripts/acceptance_gate.py --root . --pre-release` — exit 0; PASS.
- `python3 scripts/acceptance_gate.py --root . --strict` — exit 1; release MSI URL, release hash, Authenticode, content diff, three malware scan records, and three release reviews did not pass. The local workflow and input, secret hygiene, and symlink controls passed.

No remote commit, run, diag failure line, or release assets were available to verify.
