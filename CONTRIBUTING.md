# Contributing to vesper-bind

Thank you for wanting to help. This guide walks you through contributing step by step. You do not need to be an expert.

Unofficial DagzTagz project. Not an xAI, SpaceXAI, or Grok product.

## What vesper-bind is

vesper-bind is a small command-line program. It reads a hypothesis JSON file and a Dagz-Scaffold run folder on your own computer and, when both pass its checks, writes one receipt that can be checked again later. It does not call a model or the network.

## Ways to help

- **Bug fixes:** something does not work the way the [README](README.md) says it should.
- **CLI and backend work:** small improvements to the commands and the code behind them, in `src/vesper_bind/`.
- **Docs:** clearer explanations, fixed typos, or missing steps in the README, [getting-started.md](getting-started.md), or the other docs.
- **Tests:** new or better tests in `tests/`.

This project stays small on purpose. The code uses only the Python standard library, and there is no graphical interface. Please do not add runtime dependencies or a UI.

## Before you start

1. Read the [README](README.md) to see what the program does, and [AGENTS.md](AGENTS.md) for the hard rules the code follows.
2. Look at the open issues. On the repository page on GitHub, click the **Issues** tab. It is in the row of tabs near the top, next to **Code**.
3. For a small fix, such as a typo or an obvious bug, you can go straight to a pull request.
4. For a bigger change, such as a new command, a new option, or a change to the receipt format, open an issue first or comment on an existing one. That way nobody spends time on work that does not fit the project.

## Set up your copy

You need Python 3.11 or newer and git. The steps below are written for Ubuntu.

1. **Fork the repository.** Open https://github.com/DagzTagz/vesper-bind and click the **Fork** button in the top right corner. Then click **Create fork**. A fork is your own copy of the project on GitHub.
2. **Clone your fork.** Cloning downloads it to your computer. Replace `YOUR-USERNAME` with your GitHub user name:

   ```bash
   git clone https://github.com/YOUR-USERNAME/vesper-bind.git
   cd vesper-bind
   ```

3. **Create and turn on a virtual environment.** This is a private folder, named `.venv`, that holds this project's Python packages:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. **Install the project and the test tools:**

   ```bash
   pip install -e ".[dev]"
   ```

   Type the quotes and the `.` exactly as shown, and run the command from the top folder of the project (the folder that holds `pyproject.toml`). The `.` means "the project in the folder I am in right now". The quotes stop your shell from changing `[dev]`. The `[dev]` extra installs pytest, the tool that runs the tests. The `-e` means "editable", so your later changes are used right away.

## Run the tests

From the top folder, with the virtual environment turned on, run the same command that CI runs:

```bash
python -m pytest -q
```

CI (continuous integration) is the automatic check GitHub runs on every pull request. It runs this command on Python 3.11, 3.12, and 3.13, on Ubuntu.

What good looks like: pytest prints a line that ends in `passed` and exits 0.

## Make your changes

1. **Create a branch.** A branch is a separate line of work, so `main` stays unchanged. Name it after the change, starting with a short prefix such as `fix/`, `docs/`, or `ci/`:

   ```bash
   git checkout -b fix/short-description
   ```

2. **Keep each pull request small and focused.** One pull request should handle one concern.
3. **Add or update tests** when you change how the code behaves. A bug fix should come with a test that fails before the fix and passes after it.
4. **Update the docs** if your change affects how people use the program.
5. **Update [CHANGELOG.md](CHANGELOG.md)** for changes that users would notice. Add a short bullet under the `## Unreleased` heading, in a subsection such as `### Docs` or `### Security`. Create the subsection if it is not there yet.
6. **Run the tests again** before you commit.

## Sign off your commits

Every commit needs a sign-off. This is required. An automatic check named `dco` runs on each pull request and fails if any commit in that pull request is missing one. The check looks only at the commits in the pull request, not at older history on `main`. The `-s` option adds the sign-off:

```bash
git commit -s -m "fix: short description of the change"
```

The sign-off is one line at the end of the commit message:

```text
Signed-off-by: Your Name <your.email@example.com>
```

By adding it, you certify the Developer Certificate of Origin (DCO), a short statement that you wrote the change or otherwise have the right to submit it under the project's license. You can read it at https://developercertificate.org/.

Git uses the name and email from your git settings for that line. If you have not set them yet, run these once, with your own name and email:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

If you forgot the sign-off:

- On your most recent commit, run `git commit --amend -s`. This adds the sign-off to that commit.
- On older commits in your branch, run `git rebase --signoff main`. This adds the sign-off to each of your commits since `main`.

If you already pushed the branch, you will need to push again with `git push --force-with-lease`.

### Cryptographic signatures (preferred, not required)

A cryptographic signature is different from a sign-off. It is made with a GPG or SSH key, and GitHub shows it as a green **Verified** badge next to the commit. Cryptographically signed commits are preferred but not required. The `Signed-off-by` line above is still required either way. To set up signing, see GitHub's guide: [Signing commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits).

## Open a pull request

1. Push your branch to your fork:

   ```bash
   git push -u origin fix/short-description
   ```

2. Open your fork on GitHub. GitHub usually shows a banner that says **Compare & pull request**. Click it. If you do not see it, click the **Pull requests** tab near the top of your fork, then click **New pull request**, and choose your branch.
3. Check that the pull request goes to `DagzTagz/vesper-bind`, branch `main`.
4. In the description, say what changed, why, and how you tested it (for example, the test command you ran and its result). If the change relates to an issue, write `Fixes #`, followed by the issue number.
5. Click **Create pull request**.

CI runs on your pull request, and all of its checks must pass. If a check fails, click **Details** next to it to see why, fix the problem, and push again to the same branch.

Maintainers review pull requests when they can. Please be patient, and avoid extra comments that ping them when there is nothing new to say.

## Security issues

Do not open a public issue for a security problem. Report it privately by following [SECURITY.md](SECURITY.md).

## Ground rules

- Contributions must be lawful and US-compliant.
- Never commit secrets, keys, tokens, receipts, or personal or financial data. This includes receipts you made yourself, because they store file paths.
- Be respectful of other people's time.
- **Code of conduct:** everyone taking part in this project is expected to follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- By contributing, you agree that your contribution is licensed under the Apache License 2.0, the same license as this repository. See [LICENSE](LICENSE).
