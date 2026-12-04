# @krashidbuilt/actions

TypeScript-based reusable Gitea Actions for the krashidbuilt ecosystem.

## Consuming actions

Pin to the **floating major version tag** `@v1`:

```yaml
# Individual actions
- uses: krashidbuilt/actions/typescript/setup@v1

# Reusable workflows
jobs:
  verify:
    uses: krashidbuilt/actions/.github/workflows/reusable-typescript-verify.yml@v1
    with:
      working_directory: daemon
```

## The standard for CLI and library repos

Every repo here follows one of two shapes. Pick by whether the repo is a package
other things install.

**Published package** — `package.json` has `publishConfig.registry` pointing at
the Gitea registry and is not `private`. Gets `.gitea/workflows/publish.yml`:

```yaml
name: Publish
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  publish:
    uses: krashidbuilt/actions/.github/workflows/reusable-typescript-publish.yml@v1
    with:
      production_branch: main
      skip_build: true   # false if the package publishes a built dist/
      bun_version: "1.3.13"
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

Merging to `main` then runs verify, computes the version from the conventional
commits since the last tag, publishes it, and tags and releases that same
number. Nothing is pushed back to the branch — the tags are the release history.

On a repo with no tags yet, the first version is `package.json`'s version bumped
by the commits: `0.0.0` plus a `feat:` publishes and tags `0.1.0`. (Until
2026-11-09 the tag step bumped a second time from the `package.json` publish had
just written, so krashidbuilt/http published `0.1.0` and tagged `v0.2.0`.) To
check what a repo's next run will do: `bunx tsx scripts/versioning-dry-run.ts
<repo-dir> [--ref <rev>] [--tag v0.1.0=<rev>]` prints the published version and
the tag; it exits 1 if they disagree.

**Private or source-only** — `private: true`, run with `bun run src/index.ts`.
Gets `.gitea/workflows/verify.yml` calling `reusable-typescript-verify.yml@v1`
on push and pull_request. Same checks, no publish, no secret.

### Before wiring a repo up

- **Set `package.json` to the version before the first release**, or seed a tag.
  With no tags the first release is `package.json` bumped by the last 20
  commits, so `0.0.0` becomes `0.1.0` after a `feat:`, and `0.1.0` becomes
  `0.2.0`. A single `!:` or `BREAKING CHANGE` in that window makes it `1.0.0`
  instead; if the history has one, seed a tag matching `package.json`
  (`git tag v0.1.0 && git push origin v0.1.0`) so the first run counts only the
  commits after it. With a `tag_prefix`, the seed tag is `<prefix><version>`
  (`git tag review-access-v0.1.0`): the action ignores tags without its prefix.
- **Check `has_actions`.** A repo can have Actions disabled, in which case the
  workflow sits on `main` and nothing ever runs, with no error anywhere —
  imessagecli was in that state. `curl -H "Authorization: token $T"
  $API/repos/$OWNER/$REPO | jq .has_actions`, and PATCH it to `true`.
- **`skip_build: true` unless the package publishes a build.** It governs the
  verify build as well, so a broken or vestigial binary-compile script does not
  fail CI for an artifact nobody ships.
- **Expect the first run to fail.** Turning CI on for the first time surfaces
  whatever was never checked — lint debt in bankcli and qbcli, a build script
  that had never worked in airbnbcli and sagacli.

**Python** — gets `.gitea/workflows/verify.yml` calling
`reusable-python-verify.yml@v1` on push to `main` and pull_request, with the
repo's own single check command (see below).

Repos that are none of these: printctl (Python) byte-compiles its scripts,
slackcli carries its upstream fork's own CI.

## Reusable Workflows

Pre-composed pipelines that consumer repos call with minimal configuration.

### reusable-typescript-verify.yml

Universal TypeScript verification. Runs setup → install → verify.

```yaml
jobs:
  verify:
    uses: krashidbuilt/actions/.github/workflows/reusable-typescript-verify.yml@v1
    with:
      working_directory: daemon       # Package directory
      run_tests: true                 # Run test script (default: false)
      run_build: true                 # Run build script (default: true)
      additional_install_directory: webview-ui  # Extra bun install (optional)
