# Changelog

## Unreleased

### Docs

- Added [CONTRIBUTING.md](CONTRIBUTING.md), a step-by-step guide for contributors: setup, running the tests, branches, the required DCO sign-off, pull requests, and security reports. Also added [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), the Contributor Covenant 2.1 used by Dagz-Scaffold. The README Docs table links to both.
- Added [RESPONSIBLE_USE.md](RESPONSIBLE_USE.md), [DISCLAIMER.md](DISCLAIMER.md), an authorized-use section in the README, and a reporting section in SECURITY.md (GitHub Advisories, and the backup email already used by the sister repos). These are statements of intent. They do not change the Apache License 2.0, and you remain free to use the software under that license.

- Added a GitHub Actions check, `.github/workflows/dco.yml`, that fails a pull request if any of its commits is missing a DCO `Signed-off-by` line. It checks only the pull request's own commits and skips merge commits.
- CONTRIBUTING.md now says the required DCO sign-off is enforced by the `dco` check, and notes that cryptographically signed commits (GPG or SSH, shown as Verified on GitHub) are preferred but not required.

---

## 0.2.0 - 2026-11-25

### Security

- **Breaking:** `bind` and `--dry-run` now require `score-result.json` to carry a valid attestation from Dagz-Scaffold's scorer (`score.py --attest-key KEY`, schema `dagz-scaffold/score-attestation/v1`, HMAC-SHA256), checked with the same key passed as `--scorer-key PATH` or `DAGZ_SCORER_KEY_FILE`. Before, a `score-result.json` typed by hand next to swapped evidence was bound. The attestation covers the scorer's whole result and the SHA-256 of the four packet files, and is checked first. A missing, edited, or other-key attestation, or a file changed after scoring, is the new `unattested` state and exits 1. The key must be a regular file you own, mode `0600` or `0400`, outside the run directory. It is a shared secret: it only stops agents that cannot read it. `examples/demo-scorer.key` is a public demo key for the examples. Receipts and `verify` are unchanged (`vesper-bind/receipt/v1`). See the follow-up section of [the 2026-11-24 advisory](docs/security/ADVISORY-2026-11-24-bind-accepts-failed-scaffold-runs.md#follow-up-2026-11-25-scorer-attestation-residual-item-s7). Migration: make a key with Dagz-Scaffold `harness/attest.py keygen`, re-score with `--attest-key`, then bind.

- `--vesper-workspace` no longer overwrites a change that another writer made to `state.json` between reading it and writing the note (audit F11). The note is committed under an exclusive `flock` on `<workspace>/.lock`, the lock vesper-runtime uses. If the file changed, `bind` exits 1 with `workspace state changed during bind` and removes its receipt. The full disclosure for this repository is in [docs/security/state-machine-audit-2026-11.md](docs/security/state-machine-audit-2026-11.md).

- `bind` and `--dry-run` now refuse a Dagz-Scaffold run unless Dagz-Scaffold's scorer passed it. Before, `bind` checked only the dry-run marks and the critic verdict, so it wrote receipts for runs the scorer fails (for example `quit_early` or `missing_evidence`), including 9 of Dagz-Scaffold's 11 failing example runs. See [docs/security/ADVISORY-2026-11-24-bind-accepts-failed-scaffold-runs.md](docs/security/ADVISORY-2026-11-24-bind-accepts-failed-scaffold-runs.md).
- **Breaking:** a scaffold run folder must now contain `score-result.json`, the output of `python3 harness/score.py RUN_DIR`, with `ok: true` and no `fail_reasons`, for the same `score.json`. `score.json` must also say `quit_early: false` and `missing_evidence: false`.
- `pass_flags` are now computed from the checks they name instead of being literal `true` values. The receipt format is unchanged (`vesper-bind/receipt/v1`).

## 0.1.0 — 2026-10-02

- Initial local receipt binder.
- Reads a hypothesis JSON file and a Dagz-Scaffold run directory.
- Writes one `vesper-bind/receipt/v1` file, mode 0600, or prints it with `--dry-run`.
- Optional note appends to an existing vesper-runtime workspace without opening key files.
- Does not call a network API and does not train a model.
- README explains the two inputs, each command, the receipt fields, and the file modes in complete sentences.
