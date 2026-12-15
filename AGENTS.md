# Guidance for coding agents

wlanpi-hotspot is the Debian package for the WLAN Pi hotspot mode: a
wireless access point on the WLAN Pi, set up with `quickstart-hotspot`.

Follow the org-wide agent guidance in [WLAN-Pi/developers](https://github.com/WLAN-Pi/developers/blob/main/agents/AGENTS.md).

## Every change

- Comments explain why, not what. Keep a comment only for what the code
  cannot show: an outside constraint with its source, a `TODO` with an issue
  link, or a `ponytail:` note. No commented-out code, banners or change
  narration. The `comment lint` CI job checks added lines with
  `comment_lint.py` from WLAN-Pi/developers; `comment-ok: <reason>` on a line
  allows a real exception.
- Prove it works: nothing is done until it is verified. Fill in the
  "How it was verified" section of the PR template with the commands you
  ran, what they showed, and what you did not run.
- Subtract before you add: remove first, then build. Delete the dead code,
  unused dependencies and stale docs that a change makes obsolete before
  adding new ones.
- Document architectural decisions that are consequential or difficult to
  infer from the code. Explain why they were made, what constraints they
  impose and when relevant, their trade-offs. Remove obsolete decisions.

## Lint and test

CI runs these through `.github/workflows/lint.yml`. Run shellcheck over the
same tracked files as CI:

```bash
{ git ls-files '*.sh'
  git ls-files -s | awk '$1 == "100755" {print $4}' | xargs -r grep -l '^#!.*sh'
} | sort -u | xargs -r shellcheck -S warning
```

Run `actionlint` after changing a workflow.

`tests/hotspot_tests_01.sh` and `tests/hotspot_tests_02.sh` run on a WLAN Pi,
in and out of hotspot mode. CI does not run them.

## Branch and PR rules

- PRs target `main`. Follow the
  [developer guide](https://github.com/WLAN-Pi/developers/blob/main/CONTRIBUTING.md).
- Only a release pull request edits `debian/changelog`. Follow
  [Land a Fix and Cut a Release](https://github.com/WLAN-Pi/developers/blob/main/RELEASING.md).
