# Operations: the uniac CLI

For release 0.3.53. `uniac <command> -h` prints a command's usage. Complete
contracts: [Uniac CLI](https://docs.uniac.ai/cli/overview.md),
[Output and errors](https://docs.uniac.ai/cli/output.md),
[Authentication](https://docs.uniac.ai/cli/authentication.md).

Contents: [commands](#commands),
[which project a command acts on](#which-project-a-command-acts-on),
[credentials](#credentials), [API tokens](#api-tokens),
[deploying](#deploying), [deleting](#deleting),
[reading `uniac status`](#reading-uniac-status), [exit codes](#exit-codes).

## Commands

`npm install -g @uniac/cli` installs it, with Node 18 or later.

| Command | Use |
|---|---|
| `uniac init` | Asks for a name and writes a starter `uniac.yaml` for one prebuilt image. |
| `uniac plan [--json]` | Validates the file and lists what a deploy covers. |
| `uniac project create <name>` | Makes a project. The name is lowercase letters, digits and dashes, and starts with a letter. |
| `uniac project list` | Prints each project's name, slug and time of creation, and which one the directory is linked to. |
| `uniac link <name-or-slug>` | Binds the directory to a project. |
| `uniac deploy` | Deploys every declaration of the project. |
| `uniac status [<service>]` | Prints what runs: versions, instances, addresses; without a service, also the project's volumes. |
| `uniac logs <service>` | Prints each instance's current run, each line after `[<instance>]`. `--tail <n>`, `--since <RFC 3339>`, `--timestamps`, `--instance <key>`, `--previous`; `-f` follows until interrupted, so an agent bounds it. |
| `uniac exec <service> -- <command>` | Runs one command in an instance. `-i` sends stdin. |
| `uniac exec -it <service> -- sh` | Opens a terminal. It needs one on the CLI's own stdin. |
| `uniac env <service>` | Prints the service's variables as declared. `uniac env set <service> NAME=value` and `uniac env unset <service> NAME`, each with one or more, [change them](../SKILL.md#behaviors-to-plan-for) without a build. [Details](https://docs.uniac.ai/cli/overview.md#reading-and-changing-variables) |
| `uniac usage [--month <YYYY-MM>] [--project <name>]` | Prints what usage cost, by category and project, or by service, and the credit left. |
| `uniac service delete`, `volume delete`, `project delete` | [Deleting](#deleting). |
| `uniac domain …`, `route …`, `approval list` | [Domains, routes and DNS records](domains.md). |
| `uniac auth login`, `status`, `token`, `logout` | [Credentials](#credentials). |
| `uniac token create`, `list`, `delete` | [API tokens](#api-tokens). |

## Which project a command acts on

Commands find the local project from the current directory or `--dir`
(`link` takes `-C`): the nearest `uniac.yaml`, or the workspace that includes
it. The project they act on is then:

1. the one `UNIAC_PROJECT_URL` names, by its gateway URL or slug, as in CI, or
   for one deploy to another project, such as staging, that leaves the link as
   it is: `UNIAC_PROJECT_URL=<slug> uniac deploy`;
2. else the one in `.uniac/deploy.json` at the project's root, which
   `uniac link` writes;
3. else, for `deploy` alone, the one a person picks from a list, which is then
   saved. Without a terminal, link first: `uniac project list` prints the names
   and slugs.

`project`, `usage`, `domain`, `approval` and `token` act on the account and work
from any directory. `UNIAC_PLATFORM_URL` selects another platform than
`https://api.uniac.ai`.

## Credentials

`uniac auth login` stores a session for the platform in `~/.uniac/auth.json`.
It prints a link for the user to open and waits five minutes; `--no-browser`
only prints the link. `UNIAC_ACCESS_TOKEN` is used first when it is set.
`uniac auth status` says when the token in it and the session end, and whether
the platform accepts each; an expired session needs a new login.
`uniac auth token` prints the credential itself, so keep its output out of logs.
After `uniac auth logout`, a login's token stays valid until it expires.

## API tokens

An [API token](https://docs.uniac.ai/cli/authentication.md#api-tokens) in
`UNIAC_ACCESS_TOKEN` signs in CI, or an agent that runs without the user, with CLI
0.3.52 or later. It acts for the whole account, on every project, until it ends or
is deleted. With `UNIAC_PROJECT_URL` naming the project, a deploy needs neither
login nor link.

- **Create it once for each place that uses it, and name it after that place.**
  Every run there uses the same token. `uniac token list` prints each one's name,
  when it ends and what created it.
- **Never print it.** `uniac token create <name>` writes the token alone to stdout,
  once. Left there, it lands in your transcript, so hand it on in the same
  command, and only if `create` succeeded:
  `token=$(uniac token create ci) && echo "$token" | gh secret set UNIAC_ACCESS_TOKEN`.
  A plain pipe from `create` stores an empty secret when `create` fails. Uniac
  keeps no copy: delete a lost token and create another.
- **It lasts 90 days.** `--expires 30d` gives another number of days, and
  `--expires never` no end.
- **Some things it leaves to the user:** `uniac domain auto-renew`, which takes a
  login or the dashboard; and, as with a login, approving a purchase and changing
  billing or payments, in the dashboard.
- **Delete one that leaked or has no more use** with
  `uniac token delete <name-or-id>`, and `--silent` without a terminal. It stops
  working at once; a log or a terminal that it already has open can last a while
  longer. The tokens it created stay until they are deleted too.

## Deploying

The stages are `plan`, `link`, `routes`, `build`, then per service
`push`, `submit` and `observe`. A service is submitted once the services it
references have settled. `.dockerignore` filters a build's context, and
private images are pulled with the local Docker credentials.

A failure, an interruption or the five-minute limit stops what is left to
submit, and work the platform accepted goes on. Each service's `release` block
says where it got to:

| Outcome | Meaning |
|---|---|
| `accepted`, `applied in place` | The platform is making, or has made, the change. |
| `unchanged` | It already ran this declaration. |
| `rejected` | Refused; the message says why. |
| `not attempted` | Never submitted. |
| `acceptance unconfirmed` | The answer was lost. Read `uniac status` before deploying again. |

## Deleting

| Command | Effect |
|---|---|
| `uniac service delete <name>` | Removes the service and its address. Its volume stays, unbound. |
| `uniac volume delete <service>.<name>` | Destroys the volume's data. Refused while a service is bound to it. |
| `uniac project delete <name>` | Destroys the project: services, routes, and every volume with its data. The account's domains stay. The name is free again once the platform has finished. |

Each asks for the typed name. Without a terminal it needs `--silent`
([when to pass it](../SKILL.md#behaviors-to-plan-for)), else it exits 2 and
deletes nothing. The first two wait up to five minutes; a deletion that
takes longer goes on.

## Reading `uniac status`

- `service <name> v<N>` is a service and its newest version, which can still
  be in progress while earlier versions' instances serve. Without `v<N>`, or
  with a `state unread` warning after a deploy, its state was not read: run
  `uniac status <service>`.
- `status … (1/2)` is replicas observed out of replicas in effect.
- `instance 5b1e0f8c-3d2a-… healthy, started …`: its key and
  [state](platform.md#instances), then the
  [reason](https://docs.uniac.ai/cli/output.md#instance-reasons), if any, as in
  `starting: no node has room for it`.
- `endpoint http https://… → :8080`: the public address, then the application's
  port.
- `deploying` is a change in progress, and `hold` a reason of the platform's for
  not finishing one, such as
  [no credit](../SKILL.md#when-the-credit-runs-out).
- `volume` blocks give size and state: `bound to <service>`, `available` (no
  service, data intact), `provisioning`, `releasing` or `deleting`.

A missing row means that the fact was not read, not that it is absent.

## Exit codes

| Code | Meaning, and what to do |
|---|---|
| 2 `usage` | Wrong invocation, or a delete that was not confirmed. Nothing happened. |
| 3 `auth` | No valid credential. The user runs `uniac auth login`. An API token that is refused is unknown, deleted or past its end: set another in `UNIAC_ACCESS_TOKEN`. |
| 4 `not_linked` | No project bound, or it no longer matches. Link it. |
| 5 `manifest` | `uniac.yaml` is invalid, or a build directory or Dockerfile is missing. `uniac plan` shows the same and exits 1. |
| 6 `build` | Docker is not running, or a pull or build failed. |
| 7 `push` | The image upload failed. With `404 Not Found`, [update the CLI](../SKILL.md#an-outdated-cli-skill-or-file). |
| 8 `deploy_failed` | The platform refused the request, or a newer deploy superseded the change. The message says why. |
| 9 `unreachable` | The platform did not answer. Try again. |
| 10 `pending` | Still in progress after five minutes. If `uniac status` shows the instances `failed` or `unhealthy`, the containers do not start or keep exiting: read `uniac logs <service>`, then deploy a fix. Otherwise watch `uniac status`, then deploy again for the services `not attempted`. |
| 70 `internal` | Anything else. |

`uniac exec` exits with its command's own code, and like `docker exec` with 125
when the CLI or the platform failed, 126 when the program is not executable, 127
when it is not found and 130 when interrupted; a line on stderr tells the CLI's
own from the command's. Running it again runs the command again, and even a
refused one may have started: before repeating one that changes data, check what
it did. A service with several instances needs `--instance`.
