---
title: Command reference
description: Every toft command and flag. Run toft <command> --help for the same text in your terminal.
---

`toft <command> [arguments]`. Run `toft <command> --help` for a command's own
flags.

Flags can go before or after the positional arguments, in every command:
`toft link my-app --local` and `toft login <url> --token-stdin` both read the
flag. After `--`, every word is an argument, whatever it looks like. A word a
command does not read is refused with exit 2, not ignored. A switch takes its value after `=`: write
`--enabled=false`, never `--enabled false`, which is refused.

Under `--json`, every one of these usage refusals carries a `code`:
`unknown_command`, `no_command` (a bare `toft --json`), `unknown_flag`,
`bad_flag` (a flag written wrong, or a switch given a separate value) and
`unexpected_argument` (a word nothing reads). Every refusal `toft` makes itself
also carries a `hint`: the step to take, or at worst the command's own `--help`.

## Global flags

Every command accepts these, and they may also come before the command:
`toft --json apps` is `toft apps --json`, and `toft --app demo status` is
`toft status --app demo`. That holds for a command with subcommands too:
`toft --json env list` is `toft env list --json`, and the same goes for `job`,
`deployments`, `store`, `storage` and `sdk`. Any other flag goes after the
command.

| Flag | Effect |
|---|---|
| `--app <slug>` | Which app. Otherwise `TOFT_APP`, `.toft.toml`, then `toft.toml`. |
| `--install <url>` | Which install, by URL or alias. Otherwise the default from `toft login`. |
| `--json` | Machine-readable output on stdout, **one JSON document per line**. A list is one document per row, never an array. |
| `-q`, `--quiet` | No narration. The answer still goes to stdout, and the reason an item of a `store` copy failed still goes to stderr. |
| `--yes` | Answer confirmations. Required when nothing can be asked. |
| `--no-color` | No color. `NO_COLOR` and `TERM=dumb` do the same, and so does output that is not a terminal. |
| `--plain` | Behave as if piped: plain lines, no color, and every question refused with the flag that answers it. `TOFT_PLAIN=1` does the same; `--plain=false` undoes it for one command. |
| `--session` | Act through the administrator session `toft login --password-stdin` stored, instead of the key. Never falls back to the key. See [The administrator's session](../signing-in/#the-administrators-session). |

In a terminal, `toft` draws its output for a person: tables have a header row,
statuses are colored badges (`● running`, `○ sleeping`, `✕ failed`), a deploy
ends in a summary box and an error starts with `✗`. Piped, redirected or in CI,
the same commands print plain lines with no color codes and errors start with
`toft:`. Scripts should read `--json` rather than either.

Under `--json`, every list prints one document per row and an empty list prints
nothing at all: `toft apps`, `toft top`, `deployments list`, `env list`,
`job list`, `job runs`, `job logs`, `logs`, `events`, `store ls` with no store
named, the items of a `store cp` or `mv` batch, and `skill`. Read them line by
line, or gather them with `jq -s`:

```bash
toft apps --json | jq -s length
```

When both stdout and stderr are a terminal, a few things stay live: the deploy
steps tick over as they run (with `--logs`, the build log scrolls above them), a
running job shows one line that keeps its place and progress, and `toft logs -f`
keeps a status line under the stream. Questions are asked only when stdin is a
terminal too: a confirmation is a Yes/No with No selected, a missing required
job parameter is asked for, and in a directory with no app linked, `status`,
`logs`, `events`, `deps`, `restart`, `start`, `stop`, `redeploy`, `rollback` and
`job` offer a list of your apps to pick from for that one run. `toft deploy` and
`toft check` never offer the list. Under `CI`, `--yes`, `TOFT_PLAIN` or with any
stream piped, none of this happens and you get the plain behaviour.

## All commands

| Command | Does |
|---|---|
| [`login`](#toft-login) | Sign this machine in to an install. |
| [`link`](#toft-link) | Record which app this directory deploys to. |
| [`create`](#toft-create) | Create an app and deploy this tree into it. |
| [`deploy`](#toft-deploy) | Bundle this directory and deploy it. |
| [`check`](#toft-check) | What a deploy of this directory would decide, without deploying. |
| [`redeploy`](#toft-redeploy) | Build the app again from its own source. |
| [`rollback`](#toft-rollback) | Make an earlier deployment current again. |
| [`status`](#toft-status) | What is serving, since when, and from what. |
| [`fetch`](#toft-fetch) | Request a path on the deployed app, as you. |
| [`apps`](#toft-apps) | The apps you can see. |
| [`top`](#toft-top) | The apps you can see, kept current in a terminal. |
| [`logs`](#toft-logs) | The app's runtime log, or one build's. |
| [`events`](#toft-events) | What has gone wrong with this app. |
| [`deps`](#toft-deps) | What the dependency policy says about the app. |
| [`restart`, `start`, `stop`](#toft-restart-start-stop) | Lifecycle. |
| [`env`](#toft-env) | The app's environment variables. |
| [`visibility`](#toft-visibility) | Who may open the app. |
| [`hostname`](#toft-hostname) | The app's own hostname (administrators). |
| [`models`](#toft-models) | The model labels the app may call. |
| [`deployments`](#toft-deployments) | The app's deployment history, and pruning it. |
| [`delete`](#toft-delete) | Delete an app. |
| [`job`](#toft-job) | Jobs: run, rerun, wait for and read the work your app declares in `toft.toml`. |
| [`store`](#toft-store) | Files in a durable store. |
| [`storage`](#toft-storage) | The storage you can attach, and what an app has attached. |
| [`sdk`](#toft-sdk) | Write the install's app SDK into this directory. |
| [`api`](#toft-api) | Call the install's HTTP API with your stored credential. |
| [`whoami`](#toft-whoami) | Who you are on this install, and what it will let you do. |
| [`skill`](#toft-skill) | Print an agent skill written for this binary. |

## `toft login`

`toft login [<install-url>]`. See [Signing in](../signing-in/).

| Flag | |
|---|---|
| `--status` | Who this machine is signed in as, and where. |
| `--forget <install>` | Drop one stored credential. Does not revoke the key. With `--json`, prints `{"forgotten": [...]}`. An install with no stored credential exits 2 `no_credential`. |
| `--forget-all` | Drop every stored credential. With `--json`, prints `{"forgotten": [...]}`. |
| `--token-stdin` | Read a personal or deploy key from stdin. |
| `--password-stdin` | Sign in as the built-in administrator with a password from stdin; stores a session beside the key, used only with `--session`. |
| `--user <name>` | With `--password-stdin`. Default `admin`. |
| `--no-browser` | Print the approval URL instead of opening it. |

`toft login <url>` with neither `--token-stdin` nor `--password-stdin` waits for
a person to approve it in a browser. An unattended run — `--plain` or
`TOFT_PLAIN`, `CI` set, or stdin not a terminal — refuses it with exit 2
`unattended_login` rather than wait; use `--token-stdin` or `--password-stdin`.
`toft login` with no address, on a machine where nothing is stored yet, exits 3
`no_install`, as every other command does when it has no install to talk to.

A signal (Ctrl-C, SIGTERM) while `toft` is reading stdin — `--token-stdin`,
`--password-stdin`, `env set --from-file -`, `--data @-` — ends the read with
exit 1 `interrupted`, and nothing is sent.

## `toft link`

`toft link <slug>`. Writes an `[app]` table into `toft.toml` after checking the
slug exists. If `toft.toml` already has an `[app]` table with no `slug`, the slug
is added to it. A table that already names a slug is refused (exit 2,
`app_already_named`): edit it,
or use `--install`. A slug together with a different `--app` is refused (exit 2).

| Flag | |
|---|---|
| `--local` | Write `.toft.toml` instead, and offer to add it to `.gitignore`. |
| `--install <url>` | Write the per-install table `[app.installs."<url>"]`. |

## `toft create`

`toft create [dir]`. Claims a slug, so it names it and asks first.

The argument is a directory, not a name. `toft create my-app` with no `my-app/`
folder here exits 2 (`no_such_directory`) before anything happens, and suggests
`--app my-app`, which is how you set the slug.

**A slug you name is never renamed.** If the slug from `--app` or `toft.toml` is
taken, `create` exits 2 with `name_taken` and suggests `toft link <slug>` then
`toft deploy` if the app is yours. Only a slug taken from a folder or directory
name is made unique (`my-app-2`), and that is said.

The same goes for the slug's shape. A slug you name that is not a slug —
capitals, `_`, dots — exits 2 with `invalid_slug`, and the message names the
slug it would be. Only a slug taken from a folder or repository name is
rewritten into one (`My_App` becomes `my-app`). The API refuses it the same
way: a create that states its slug with `slug_exact` answers 400 `invalid_slug`
rather than rewriting it.

With `--repo`, the repository and branch are checked before anything is created:
one that does not exist, or is private with no credential set, is refused with
`source_unavailable` and no app is left behind. A missing `--subdir` folder is
still found by the first build.

`--json` waits for the first build like `deploy --json`: progress lines, then one
result object with the deploy's exit code. With `--no-watch` it prints one
`{app, app_id, url, deployment_id}` object and returns. In every result of
`create`, `deploy`, `redeploy` and `rollback`, watched or not, `app` is the slug
and `app_id` the app's id.

Whatever `toft check` refuses, `create` refuses at the upload, and **a refused
create leaves no app and claims no slug**. A create that gets past the upload and
fails later — at the dependency scan, the build or the start — **keeps the app**,
with status `failed`, its deployment and its build log. Fix the tree and `toft
deploy` into it, or `toft delete` it.

**A deploy key must name a group to own the app.** A deploy key belongs to
nobody, so without `--owner-group` the create exits 2 `owner_group_required`
before anything is uploaded; `toft api GET groups` lists the groups. A personal
key may name one too, and the group owns the app instead of you. An owner the
install will not accept is refused with its own code and a hint:

| Code | The owner named |
|---|---|
| `owner_group_empty` | A group with no members, so nobody could administer the app. |
| `owner_group_no_eligible_member` | A group whose members are all locked or viewers. |
| `owner_group_mapped` | A group whose membership comes from your identity provider. It can be granted access, but cannot own. |

A name `toft` cannot find among the groups exits 2 `not_found` before anything
is sent.

`toft check --owner-group <g>` asks the same question before a create, so a check
that passes is not followed by a create refused for its owner.

| Flag | |
|---|---|
| `--app <slug>` | The slug. Otherwise `toft.toml`, then the folder or directory name. |
| `--name <name>` | Display name. Otherwise `toft.toml`'s `[app] name`, otherwise the slug. Read at create only. |
| `--repo <url>` | Create from a repository; bundles nothing. Not combinable with `[dir]`. |
| `--branch <branch>` | With `--repo`. Otherwise the default branch. |
| `--subdir <folder>` | With `--repo`: build this folder of the repository. The slug defaults to the folder's name. |
| `--execution-mode <m>` | `shared` or `isolated`, if the install lets you choose. |
| `--owner-group <g>` | The group that will own the app, by name or id. Required with a deploy key. |
| `--link` | Write the slug into `toft.toml` on success. |
| `--logs` | Stream the first build's log. |
| `--no-watch` | Return after starting; print the deployment id. |
| `--verify <path>` | Once the first deploy succeeds, request this path as you. See [`--verify`](#--verify). |
| `--verify-timeout <d>` | How long `--verify` retries a 5xx. Default `30s`. |

## `toft deploy`

`toft deploy [dir]`. Sends the working tree, uncommitted edits included. See
[Deploying](../deploying/). It never creates an app: in a directory with no app
linked it exits 2 `no_app` and names `toft link <slug>`.

| Flag | |
|---|---|
| `--logs` | Stream the build log. A step's build lines print before its ✓. |
| `--no-watch` | Return after starting; print the deployment id. With `--json`, one `{app, app_id, url, deployment_id}` object. |
| `--watch <deployID>` | Rejoin a deploy started earlier. The result reports the deploy's real duration. An id that names nothing exits 2. |
| `--dry-run` | Check instead of deploying. The same as [`toft check`](#toft-check), including in a directory with no app linked. |
| `--verify <path>` | Once it succeeds, request this path as you. See [`--verify`](#--verify). |
| `--verify-timeout <d>` | How long `--verify` retries a 5xx. Default `30s`. |

Under `--json`, a successful result may carry `warnings`, the same sentences the
deploy prints, and `warning_details` beside them: one object per warning, with
its `code` (`go_toolchain_fetched`, `node_version_unread`,
`manifest_unread`…), as [`toft check`](#toft-check) names them. Every warning a
deploy gives has a code; [Warnings](../deploying/#warnings) lists
them. With `--no-watch --json`, the one object still carries the warnings `toft`
found in the bundle itself: `env_file_skipped`, `secret_in_bundle` and
`go_work_dir_excluded`.

A failed deploy's `--json` result is the whole answer, with no second document
after it. Besides `reason` and the message, it always carries a `code` — the
install's own when it gave one, otherwise the reason, otherwise `deploy_failed`
— and `retryable: false`, since the same deploy fails the same way.

### `--verify`

`toft deploy`, `redeploy`, `rollback` and `create` take `--verify <path>`. Once
the platform says the deploy succeeded, `toft` requests that path on the app with
your credential, as [`toft fetch`](#toft-fetch) does, and exits 1 unless it
answers 2xx or 3xx.

```bash
toft deploy --verify /healthz
```

The platform's own readiness check only waits until the app answers something.
`--verify` asks whether the page you care about works. A 5xx or a refused
connection is retried for `--verify-timeout` (default `30s`), because a new
release can still be warming up. Any other answer, a 404 included, is final.

With `--json`, the result object gains a `verify` field: `path`, `status`, `ok`,
and the `body` when it failed. `--verify` cannot be combined with `--no-watch`.

A failed check does not undo the deploy: the new release is serving. The message
names `toft rollback --yes --app <slug>`, and under `--json` the `verify` object
carries it as `next`. On a first deploy — `toft create --verify`, or a deploy of
an app with nothing serving yet — there is nothing to roll back to: the message
says so, and `next` is `toft logs --app <slug>`.

## `toft check`

`toft check [dir]` sends the bundle `toft deploy` would send, and the install
answers with the decisions a deploy makes before it builds anything. Nothing is
deployed and nothing is recorded. `toft deploy --dry-run` is the same command.

It reports:

- what the app is: the framework and entry point;
- the language version it would get, and where the pin came from;
- how it would run, and the jobs `toft.toml` declares, each with the timeout,
  memory and CPU a run of it will get, where each came from (`declared`,
  `install default`, `override` or `clamped`), and whether this install holds
  it (`sampled rather than held by the kernel`, `not enforced on this install`);
  a job's `memory` or `cpu` key is refused — an administrator sets those;
- anything in `toft.toml` that nothing reads;
- files that look like secrets, such as `server.key`, which the bundle would
  carry, as a deploy warns about them, and any `.env` file it leaves out (a
  `.env` or `.env.*` is never uploaded);
- a `[jobs]` table on a static site, which has nothing to run a job in, as a
  refusal;
- a warning when `toft.toml` declares jobs and this install does not run jobs;
- the storage `[[storage]]` would attach, change and detach, as `storage`
  lines (`+` added, `~` changed, `-` detached, `=` kept, and `kept: attached in
  the console` for storage an administrator attached that `toft.toml` declares
  the same way) — under `--json`, `storage` with `add`, `change`, `remove`,
  `keep` and `console`. A refused entry is a problem with reason
  `storage_refused` and its code, such as `storage_unknown` or
  `storage_not_attachable_by_owner`. An entry wrong on its own — no `name`, an
  `access` other than read, write or full, a bad `path`, a duplicate — is
  `manifest_invalid` instead, with code `storage_entry_invalid`,
  `storage_name_ambiguous` or `storage_path_taken`;
- what unpacking the bundle removed;
- every problem that would refuse the deploy — all of them, where a deploy
  stops at the first — with the same `reason` a failed
  deploy would carry (`unsupported_framework`, `manifest_invalid`,
  `runtime_version`), and always a `code` and a `hint`: a job asking for more
  than the install allows is `limit_exceeds_ceiling`, and a key Toft no longer
  reads (`retries`, `viewer_runnable`, `enabled`, `[tasks]`) is `removed_key`.
  Under `manifest_invalid` the code says what is wrong: `manifest_syntax` (the
  file does not parse; the line is named), `invalid_job_name`,
  `invalid_job_command`, `invalid_runtime`, `invalid_timeout`,
  `invalid_schedule`, `invalid_timezone`, `invalid_overlap`, `invalid_notify`,
  `invalid_expect_within`, `invalid_param`, `invalid_notebook_engine`,
  `batch_and_static`, and
  `manifest_invalid` itself only for what has no finer code. An unsatisfiable
  version pin is `runtime_version`, and its hint names a version to use. See
  [Pins](../../../user/build/toft-toml/#runtime) for the pin hints.

It exits 0 when a deploy would get past these decisions and 1 when it would be
refused. `toft deploy` and `toft create` refuse the same tree at the upload,
with the same code, before anything is built — and a refused `toft create`
leaves no app and claims no name. (A tree Toft does not recognize at all is the
exception: the build's detect step reports it.) The dependency policy, the build and the start are not checked: only a
deploy answers those, and the result lists them under `not_checked`. `--json`
returns the install's answer as it sent it.

Warnings are full sentences, the same ones a deploy prints. Under `--json`,
`warnings` holds the sentences and `warning_details` holds one object per
warning: a `code` (`manifest_unread` for a `toft.toml` table or key nothing
reads, an unknown key under `[app]` included; `limit_clamped` for a job an
administrator's lowered ceiling caps; `pin_excluded_by_requires_python` for a
`[runtime] python` pin your `requires-python` excludes;
`go_work_dir_excluded` for a `go.work` that uses a folder the bundle leaves out,
such as a git-ignored `.toft/sdk-go`, which the build would fail to load), the
`table` for a `toft.toml` key, and the `message`. The install gives
`go_work_dir_excluded` itself too, for a tree sent by any client, and `toft`
does not repeat one the install already named. A Go app whose `go.mod` asks
for a Go this install doesn't have is warned `go_toolchain_fetched`: the build
fetches that toolchain, and if it can't, the build failure names the Go this
install has. When `requires-python` chose
the Python version, `runtime.requires_python` says so. `job_limits` lists each job
with its `limits`: `timeout` and `memory`, each a `value`, its `source` and, when
clamped, what was `declared`.

It works before the app exists. With no app linked, or a slug nobody has
claimed yet, it checks the directory as a new app, as `toft create` would build
it, and says `a new app` where it would name the slug. So the usual order is
`toft check`, then `toft create`.

The check is refused exactly where the deploy would be. For an existing app:
without edit access, on a locked app, or on an install that does not take
uploaded bundles. For a new app: without the publisher role, or with uploads
off. A deploy key can run it.

## `toft storage`

`toft storage ls` lists the storage you can attach and the highest level you
can attach each at. `toft storage ls --app <slug>` lists what that app has
attached, at which path and level, and whether `toft.toml` or the console
attached it. `--json` returns the install's answer. To ask for storage, declare
it in `toft.toml` — see [`[[storage]]`](../../../user/build/toft-toml/#storage).
To read and write a store's files, use [`toft store`](#toft-store).

## `toft redeploy`

Builds the app again from its own source: the repository it names, or, for an
app created from an upload, the source last uploaded to it. Reads and uploads
nothing from your disk. Refused on an uploaded app that has never deployed
successfully (exit 2, `nothing_to_rebuild`). Flags: `--logs`, `--no-watch`, `--verify <path>`,
`--verify-timeout <d>`.

## `toft rollback`

`toft rollback [<deployID>]` makes an earlier deployment current again. With no
argument, it rolls back to the newest successful deployment older than the one
serving, and names it before acting. Run it again and it goes further back; it
never goes forward. When nothing older exists, it exits 2 (`nothing_older`) and
names the newer deployment you could switch to. A deployment that retention
has pruned is no longer a target: naming it exits 2 `not_found`, or 1 `gone`
when its record is still there but its files are not. Naming a newer deployment
yourself works, and says `Switching … forward`. Nothing is rebuilt, except
across a base-path change (below). When it succeeds it names the deployment now
serving, the one it restored, and `--json` returns it as `deployment_id` — on
the result and on every progress frame, where the platform's own short-lived
rollback record is `watched_id`. The id
can be a [unique prefix](#deployment-ids).

A rollback to a release built for a different base path — the app was renamed,
or moved to or from its own hostname since — is rebuilt at the current address,
from the same files, so it gets a deployment of its own, the newest in `toft
deployments`, with `restored_from` naming the release it restored, and
`deployment_id` under `--json` is that new deployment. A rename or hostname
switch rebuilds the serving release the same way. Either way the next `toft
rollback` goes back from that release, never forward to the one you left. Flags: `--yes`, `--no-watch`, `--json`,
`--verify <path>`, `--verify-timeout <d>`.

How far back you can go is what retention keeps. By default an app keeps **3
versions, the serving one included**, so there are two to roll back to. The
owner changes the number with **Deployments to keep** on the app's settings, or
turns cleanup off; an administrator may set a cap. The app's read
(`GET /api/v1/apps/{id}`) carries both numbers: `releases_kept` is what the
owner set (`0` when it was never set, which means the default of 3), and
`effective_releases_kept` is what a deploy actually keeps once the default and
any administrator cap are applied. Each deploy that retires
older versions records a quiet `releases_pruned` event naming them: `toft events
--kind releases_pruned` answers "where did that version go".

## `toft status`

What is serving, since when, and from which branch and commit, with the serving
deployment's id on its `deployment` line. The `status` line says how long the app
has been in that state (`stopped for 3 minutes`). `since` is when this release
went live, and `built` is when it was built — after a rollback the two differ.
When the app is not running, the release line reads `release` rather than
`serving`. Shows `folder` for an app built from a repository folder. Warns while
code pushed with `toft deploy` is serving on a repository-backed app. A locked
app gets a `locked` line: who locked it, when, and their message. `--json`
includes the app's `url`, `serving_since`, `status_changed_at` and `lock`
(`null` unless locked). Unlike the deploy-shaped results, its `app` is the whole
app object: the id is `.app.id`.

## `toft fetch`

`toft fetch [path]` makes one request to the deployed app with your credential
and prints the status line, then the body. The path is from the app's root:
`toft fetch /healthz`. With no path it requests `/`.

| Flag | |
|---|---|
| `--method <verb>` | The request method. Default `GET`. |
| `--data <body>` | A request body. `@file` reads a file, `@-` reads stdin. `@-` with nothing on stdin exits 2 `empty_input`; leave `--data` off to send no body. A file that cannot be read is `unreadable_file`. |
| `--header 'K: V'` | A request header. Repeat for more. |
| `--form k=v` | A `multipart/form-data` field; `k=@file` sends a file under its own name. Repeat for more. Implies `POST`, and is not combined with `--data`. |
| `-o`, `--output <file>` | Write the body to a file instead of printing it — whole, with no `--max-body` bound. Written only when the app answers 2xx or 3xx; a refusal is printed and the file is left as it was. `-o -` writes the whole body to stdout. |
| `--force` | Let `--output` replace a file that exists. |
| `--max-body <n>` | Print at most `n` bytes of the body. Default `8192`; `0` prints all of it. |
| `--expect <code>` | Exit 1 unless the status is exactly this. |
| `--anonymous` | Send no credential, to see what a stranger sees. |
| `--timeout <d>` | How long to wait for the app's answer, as a duration such as `200s`. Default `60s`. An app that does not answer in time exits 1 with code `timeout`, retryable. |

It exits 0 for a 2xx or 3xx answer and 1 otherwise, so it works as the check that
a deploy works. A path with a `.` or `..` segment (or `%2e`) is refused before
anything is sent, exit 2 `invalid_path`: a fetch stays inside the app. So is an
absolute URL (`https://…` or `//host/…`): `fetch` takes a path of the app, never
an address. The same goes for `--verify`. `--json` returns one document: `url`, `status`, a few useful
`headers`, `body`, `bytes`, `truncated`, `elapsed_ms`, `redirects` (`[]` when
there were none) and `final_url` (the `url` itself when nothing redirected).

`-o` never replaces a file that exists unless you pass `--force`: without it,
`fetch` exits 2 `file_exists` before the app is asked anything. A directory is
exit 2 `is_a_directory`, and `-o - --json` is exit 2 `conflicting_flags`, since
both want stdout.

When the platform answers in the app's place — the app is stopped, locked,
building, crashed, or a batch app with no pages — `fetch` says *the platform
answered 503 in the app's place (<state>)* and exits 1; it never reports that as
the app's own answer. The code is the state, taken from the page's
`X-Toft-Interstitial` header: `stopped` (the hint is `toft start --app <slug>`),
`batch` (the app runs jobs and serves no pages — see `toft job list`),
`building`, `deploy_failed`, `locked`, `crashed`, `sleeping`, `waking` and so
on. States that pass on their own (`building`, `restarting`, `waking`,
`unavailable`, `moving`) are `retryable`. Every one of these refusals carries a
`hint` with the next command to run. Under `--json` the result document names
the state as `platform_page`, and a refusal document coded with it follows.

A job run's status page is the platform's too. `/__toft/runs/<id>` for a run
that does not exist, or that you may not see, is the gateway's 404, coded
`run_page` — not one of the 503 states above. A run page that exists is printed
like any other page, with `platform_page: "run_page"` under `--json`.

```bash
toft fetch /api/health --expect 200
toft fetch /submit --method POST --data @form.json --header 'Content-Type: application/json'
toft fetch / --anonymous      # a private app answers 401: that is the app working
toft fetch /export.xlsx -o export.xlsx
toft fetch /export.csv -o - | wc -l      # the whole body on stdout
toft fetch /admin/load --form dataset=frs --form file=@frs.csv
```

An app on a [hostname of its own](../../../admin/apps/hostnames/) is requested
there, at the address `toft status` names. Your key is sent only to the
install's address for apps, or to that hostname, and the install removes it
before the request reaches your app. You never need the key in your shell, or
to work out the app's URL yourself.

Over a key, the app is told your role but not **who** you are: code that asks the
SDK who is looking answers nobody. `toft fetch --session` (after
[`--password-stdin`](../signing-in/#the-administrators-session)) sends the
request as a signed-in browser, so that code sees a name.

## `toft apps`

The apps you can see. `--mine` lists only the ones that are yours: apps you own, apps a group you belong to owns, and apps you were granted — the same split as **Mine** in the web console. A deploy key belongs to nobody, so `--mine` with one exits 2 `needs_personal_credential`: drop `--mine`, or use a personal key. `--json` prints one app per line, and nothing when there are none.

## `toft top`

`toft apps`, kept current: the apps and their status, read again every two
seconds, and with an app linked or `--app`, that app's last five job runs
beneath. `--mine` narrows it to your apps, as it does `toft apps`. Press `q` or
Ctrl-C to stop; the last screen stays. Piped, or with `--json`, it prints
exactly what `toft apps` prints.

## `toft logs`

| Flag | |
|---|---|
| `-f`, `--follow` | Keep printing new lines, each one once, as it arrives. |
| `--lines <n>` | Lines of history to start with, in total across your app and the platform. Default 100. With `--deploy`, the last `n` lines of the build log, which is otherwise printed whole. Below 1 exits 2 (`invalid_lines`). |
| `--source <app\|platform>` | Only one voice. Applied before `--lines`, so `--lines 20 --source platform` is the last 20 platform lines. |
| `--since <t>` | RFC 3339, or a duration such as `2h`. |
| `--deploy <id>` | One build's log instead. Not combinable with `--source` or `--since`. The id can be a [unique prefix](#deployment-ids); one that names nothing exits 2. |

Color codes your app writes are kept on a terminal and removed when the output
is piped or redirected, or with `--no-color`, `NO_COLOR` or `TERM=dumb`.
Under `--json`, each log line is one document — `at`, `source`, `stream` and
`line` — and `line` never holds terminal escapes. When the recorded line had
any, `raw` carries it exactly as recorded. `toft job logs --json` works the
same way.

## `toft events`

What the platform noticed going wrong, newest first: crashes, failed builds,
refused deploys. Run it after a restart that did not take.

Every time the app's process exits and is restarted, there is a **Restarted**
event (`app_restarted`) with the exit code when it is known, and the same line
in `toft logs --source platform`. A deploy or rollback you started that did not
finish is recorded too, without notifying anyone.

Flags: `--since <t>`, `--severity <s>`, `--kind <k>`, `--limit <n>`.
`--severity` is `error`, `warning` or `info`. `--kind` takes the install's own
event names — `app_crashed`, `app_restarted`, `deploy_failed`, `job_run_failed`,
`releases_pruned` and so on, not `crash`. Anything else exits 2 with
`invalid_kind` or `invalid_severity`, listing the valid values.

`--json` prints one event per line, and nothing when there are none.

## `toft deps`

The packages a deployment installed, the advisories against them, and the
versions that fix a refused deploy. The **Refused** and **Serving** lines each
name their `deployment <id>`. Needs edit access to the app. `--json` returns the
install's answer unaltered. When the dependency policy is off on the install,
it says so and lists nothing: the install lists an app's packages only while the
policy is on.

```bash
toft deps --json | jq '.refused.findings[] | {package, version, fixed_in, path}'
```

Every finding has a `path`. A direct dependency's is `(this app) > <package>`;
a transitive one's is the shortest chain from the app to it.

## `toft restart`, `start`, `stop`

`restart` is the bounce: it restarts a running app, or starts a stopped one,
and the answer says which — `restarted` or `started` (`action` under `--json`).
`start` only starts: on an app that is already running it changes nothing (see
[`toft start`](#toft-start)). A notebook, Quarto or R Markdown app serves the same
rendered pages after a restart, and the answer carries a note saying so: a
changed variable reaches the page at the next deploy.

| Flag | |
|---|---|
| `--wait` | Wait until the app settles. `running`, `sleeping` or `ready` exits 0; `crashed` or `failed` exits 1. |
| `--wait-timeout <d>` | How long to wait. Default `2m`. |

Without `--wait`, exit 0 means only that the install accepted the request. A
batch app has no service, so all three are refused with `no_service`.

### `toft start`

Starts the app if it is not already running. A running app is left alone: it
prints `already running`, and under `--json` the answer has `outcome:
"already_running"` and `action: "none"`. Nothing restarts, so "make sure it is
up" causes no downtime, however often you say it. To restart a running app,
use `toft restart`.

| Flag | |
|---|---|
| `--app <slug>` | Which app. |
| `--wait` | Wait until the app is up. Exits 1 if it crashes, fails, or is not up within `--wait-timeout`. |
| `--wait-timeout <d>` | How long `--wait` waits. Default `2m`. |
| `--json` | `{app, status, outcome, detail, action?, note?}`. With `--wait`, also `settled`: the status the app settled in. |

Without `--wait`, success means the platform accepted the start. A static app
answers `unchanged`. An app that came up and was then put to sleep for being
idle counts as started.

### `toft stop`

Stops the app. Nothing is served until `toft start`: a request to the app gets
the platform's `stopped` page, which `toft fetch` reports with the code
`stopped`.

| Flag | |
|---|---|
| `--app <slug>` | Which app. |
| `--json` | `{app, status, changed}`. `changed` is false when the app was already stopped. |

`stop` on an app that is already stopped says `already stopped`.

## `toft env`

The app's environment variables.

| Subcommand | |
|---|---|
| `list` | Names, and the values that are not sensitive. |
| `set KEY=VALUE [...]` | Set one or more. Other variables are left as they are. |
| `set --from-file FILE` | Set every variable in a dotenv file. `-` reads from stdin. |
| `unset KEY [...]` | Remove one or more. |

| Flag | |
|---|---|
| `--from-file <file>` | With `set`: read `KEY=VALUE` lines from a dotenv file, or from stdin with `-`. `KEY=VALUE` arguments on the same command win over the file. |
| `--sensitive` | With `set`: store every value write-only. It is never shown again, here or on the Settings page. |
| `--visible` | With `set`: store every value readable by the app's editors. |
| `--only-missing` | With `set`: fill only variables that are empty, and leave one that has a value as it is. |

```bash
toft env set DB_HOST=db.internal
toft env set API_TOKEN=s3cr3t --sensitive
toft env set --from-file .env.production
printf 'DB_PASSWORD=%s\n' "$DB_PASSWORD" | toft env set --from-file -
toft env set --from-file defaults.env --only-missing
toft env set OLD_TOKEN=                  # clears it
toft env unset LOG_LEVEL
toft restart                             # applies the change
toft env list
```

A value is taken as typed, split on the first `=`. Flags may go before or after
the variables. Piping values in with `--from-file -` keeps secrets out of your
shell history. A malformed line in the file is refused before anything is sent
(`invalid_env_file`), and names the line.

**A new variable is visible** unless you pass `--sensitive`. Without
`--sensitive` or `--visible`, a variable that already exists keeps its flag;
with either, every variable the command sets takes it. A sensitive value can be
made visible only by sending it again. A file that mixes secrets and settings
is easiest as two calls: the settings, then the secrets with `--sensitive`.

`KEY=` clears a variable in place: it stays on the app, empty, and `toft env
set` says it was cleared (`"cleared"` under `--json`). `toft env unset` removes
it. With `--only-missing`, only empty variables are filled, secret or not; one
that has a value is reported as kept
(`"kept"` under `--json`) and left alone, which is how to fill a new install
without overwriting what someone has tuned. A command that changed nothing says
so and promises no restart.

A name is letters, digits and underscores, and does not start with a digit.
Names the platform sets itself — `PORT`, `HOST`, `BASE_PATH`, `TMPDIR`,
`VIRTUAL_ENV`, `R_LIBS_SITE` and its `TOFT_*` variables — cannot be set here.
Both refusals exit 2 before anything is sent (`invalid_env_name`,
`reserved_env_name`).

**Do not set `NODE_ENV=production`.** An app variable reaches the build too,
where npm then skips devDependencies, and a Node build fails on the missing one
(`vite: command not found`). The platform already sets it for the running app.
`toft env set` accepts it but prints a warning on stderr (`warnings` under
`--json`); `toft env unset NODE_ENV` removes it.

The app reads its environment when it starts, so a change applies at the next
restart — run `toft restart` — and no redeploy is needed. A notebook, Quarto or R Markdown app is the
exception: it reads its environment when it is rendered, at deploy, so `toft
env set` says the next deploy (`toft redeploy`) applies the change to the page,
`--json` says `"redeploy_needed": true`, and a job sees it at its next start.

Under `--json`, `list` prints one variable per line, and gives each row's `value` whenever it is shown, `""` for
an empty one, and `"sensitive": true` with no value for a sensitive one. A
sensitive variable with no value — such as a secret
[`[env]`](../../../user/build/toft-toml/#env) in `toft.toml` declared that
nobody has set yet — prints as `KEY  not set` and
carries `"unset": true`.

`toft env set` touches only the variables it names and reads nothing first, so
it never sees a value it did not send and cannot undo someone else's change to
another variable. Either every variable in one command lands or none does.

Changing variables needs edit access to the app, or a deploy key with the
`deploy` scope. Without it, `list` shows names but not values, and `set` and
`unset` are refused with exit 3. A variable an administrator attached through a
credential cannot be set here; the refusal (`key_from_credential`) names the
credential that supplies it.

## `toft visibility`

```bash
toft visibility                    # print it
toft visibility authenticated      # change it
```

| Level | Who may open the app |
|---|---|
| `private` | Only people granted access. A new app starts here. |
| `authenticated` | Anybody signed in to this install. |
| `public` | Anybody, signed in or not. |

An install can refuse public apps; the refusal says so. `--json` returns `app`, `visibility` and `changed`.

## `toft hostname`

```bash
toft hostname                          # print the name, whether it is on, and the address
toft hostname reports.example.com      # record a name; not served until switched on
toft hostname --on                     # serve it; --off stops; --clear forgets it
```

Administrators only. Switching on or off rebuilds the running code at its new
address; the old address serves until that finishes, then redirects. `--json`
returns `app`, `hostname`, `hostname_enabled`, `public_url` and `changed`. See
[An app on its own hostname](../../../admin/apps/hostnames/).

## `toft models`

```bash
toft models                 # this directory's app
toft models sales-dash      # another app
```

The labels the app may call through Toft's model gateway — what its code names in
place of a model id — with the model each one calls now and its price per million
tokens. `default *` is the label every app can call. Empty means no model
connection is attached and switched on; an administrator attaches Amazon Bedrock
or OpenRouter on the app's Integrations tab. For the app's owners and editors; a
deploy key cannot read it. `--json` prints one object per label. See
[Calling a model](../../sdk/models/).

## `toft deployments`

| Subcommand | |
|---|---|
| `list` | Newest first. `*` marks the one serving. |
| `prune` | Delete every deployment except the serving one and those still needed. Asks first, and names each one it kept with the reason. |
| `delete <id>` | Delete one. Asks first. |

```bash
toft deployments delete 4f1a2b --yes   # a unique prefix is enough
```

A deleted deployment can no longer be rolled back to. The serving deployment, a
build still running, the deployment a rollback is returning to and one a job run
that has not finished will start from are never deleted: `prune` skips them and
prints a `kept <id>: <reason> — <remedy>` line for each (`kept` under `--json`),
and `delete <id>` on one of them is refused with the reason and what to do about
it — for a job's release, wait for the run or cancel it (`toft job wait`, `toft
job cancel`); the serving one is exit 3 (`deployment_protected`). An id that names
nothing exits 2. `list --json` prints one deployment per line, as the install
describes it, with `step_timings` as an object rather than a string holding
one. `prune` and `delete` print how many were
deleted and the space freed; `--yes` answers the confirmation.

### Deployment ids

Wherever a command takes a deployment id (`toft deployments delete`,
`toft rollback` and `toft logs --deploy`), a unique prefix of six or more
characters is enough. Each of these exits 2 with a code:

| Code | |
|---|---|
| `invalid_id` | Fewer than six characters. |
| `not_found` | No deployment of this app starts with it. |
| `ambiguous_id` | It starts several deployments; the message lists them. |

## `toft delete`

`toft delete <slug> --yes` deletes an app: every deployment, its environment
variables, schedules, grants and data. There is no undo.

The slug must be typed out, as `toft delete <slug>` or with `--app <slug>`. It
is never taken from `toft.toml`, `.toft.toml` or `TOFT_APP`, because a directory
being linked to an app is no reason to delete it. Without a terminal, `--yes` is
required.

## `toft job`

Jobs are declared in `toft.toml`; `toft job` operates them. A run id may be the
eight characters `toft job runs` prints.

| Subcommand | |
|---|---|
| `list` | The jobs this app declares: schedule and zone, parameters, effective timeout, memory and CPU with their source and how each is held, whether the schedule is paused, and where runs go. While the app is locked, each schedule reads *held by the app's lock* instead of a next firing (`held_by_lock` under `--json`). On a static app it says a static app runs no jobs. |
| `run` | With no job named: the jobs and their parameters, and how to run one. |
| `run <job>` | Start one and wait. The run's outcome is the exit code. |
| `rerun <runID>` | Run a finished run again, with the same parameters and the same instant it was for. Waits like `run`. A run still queued or running is refused with `run_still_open`. |
| `wait <runID>` | Wait for a run that has already started (by its schedule, the app, or an earlier `--no-wait`), with the same exit code as `run`. |
| `runs [job]` | Recent runs, of one job when named: status, who started it, when, and why it did not succeed, with the command to try next. |
| `runs <runID>` | One run in full: parameters, limits, peak memory, reason, and what to try next. |
| `logs <runID>` | What one run printed. |
| `cancel <runID>` | Stop a run that is still going. A run that already finished prints `already finished (<status>)` and exits 0; `--json` has `"changed": false`. |

| Flag | |
|---|---|
| `--param k=v` | A parameter. Repeatable. The install holds it to the job's declared type and choices and converts it, so `--param rows=500` arrives as a number. A required one left out is asked for when a terminal is attached. |
| `--for <time>` | The instant the run is for, e.g. `2026-10-06T03:00:00+01:00`; `2026-10-06` or `2026-10-06T03:00` are read as UTC. A time that names its offset keeps it: the run sees `TOFT_SCHEDULED_FOR=2026-10-06T03:00:00+01:00` as typed, and every read of the run says the same. |
| `--idempotency-key <k>` | Starts carrying the same key within 24 hours are one run: a repeat answers the first run, with `deduplicated: true`. The same key with a different job, parameters or `--for` exits 3 with `idempotency_key_reused`. |
| `--no-wait` | Start and return the run id. |
| `--follow` | Stream the run's log while waiting; with `logs`, keep reading until the run ends. `--logs` is the same. |
| `--timeout <d>` | How long to wait. Default: as long as it takes. Running out exits 1 with code `wait_timeout` (retryable) and the run carries on; the message names the `toft job wait` command that picks it up. |
| `--limit <n>` | With `runs`: how many. |
| `--json` | One document per line. A run that did not succeed prints the run, then the refusal. `runs` prints one run per line, and `logs` one log line per line, with `line` free of terminal escapes and `raw` as recorded when it had any. |

`run`, `rerun` and `wait` exit with the run's outcome: 0 for `succeeded`; 1 for
`failed`, `timed_out`, `out_of_memory`, `cancelled` or `skipped`, with the
state and its reason on the last line. An `out_of_memory` run's hint is for an
administrator to raise the job's memory on the app's Automation tab; a `memory`
key in `toft.toml` is refused. A full queue (`queue_full`) is 1 too:
try again later. A parameter the job refuses (`param_required`, `param_type`,
`param_choice`) or a job the app does not declare (`no_such_job`) is 2, with a
hint naming the command to fix it.

Nothing is retried for you; `toft job rerun` is how you try again, and the new
run records which one it repeats (`rerun_of`).

**Two identical `toft job run`s are two runs.** The one-minute duplicate check
the SDK applies (same person, same parameters) belongs to starts from the app
alone; from the CLI or Toft's Run button, only `--idempotency-key` makes a
repeat answer the first run. Every start's answer carries `deduplicated`, true or
false. Parameters over 64 KB are refused with `params_too_large`: put the data in
a store and pass its name.

Under `--json`, `list` prints one job per line, and gives a scheduled job's `schedule` as the bare cron
expression with `timezone` beside it (`UTC` when none is declared), and every
row carries `expect_within_sec` and `expect_within` (such as `"26h"`), `null`
when the job declares none.

A timeout prints with every unit it has: `90s` shows as `1m30s`, not `1m`.

A run document's `logs_url` is the path your credential opens:
`/api/v1/apps/<app-id>/job-runs/<id>/logs`, which `toft job logs` reads. The
same run read through the SDK, with the app's own token, names
`/api/v1/app/job-runs/<id>/logs` for the same log.

`toft task` is gone. It exits 2 with `removed_command` and points at
`[jobs.<name>]` in `toft.toml`. See [Jobs](../../sdk/jobs/).

## `toft store`

Files in the [storage hub](../../../user/data/app-storage/), from outside the platform — a laptop, a CI job, a script on another server — with a Toft key and a grant, never a cloud credential.

`<store>` is any storage's name: every object store, and every **volume** on an install without a cluster, which is a folder on the Toft host. On a cluster, an S3 Files volume works too; an EFS or Azure Files volume does not, because only an app that mounts it can reach its files.

| Subcommand | |
|---|---|
| `ls` | What you can reach, and at what level. |
| `ls [-r] <store>[/<folder>]` | One level: folders, then files. `-r` lists everything beneath. |
| `cp [-r] <from> <to>` | Copy a file, or with `-r` a folder's contents, up, down or between stores. The store side is `toft://<store>/<path>`. |
| `mv [-r] <from> <to>` | Move or rename: copy, then delete each source once its copy has landed. Needs `full` at the source and `write` at the destination; without them it is refused before anything is copied (exit 3). |
| `mkdir <store>/<folder>` | Create an empty folder. |
| `rm [-r] <store>/<name>` | Delete a file, or with `-r` a folder and everything in it. Needs full access. `rm <store> <name>` also works. |
| `put <store> <file>` | Upload one file. `--as <name>` stores it under another name. |
| `get <store>/<name>` | Download one file. `get <store> <name>` also works. `-o`, `--out <file>` names the local file (`-o -` writes the file to stdout); `--force` replaces one that exists. |

```bash
toft store cp -r ./out toft://reports/2026/march/     # upload a folder's contents
toft store cp -r toft://reports/2026/ ./reports        # download a folder
toft store mv toft://reports/draft.csv toft://reports/final.csv
toft store rm -r --yes reports/2025/
```

Flags for the tree commands: `-j <n>` transfers at once (default 4; below 1 exits 2 `invalid_jobs`), `--force`
to let a download replace local files (otherwise it refuses before transferring
anything), and `--yes` to answer the confirmation `rm` and a local-to-store `mv`
ask for. A folder exists while something is in it; `mkdir` writes an empty
marker so an empty folder stays. An upload writes markers only for empty local
directories, and `cp -r` copies no marker of a folder that holds something.
`rm -r` empties a folder in one run, host storage included. A move that fails partway leaves both copies of
what it had not finished, never neither. A copy between two store paths passes
through your machine.

Every path `toft store` prints is written `toft://<store>/<path>`, and every
subcommand takes that form back, so you can copy any line into the next command.
`<store>/<path>` works too. For `cp` and `mv` with `toft://` on neither side, it
is read as a store only when nothing in the working directory has the store's
name: a local folder of that name wins. Write `toft://` to mean the store.
Flags can go before or after the arguments. `ls <store> --json` returns
`{"folders": [...], "objects": [...]}`, with `-r` too; `ls --json` with no store
named prints one store per line.

A **partitioned** store takes uploads only inside the folders that apps are
attached to. `toft store ls` lists those folders under the store, or says none
is attached yet; an upload anywhere else is refused (exit 3).

| Access level | Allows |
|---|---|
| `read` | Download and list. |
| `write` | Upload new files; never replace. |
| `full` | Also replace and delete. |

`rm`, `cp` and `mv` look the store and the source up before anything moves or
anything is asked, so a store you cannot reach or a file that isn't there exits
2 (`not_found`) with nothing transferred, rather than asking for `--yes` — with
`-r` as without it. A
folder where a file was wanted exits 2 (`is_a_folder`) — `get` of a folder, and
`cp`, `mv` or `rm` of one without `-r`, with or without the trailing slash —
and `ls` of a file's path exits 2 (`is_an_object`). The
same goes for `ls`, `get` and `put` on a store that names nothing you can reach,
and `get` of a file that isn't there. `toft://` with no store is exit 2
`no_store`, and `get -o - --json` is exit 2 `conflicting_flags`, since both want
stdout. A refusal — your access level, or a partitioned store's folders — exits
3. That includes `put` onto a name that already exists when your access is
`write`.

`put` below `write` and `rm` below `full` exit 3 `insufficient_access`, with a
hint, as `mv` does.

A copy of several files in which every item was refused for the same reason is
that refusal, with its exit code and `code`: copying one file onto an existing
name at `write` exits 3 with `already_exists`, as `put` does. A batch that
partly failed exits 1 with "n of m failed" (`partial_failure`). Under `--json`,
a batch prints one document per item, and a failed item carries its own `code`
and `bytes: 0`; a local file that cannot be read is `unreadable_file`. `rm -r
--json` does the same: one `{object, bytes, deleted}` document per item, with
`error` and `code` on one that failed. When the store paces you (host storage
takes four transfers per person at once), `cp`, `mv` and `rm -r` back off and
retry, so a higher `-j` slows down rather than fails; an item that still fails
carries `store_busy`.

A `toft store` grant lets you move files. It does not let you attach the store
to an app: that needs a delegation from an administrator — see
[`[[storage]]`](../../../user/build/toft-toml/#storage).

Transfers go straight to the object store: an unreachable bucket is exit 4
naming that host. Deploy keys cannot use `toft store`.

## `toft sdk`

`toft sdk vendor` writes the install's SDK into this directory. Flags:
`--lang <go|python|node|r>`, `--dir <path>` (default `.toft`). Under `--json`,
`sdk_version` is the version the SDK declares and `install_version` the
install's. See [Vendoring it](../../sdk/vendoring/).

## `toft api`

`toft api <method> <path>`, for anything without a verb. `GET`, `POST`, `PATCH`,
`PUT` or `DELETE`, with the stored credential, which is never printed.

```bash
toft api GET apps                                   # same as /api/v1/apps
toft api PATCH /api/v1/apps/<id> --data @patch.json
cat body.json | toft api POST /api/v1/apps/<id>/job-runs --data @-
```

`--data` takes inline JSON, `@file`, or `@-` for stdin. A path without a leading
slash is relative to `/api/v1/`. The response body goes to stdout as the install
sent it, a refusal's included: the exit code is still non-zero, and no second
`--json` document is added, so the install's `code` and `hint` are on stdout
either way.

It exits by the same rules as every other command:

| Exit | Meaning |
|---|---|
| 2 | No route matches the path (`route_not_found`), the route does not take that method (`method_not_allowed`), a 404, a 400, or a 409 `name_taken`. |
| 3 | Credential or permission refused, or any other 409: the app's state refused. |
| 4 | Install unreachable, including a proxy's 502, 503 or 504 page while the install restarts. |
| 1 | Anything else: a 5xx, a 422, or a 409 that means "wait", such as `deploy_queued` or `already_running`. Read the body's `code`. |

:::tip[Windows]
Git Bash rewrites arguments that start with `/` into Windows paths. Use the
relative form, `toft api GET apps`, or set `MSYS_NO_PATHCONV=1`.
:::

Prefer a real verb where one exists: it validates, confirms and explains.
Environment variables, visibility and old deployments have their own commands
now: [`env`](#toft-env), [`visibility`](#toft-visibility) and
[`deployments`](#toft-deployments). Tags are still reached through `toft api`.

A refusal's body always carries `error`, `code` and `retryable`, and `hint` when
there is a next step worth naming. See
[Errors as JSON](../exit-codes/#errors-as-json).

## `toft whoami`

Who this credential is and what the install will let it do, in one call. Run it
before the first deploy instead of learning each limit from a refusal.

```
$ toft whoami
ana@example.com  publisher  on https://toft.example.com
  credential    api_key laptop · full scope · does not expire
  create apps   yes
  uploads       allowed
  public apps   not allowed
  jobs          allowed
  new apps run  shared
  node          22, 20, 18
  python        3.13, 3.12, 3.11
Install 0.9.6.
```

It shows the credential's kind (`api_key` for a personal key, `deploy_key`, or
`session`), its name, scope and expiry; whether you can create
apps (a read-scoped key never can, and says `create apps no`); whether the install takes uploaded bundles, allows public apps and can run
jobs; and the language versions a new app is checked against. A deploy key can
run it. `--json` returns the install's answer under `capabilities`, beside
`install_url` and, for a person's credential, `user`.

## `toft skill`

Prints an [agent skill](../agents/) built into this `toft` binary, so the
instructions always match the commands it has. Needs no install and no
credential.

```bash
toft skill                                                # list them
toft skill toft-cli > ~/.claude/skills/toft-cli/SKILL.md
toft skill toft-sdk > ~/.claude/skills/toft-sdk/SKILL.md
```

`--json` prints one name per line, or `{name, content}` for one skill.

`toft skill install` installs both for your coding agents: it writes a short
`SKILL.md` for each into `~/.claude/skills` and `~/.agents/skills`, for
whichever of `~/.claude` and `~/.agents` exists, telling the agent to run `toft
skill <name>` — so the instructions always match the `toft` on your path.
`--dir <folder>` writes into that skills folder instead, such as
`.claude/skills` for one project. With neither folder present and no `--dir`,
it exits 2 `no_agent_folder` and installs nothing.