```

### reusable-python-verify.yml

Python verification with [uv](https://docs.astral.sh/uv/): checkout → install a
pinned uv → run the repo's own check command. The command is required, so the
repo keeps the one definition of "passing" (lint, types, tests) and CI runs the
same thing people run locally. First used by
precision-countertops/precision-engineering.

```yaml
name: Verify
on:
  push:
    branches: [main]
  pull_request:
jobs:
  verify:
    runs-on: ubuntu-latest  # Gitea: a reusable-workflow caller without runs-on matches ANY runner
    uses: krashidbuilt/actions/.github/workflows/reusable-python-verify.yml@v1
    with:
      command: uv run --locked python tools/check.py
      # python_version: "3.12"   # default: the repo's .python-version / requires-python
      # uv_version: "0.12.17"    # default pinned
      # working_directory: .
```

The status check keeps the caller's name (`Verify / verify (pull_request)`), so
switching an inline job to this workflow does not break a branch protection rule
that requires it.

### reusable-deploy-frontend.yml

Full deploy pipeline: setup → install → optional verify → version → deploy to S3/CloudFront.

```yaml
jobs:
  deploy:
    uses: krashidbuilt/actions/.github/workflows/reusable-deploy-frontend.yml@v1
    secrets: inherit
    with:
      working_directory: web
      app_name: ctrl
```

Permissions (`contents: write`) are declared inside the reusable workflow — callers don't need them. AWS auth starts from the deployer keys in `secrets.AWS_ACCESS_KEY_ID` / `secrets.AWS_SECRET_ACCESS_KEY` (set at the org level) and goes through `utilities/configure-aws`. With `role_arn` empty (the default) the deploy uses those keys directly, as before. Set `role_arn` to a full role ARN (e.g. `arn:aws:iam::<account>:role/deploy-app`) and the static key signs an STS AssumeRole, and every later step runs as that role's short-lived session. A `Who am I` step logs the active identity (`Deploying as: arn:aws:sts::<account>:assumed-role/deploy-app/gitea-actions-<env>`), and fails the job if `role_arn` is set but the identity is not an assumed-role session. Environment and prerelease identifier are auto-detected from the branch.

### reusable-deploy-backend.yml

CDK backend deploy: setup → install → detect environment → AWS auth → optional verify → build → `cdk deploy`. `stack_name` may carry an `{ENV}` token (replaced with `Alpha`/`Beta`/`Production`); `cdk_context` adds `--context key=value` lines, and `channel=<env>` is always injected.

```yaml
jobs:
  deploy:
    uses: krashidbuilt/actions/.github/workflows/reusable-deploy-backend.yml@v1
    secrets: inherit
    with:
      stack_name: MyApp{ENV}Stack
      role_arn: arn:aws:iam::123456789012:role/deploy-app   # optional
```

AWS auth works the same as the frontend workflow: the org-level deployer keys go through `utilities/configure-aws`, used directly when `role_arn` is empty (the default, and today's behaviour) or used to assume `role_arn` when set. The `Who am I` step logs which identity the deploy runs as.

### reusable-deploy-mobile.yml

Expo/EAS build + optional store submit + optional version bump. Parameter-driven: the CALLER maps
branches to behaviour (no branch names inside). Boolean-ish inputs take `'true'`/`'false'` strings.
Defaults are safe: `preview` profile, iOS only, no submit, no release.

```yaml
jobs:
  deploy:
    uses: krashidbuilt/actions/.github/workflows/reusable-deploy-mobile.yml@v1
    secrets:
      EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}   # PUSH_TOKEN too, if the default branch is protected
    with:
      profile: ${{ github.ref_name == 'production' && 'production' || 'preview' }}
      platforms: all                 # ios | android | all | none
      auto_submit: ${{ github.ref_name == 'production' && 'true' || 'false' }}
      create_release: ${{ github.ref_name == 'production' && 'true' || 'false' }}
      version_sync_command: "npm pkg set version=$VERSION && node sync.app.version.js"
