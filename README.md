# portal check action

Runs [@getportal-build/check](https://www.npmjs.com/package/@getportal-build/check) on each pull request. It compares the pull
request with its base branch, writes the result to the job summary, and keeps one comment on the pull request up to
date.

```yaml
# .github/workflows/portal-check.yml
name: portal check
on: pull_request

permissions:
  contents: read
  pull-requests: write # for the comment

jobs:
  portal:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # the check needs the history back to where the branch started
      - uses: getportal-build/check-action@v0
        with:
          fail-on-findings: true
```

## Inputs

| Input | Default | What it does |
|---|---|---|
| `version` | `0.1.0` | The @getportal-build/check version to run |
| `base` | `origin/<base branch>` | Branch or commit to compare with |
| `fail-on-findings` | `false` | Fail the job when there is something to look at |
| `comment` | `true` | Post the result as one pull request comment, updated on each push |
| `github-token` | `${{ github.token }}` | Token for the comment |
| `upload` | `false` | Also send portal what the check read (`--upload`), for a repo without the GitHub App |

## Outputs

| Output | Values |
|---|---|
| `exit-code` | `0` nothing to act on, `2` something to look at, `1` the check couldn't run |

The job fails when the check couldn't run, and on findings when `fail-on-findings` is `true`.

## Without the GitHub App

With `upload: true` the action runs the check with `--upload`, which sends portal what it read from the repo. Portal
draws the map from it, with no access to the repo. The job needs `permissions: id-token: write`: the upload carries a
token from GitHub's OIDC service, for the audience `portal`, and portal takes the repo from that token. Run it on pushes
to the default branch:

```yaml
# .github/workflows/portal.yml
on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write # for the upload's token

jobs:
  portal:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: getportal-build/check-action@v0
        with:
          upload: true
        env:
          PORTAL_CLAIM_CODE: ${{ secrets.PORTAL_CLAIM_CODE }}
```

Until the repo is claimed on portal, the upload is refused and the job log gives the link to claim it. There you get a
one-time code for the `PORTAL_CLAIM_CODE` secret. It works once, for 24 hours, and only a push to the default branch
claims the repo. That branch must be protected (Settings → Branches, or a ruleset). The job fails
when portal refuses the upload or can't be reached. Setup, what an upload holds and what portal keeps are on
[getportal.build/docs/config-only](https://getportal.build/docs/config-only).

## Pull requests from forks

GitHub gives those runs a read-only token, so the comment is skipped with a warning. The result is still in the job
summary.

## Runners

Needs Node.js 20 or later and `git`, both on GitHub's hosted runners. On your own runner, add `actions/setup-node`
first.

## Licence

FSL-1.1-ALv2 (Functional Source License, Version 1.1, ALv2 Future License), a source-available licence. You can
use the check for free, in your CI too, but not to offer a product that competes with it, and each version becomes
Apache-2.0 two years after its release.
