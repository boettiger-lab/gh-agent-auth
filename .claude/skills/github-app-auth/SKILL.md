---
name: github-app-auth
description: "Use when a session authenticates to GitHub as the boettiger-lab-llm-agent GitHub App (gh-agent-scope, gh-agent-unlock), when git or gh fails with an App or credential-helper error, or when a push to a non-boettiger-lab org fails while the App key is unlocked."
license: Apache-2.0
metadata:
  author: boettiger-lab
  version: "3.0"
---

# GitHub App authentication for agents

This repo's tools let `git` and `gh` act as the `boettiger-lab-llm-agent` GitHub App
(App ID 3047595, installed on the `boettiger-lab` org), with the private key behind a
YubiKey. The README is the reference; this skill is what an agent needs.

**Check first whether the App is in use.** Where the tools are not installed
(`command -v gh-agent-scope` finds nothing), as in the lab's Jupyter pods, the session uses
Carl's personal `gh` login, and nothing here applies.

## Scoped tokens (the default)

Carl starts a command or a whole agent with a token limited to one repo and permission set;
the token ends with the process:

```bash
gh-agent-scope -- claude                                         # repo from cwd's origin
gh-agent-scope --permissions contents=read,metadata=read -- pytest
```

Inside it, `git push` and `gh` use the scoped token. A 403 on another repo means the scope
does not cover it; ask Carl rather than working around it.

## All-day unlock (Linux)

`gh-agent-unlock` decrypts the key to `/dev/shm/github-app-private-key.pem`, and the git
credential helper then authenticates every push as the App. `gh-agent-lock` wipes it.
Only Carl runs these, because they need the YubiKey.

- **Unlocked** (the key file exists): pushes act as the App and work only in
  `boettiger-lab`. A push to another org (espm-288, SchmidtDSE) fails until Carl locks.
- **Locked** (no key file): git and gh use Carl's personal credentials.

## Limits

The App cannot create, delete or change the visibility of repos, or manage org members.
Ask Carl to do those. Never embed a token in a remote URL; if one contains
`x-access-token:ghs_...`, reset it to the plain `https://github.com/<owner>/<repo>.git`.