```

- **Versioning only:** `platforms: none` (or `run_build: 'false'`) with `create_release: 'true'`
  tags, writes the version into the files via `version_sync_command` (which receives `VERSION`), and
  commits `chore(release): vX.Y.Z [skip ci]`. Use it on the integration branch; build from the
  promotion branches with `create_release: 'false'`. A matrix over several apps/profiles works too
  (`profile: ${{ matrix.app }}-${{ github.ref_name }}`), with `run_verify: 'false'` and a verify job
  of your own so the suite runs once.
- **Apple capabilities are never synced from CI** (`EXPO_NO_CAPABILITY_SYNC=1` on every build).
  Enable App Groups, push and the like by hand in the Apple portal during the one-time interactive
  `eas credentials -p ios`; non-interactive builds only sign. `refresh_ad_hoc_profile` is unaffected.
- The version bump commit is pushed with `github.token` (or `secrets.PUSH_TOKEN`); on GitHub the
  repo's workflow permissions must be read/write and the branch must allow that push.
- **Pass secrets by name from another organization.** `secrets: inherit` only reaches a reusable in
  the same org or enterprise; a cross-org caller (e.g. fifth-gear-tech calling the public GitHub
  mirror) must pass `EXPO_TOKEN` (and `PUSH_TOKEN`) explicitly or eas-cli sees an empty token.
  Same-org callers can keep `inherit`.
- **Build on your own Mac with no build credit:** `build_runner: local` runs `eas build --local` (same
  pipeline, EAS-managed credentials) on a self-hosted macOS runner, waits, and with `auto_submit`
  uploads the artifact via `eas submit --path` (submissions are free). Default `eas` = EAS cloud, as
  before. Both platforms build on the macOS host (Android build-tools have no linux-arm64 binaries).
  Pick the runner with `local_runner_label`: on GitHub, a self-hosted runner registered to the
  calling repo (`fifth-gear-studio` for fifth-gear-tech-native-app); on Gitea, the default
  `studio-host`, plus `runs-on: studio-host` on the calling job. Host setup (Xcode, CocoaPods,
  fastlane, JDK 17, Android SDK + NDK) is in hestia `studio/services/github-runner-fifth-gear/`.

  ```yaml
      with:
        profile: ${{ matrix.app }}-staging
        platforms: all
        auto_submit: "true"
        build_runner: local
        local_runner_label: fifth-gear-studio
  ```

### reusable-typescript-publish.yml

Build → version → publish to npm via OIDC trusted publishing (no npm token needed for the publish step itself). `NPM_TOKEN` is only used during `bun install` to authenticate private `@krashidbuilt` packages.

```yaml
jobs:
  publish:
    uses: krashidbuilt/actions/.github/workflows/reusable-typescript-publish.yml@v1
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}  # for install only — publish uses OIDC
    with:
      working_directory: packages/my-lib
```

npm dist-tag is auto-mapped unless `dist_tag` is set: develop → `alpha`, staging → `beta`, production → `latest`.

- **`tag_prefix`** (default `v`) is the prefix of the version tags, passed to both
  versioning calls. They read and write only `<prefix>X.Y.Z` tags, so a second
  package in the same repo gets its own release line instead of racing the repo's
  `vX.Y.Z` tags.
- **`dist_tag`** (default empty = the mapping above) sets the npm dist-tag outright.
  The mapping sends `develop` to `alpha` whatever `production_branch` says, so a
  package released from `develop` sets `dist_tag: latest`.

```yaml
    with:
      working_directory: packages/review-access
      production_branch: develop
      tag_prefix: review-access-v   # tags review-access-v1.2.3, not v1.2.3
      dist_tag: latest
```

### reusable-3d-publish.yml

Publishes one CAD project revision, the `cadkit viewer --sidecar` directory plus optional PNG
renders, to `https://3d.krashidbuilt.com/<project>/<rev>/`. It also upserts the revision into
`/<project>/index.json` and rebuilds `/index.json`. The site is behind the Google gate. Its
stack, access rules and invites (`3d:<project>` groups) live in krashidbuilt/infrastructure.

```yaml
jobs:
  publish-3d:
    uses: krashidbuilt/actions/.github/workflows/reusable-3d-publish.yml@v1
    with: { project: passport, project_title: Passport enclosure, dir: cad/enclosure/out/viewer, renders: cad/enclosure/renders }
    secrets:
      AWS_ACCESS_KEY_ID: ${{ secrets.THREED_PUBLISH_AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.THREED_PUBLISH_AWS_SECRET_ACCESS_KEY }}
```

- **`rev`** defaults to the short commit sha, and `title` defaults to the rev.
- **`artifact`** downloads a viewer that an earlier job built.
- **Keys** belong to the `3d-publisher` IAM user. It can write the site bucket, invalidate the
  site's distribution and read `/platform/3d/*` in SSM. They are org secrets named
  `THREED_PUBLISH_*`, because `AWS_ACCESS_KEY_ID` is already the deployer key.
- **The job** runs [`scripts/3d-publish.sh`](scripts/3d-publish.sh), which you can also run by hand
  with any profile that can do the same:

```sh
AWS_PROFILE=krashidbuilt scripts/3d-publish.sh --project passport --project-title "Passport enclosure" \
  --rev "$(git rev-parse --short HEAD)" --title "Passport enclosure v0 (454261 cell)" \
  --dir cad/enclosure/out/viewer --renders cad/enclosure/renders [--thumb face_on.png] [--date ISO] [--dry-run]
```

**Briefs and status.** A revision can carry a brief: a markdown file with a small front matter
(title, one-line summary, `status`, optional `status_reason`, `parent`, `superseded_by`,
`numbers` and `links`) and the sections `## What changed`, `## Limitations` and
`## Recommendation`. A `links` entry is `- <label>: <http(s) url>` or `- <label>: /<project>/<rev>/`.
Clients read briefs on white-label hosts that serve the same paths, so a brief never shows a
krashidbuilt.com address: link a page of the 3D site by its path (`/<project>/<rev>/`, also as a
markdown link target), never `https://3d.krashidbuilt.com/...`. The check refuses a 3D-host URL
in `links` or as a link target, a link to any other krashidbuilt.com host except
`git.dsm.krashidbuilt.com` (the viewer hides that one from clients), and a krashidbuilt.com host
in visible text (a bare URL, a link label, a code span, the title or summary), naming the line.
`--brief` (workflow input `brief`) validates it before anything is uploaded
and publishes `/<project>/<rev>/brief.json` + `brief.md`. The brief is fixed with the revision;
its status is not. `/<project>/<rev>/status.json` holds the current status (`concept`, `checked`,
`recommended`, `superseded`, `signed-off`), dated and with a reason, and the history newest
first, bounded by bytes. Change it without a new revision:

```sh
scripts/3d-publish.sh --project passport --rev 16cd948-book-mjf-shifter --brief cad/enclosure/briefs/16cd948-book-mjf-shifter.md
scripts/3d-publish.sh --project passport --set-status 16cd948-book-mjf-shifter superseded \
  --superseded-by 75d6682-book-mjf-shifter --reason "replaced by the controls v3 set" [--at ISO]
scripts/3d-publish.sh --validate-brief cad/enclosure/briefs/*.md   # check briefs (CI); python3 only
```

`brief.json` and `status.json` are the source of truth. The index entry gets a copy (`brief`
with title, summary and plain excerpts, `status`, `statusPath`, `parent`, `supersededBy`,
`renders`, and `updated`, the latest publish, brief or status change, never a reskin or a note)
so the site can sort. A brief or status change writes only `brief.json`, `brief.md`,
`status.json` and the two indexes (all `no-cache`), deletes nothing, never touches the revision
folder, and invalidates exactly the paths it wrote. Each status entry records the `run` that
wrote it. Every page published from this
version carries a one-line banner that reads its own `status.json` at view time, so a
single-revision link shows "Superseded by <rev>" too (pages published before it don't have the
banner). `index.json`, `brief.json` and `status.json` can never be revision ids. The python
helper is embedded in the script, so a single copied file (`git show
origin/develop:scripts/3d-publish.sh > /tmp/3d-publish.sh`) still runs.

**The review-notes loader on live pages.** cadkit's `viewer.html` carries a guarded bootstrap
that, only over https at `/<project>/<rev>/`, loads `/_review/notes/v1/loader.js` (`file://`
previews and every other path make no request). Revisions published before that cadkit get it
with `--add-loader <rev>`, a mode of its own (refused with any other mode or publish flag):

```sh
scripts/3d-publish.sh --project passport --add-loader 16cd948-book-mjf-shifter [--dry-run]
```

It reads `/<project>/<rev>/index.html` with one `get-object` (body, ETag, `VersionId`, headers),
inserts the exact block cadkit carries on its own line before `</head>`, and puts the page back
with `--if-match <etag>` and the same `Cache-Control`, `Content-Type` and user metadata; a page
that changed in between is refused (exit 2, nothing written). Then it invalidates exactly
`/<project>/<rev>/` and `/<project>/<rev>/index.html`. A page that already has the block
(rerun, or built by the new cadkit) is not written; the invalidation runs again, so an
interrupted run is rerun, not refused. It writes no index, status, brief or sidecar. It prints
the one-block diff and the previous `VersionId`, with the rollback command (copy that version
back with `--metadata-directive COPY`, then the same invalidation). The bucket must be versioned.

**Tool naming in old page heads.** Pages built before krashidbuilt/cadkit#10 carry two `<head>`
lines that name a tool on white-label client hosts: `<meta name="claude:viewport-fit-sides"
content="cover">` and `<meta name="generator" content="cadkit viewer">`. `--strip-head-meta <rev>`
deletes exactly those whole lines and nothing else, with the same read, `--if-match` put, headers,
invalidation, printed diff and rollback command as `--add-loader`:

```sh
scripts/3d-publish.sh --project passport --strip-head-meta 16cd948-book-mjf-shifter [--dry-run]
```

A page with neither line is not written (it says so; the invalidation runs again). A variant
(another generator, another `claude:` meta, two on one line, one running into `</head>`), a page
without `</head>`, or a result that differs from the live page by anything but deleted copies of
those two lines is refused (exit 2, nothing written). Text in the body is never touched.

**Index contract.** `/index.json` is `{"projects":[{"id","title","revisions":[{"rev","date","title","path":"/<p>/<rev>/","thumb":"/<p>/<rev>/renders/<png>"|null}]}]}`.
Revisions are newest first by `date`, and `/<project>/index.json` is one element of `projects`.
The brief and status fields above are optional additions; readers ignore what they don't know.

**Revisions are immutable.** A new sha gets a new folder. Publishing a rev that is already in the
index is refused: attach or correct its brief with `--brief`, change its status with
`--set-status`, or publish new files under a new `--rev`. Revision files are cached for a year. The index files are no-cache, and every
publish invalidates `/index.json`, `/index.html`, `/` and `/<project>/*`.

### reusable-cdk-deploy.yml

Runs `cdk diff` or `cdk deploy` for one CDK app in the caller repo (an infra repo, e.g.
krashidbuilt/infrastructure's `bun bin/platform.ts`). A PR runs `diff` with `--method=template`, a
template-only diff: no change set, no template upload, so a PR writes nothing to the account;
replacement detection comes from the resource spec. The output goes to the run log and to a PR
comment inside `<details>`, and stacks that differ never fail the job (no `--fail`); a synth or
auth error still does. A merge runs `deploy`: `--all` (or `stacks`),
`--require-approval never`, `--concurrency <n>`.

```yaml
jobs:
  diff:
    if: github.event_name == 'pull_request'
    uses: krashidbuilt/actions/.github/workflows/reusable-cdk-deploy.yml@v1
    secrets: inherit
    with: { app: bun bin/platform.ts, mode: diff, aws_account_id: "123456789012", role_scope: infra }
  deploy:
    if: github.event_name == 'push'
    uses: krashidbuilt/actions/.github/workflows/reusable-cdk-deploy.yml@v1
    secrets: inherit
    with: { app: bun bin/platform.ts, mode: deploy, aws_account_id: "123456789012", role_scope: infra, verify_command: bun run verify }
```

| Input | Default | What it does |
| --- | --- | --- |
| `app` | required | `--app "<app>"` |
| `mode` | required | `diff` or `deploy`; anything else fails the first step |
| `aws_account_id`, `role_scope` | `""` | configure-aws assumes `arn:aws:iam::<account>:role/deploy-<scope>` (`infra` → deploy-infra) |
| `role_arn` | `""` | Passed through unchanged, for a role that isn't `deploy-<scope>`; wins over account + scope |
| `environment` | `production` | configure-aws requires alpha/beta/production; it only names the STS session (`gitea-actions-<env>`) and the log line |
| `context` | `""` | One `key=value` per line, each passed as `--context` |
| `stacks` | `""` (`--all`) | Whitespace-separated stack ids |
| `concurrency` | `4` | `cdk deploy --concurrency <n>` (the CLI default is 1); deploy only |
| `aws_region` | `us-east-1` | |
| `working_directory` | `.` | Has package.json + cdk.json; install and cdk run here |
| `verify_command` | `""` (skip) | Run before diff/deploy, e.g. `bun run verify` |
| `cdk_version`, `node_version`, `bun_version`, `package_manager` | `2`, `24`, `1.3.5`, `auto` | As in reusable-deploy-backend |

Outputs: `mode`, and `diff_comment_url` (empty when no comment was posted).

- **Auth.** The caller's `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` (`secrets: inherit`) go to the
  configure-aws step only. With a role (account + scope, or `role_arn`) they sign an STS AssumeRole
  and every later step runs as that role; with none they are used as-is. On GitHub, no keys + a
  role means OIDC, and the caller grants `id-token: write`. A `Who am I` step prints
  `aws sts get-caller-identity` before cdk runs.
- **Concurrency.** Deploys share the group `cdk-<account>`, so runs of one repo deploy to one
  account one at a time (Gitea scopes groups per repository). Diffs get their own group per ref,
  because Gitea cancels a run already waiting in a group when a third arrives, and a PR diff must
  not cancel a queued deploy.
- **No `--no-rollback`.** reusable-deploy-backend passes it; infra doesn't, so a failed stack rolls
  back to its last good state. A mid-run failure leaves the stacks that already finished updated
  and the rest untouched. They're independent, so a rerun finishes the job.
- **The PR comment** is capped at 60000 bytes with a pointer to the run log. It posts with
  `github.token`; if that fails (a fork PR's read-only token, say), the step warns and the diff
  stays in the log. Outside a pull_request event there is no comment.

## Slack deploy notifications

Every reusable deploy and publish workflow posts a card to Slack, the same card
karaconnect/actions posts: project, initiator, status, environment, tag and PR,
linked to the Gitea (or GitHub) run. Deploys post PENDING when they start and
update the same message to SUCCESS / FAILED / CANCELLED when the job ends. A
finished production deploy also carries the PR's title and body as release notes.

| Workflow | Card | Channel (first non-empty wins) |
|---|---|---|
| `reusable-deploy-frontend` / `-backend` / `-mobile` | pending → result | `slack_channel` input → `vars.SLACK_DEPLOY_CHANNEL` → `deployments`; production: `slack_production_channel` → `vars.SLACK_PRODUCTION_CHANNEL` → the same |
| `reusable-typescript-publish` / `reusable-publish-binary` | result only (every release, every failed run) | `slack_channel` → `vars.SLACK_RELEASE_CHANNEL` → `releases` |

**Turning it on:** a Slack app with a bot token (`chat:write`, `channels:read`,
plus `groups:read` for private channels), invited to the channels. Store the
token as an org secret `SLACK_BOT_TOKEN` and set the channel variables at the
org level. Callers using `secrets: inherit` need nothing else; callers passing
secrets by name add `SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}`. A
cross-org GitHub caller (fifth-gear-tech) passes its own workspace's token.

With no token the steps are no-ops, and a Slack error only warns: a notification
never fails a deploy. Mobile runs that build nothing (versioning-only) post nothing.

## Release Flow (this repo)

This repo follows a **floating major version tag** pattern (same as `actions/checkout`, `actions/setup-node`, etc.):

1. Feature branch → PR to `develop` → self-verify CI runs
2. Merge to `develop` (alpha channel)
3. Promote `develop` → `staging` → `production`
4. Tag `v1.x.x` on production
5. `release.yml` triggers → force-updates `v1` to point at `v1.x.x`
6. All consumers referencing `@v1` pick up the new code

Breaking changes require a major version bump (`v2.0.0`) — consumers stay on `@v1` until they opt in.

## Architecture

Actions are written in TypeScript with shared core utilities, bundled with esbuild to single-file `dist/index.js`, and `action.yml` files are auto-generated from `config.ts` definitions.

```
src/core/           # Shared utilities (env, logging, AWS, git, versioning)
src/actions/        # Action source (config.ts + index.ts + logic.ts)
deploy/             # Generated output for deploy actions (action.yml + dist/index.js) — committed
typescript/         # Generated output for typescript actions
utilities/          # Generated output for utility actions
versioning/         # Generated output for versioning action
scripts/            # Build tooling (bundle, generate, verify)
```

(Generated outputs live at the repo root by category; consumers reference them as `krashidbuilt/actions/<category>/<action>@v1`.)

## Development

```bash
bun install                # Install dependencies
bun run bundle             # Build + bundle + generate action.yml files
bun run verify             # Lint + typecheck + test + verify bundles
bun run lint               # Biome check
bun run typecheck          # tsc --noEmit
bun run test               # Vitest
```

## Available Actions

### Versioning

```yaml
- uses: krashidbuilt/actions/versioning@v1
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    prerelease_identifier: alpha  # or beta
    tag_prefix: v                 # default; tags are <prefix><version>. With any other prefix, only commits touching working_directory count toward the bump and the changelog
```

Set `tag_prefix` (e.g. `my-package-v`) when one repo versions more than one package:
the action then reads and writes only tags with that prefix.

Set `version` (e.g. `${{ steps.version.outputs.version }}`) to tag and release an
exact number instead of computing one. The publish workflow computes once with
`create_tag: false`, publishes, then records with `version:` set, so the tag is
always the number that reached the registry.

### TypeScript

```yaml
# Setup Node.js + Bun
- uses: krashidbuilt/actions/typescript/setup@v1

# Install dependencies
- uses: krashidbuilt/actions/typescript/install-dependencies@v1

# Run verify (tsc + biome)
- uses: krashidbuilt/actions/typescript/verify@v1
  with:
    working_directory: daemon

# Publish to npm (uses OIDC trusted publishing — requires id-token: write)
- uses: krashidbuilt/actions/typescript/publish@v1
  with:
    tag: alpha
```

### Deploy

```yaml
# Frontend (S3 + CloudFront)
- uses: krashidbuilt/actions/deploy/frontend@v1
  with:
    working_directory: web

# Deploy specific version from artifact bucket
- uses: krashidbuilt/actions/deploy/frontend-artifact@v1
  with:
    environment: production
    version: 1.0.0
    app_name: ctrl

# Invalidate CloudFront cache
- uses: krashidbuilt/actions/deploy/invalidate-cache@v1
  with:
    environment: production
    app_name: ctrl

# Rollback to previous version
- uses: krashidbuilt/actions/deploy/rollback-frontend@v1
  with:
    environment: production
    app_name: ctrl

# Build standalone binary
- uses: krashidbuilt/actions/deploy/build-binary@v1
  with:
    entry: daemon/src/index.ts
    target: bun-darwin-arm64
    outfile: ctrl-daemon-darwin-arm64
```

### Utilities

```yaml
# Configure AWS credentials for environment
- uses: krashidbuilt/actions/utilities/configure-aws@v1
  with:
    environment: alpha

# Detect environment from branch
- uses: krashidbuilt/actions/utilities/detect-environment@v1

# Detect app info from package.json
- uses: krashidbuilt/actions/utilities/detect-app-info@v1

# Commit bundled artifacts
- uses: krashidbuilt/actions/utilities/commit-artifacts@v1
  with:
    paths: deploy typescript utilities versioning

# Parse semver version
- uses: krashidbuilt/actions/utilities/parse-version@v1
  with:
    version: 1.2.3-alpha.1

# Update major version tags (v1 -> latest v1.x.x)
- uses: krashidbuilt/actions/utilities/update-version-tags@v1
  with:
    version: 1.2.3

# Sync branches (back-merge)
- uses: krashidbuilt/actions/utilities/sync-branches@v1
  with:
    source: production
    target: develop

# Merge branch
- uses: krashidbuilt/actions/utilities/merge-branch@v1
  with:
    branch: develop

# Trigger workflow dispatch
- uses: krashidbuilt/actions/utilities/trigger-workflow@v1
  with:
    workflow: release.yml
    branch: main

# Slack deploy card: post, then update in place with the job result
- uses: krashidbuilt/actions/utilities/slack-notify@v1
  id: slack
  with:
    slack_bot_token: ${{ secrets.SLACK_BOT_TOKEN }}
    channel: deployments
    version: ${{ steps.version.outputs.version }}
# ... deploy ...
- uses: krashidbuilt/actions/utilities/slack-notify@v1
  if: always()
  with:
    slack_bot_token: ${{ secrets.SLACK_BOT_TOKEN }}
    status: ${{ job.status }}
    channel_id: ${{ steps.slack.outputs.channel_id }}
    message_id: ${{ steps.slack.outputs.message_id }}
```
