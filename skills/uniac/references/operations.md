# Operations: the uniac CLI

Commands, destination selection, output and exit codes, compressed. Complete
contracts: [Uniac CLI](https://docs.uniac.ai/cli/overview.md),
[Authentication](https://docs.uniac.ai/cli/authentication.md),
[Output and errors](https://docs.uniac.ai/cli/output.md),
[Set up Uniac for your agent](https://docs.uniac.ai/setup.md).

## Install

`npm install -g @uniac/cli` (Node 18+), or `npx -y @uniac/cli …` without
installing. `uniac version` prints version, commit and build time, and
`uniac deploy` takes 0.3.43 or later. This skill describes release 0.3.45.

## Commands

| Command | What it does | Needs |
|---|---|---|
| `uniac init` | Writes a starter `uniac.yaml` (a prebuilt-image definition `<name>-definition` and its deployment declaration `<name>`) after prompting for the service name; refuses if one exists. | Nothing |
| `uniac plan [--json] [--full] [--dir <path>]` | Validates the description and previews every deployment, then lists the declared routes (`Routes`, hostnames `→ <service>:<port>`) and, read with the account's credentials, each domain they name that the account does not have, once; without credentials it says it did not read them. `--json` prints `{project, digest, deployable, declarations}`. | Nothing; credentials to read the account's domains |
| `uniac project create <name>` | Creates a project on the account; prints name and slug. | Credentials |
| `uniac link [-C <path>] [name-or-slug]` | Binds the local project to a remote one in `.uniac/deploy.json`; an exact slug or unique name skips the picker. | Credentials |
| `uniac deploy [--dir <path>]` | Plans, applies declared routes, builds or pulls images with local Docker (`linux/amd64`), pushes each image and names it by its digest, submits every declaration, polls each service's task, when the platform returns one, until it succeeds or fails, up to five minutes. | Credentials, Docker |
| `uniac status [--dir <path>] [service]` | Reads the linked project's state; whole-project status also lists volumes. | Credentials, binding |
| `uniac logs <service> [--instance <id>] [-f] [--previous] [--tail <n>] [--since <time>] [--timestamps] [--dir <path>]` | Prints what the service's instances write, each line prefixed with its instance; `-f` follows them until interrupted. | Credentials, binding |
| `uniac exec <service> [--instance <id>] [-i] [--dir <path>] -- <command> [<arg>...]` | Runs one command in a running instance, prints its stdout and stderr, and exits with its exit code. | Credentials, binding |
| `uniac exec -it <service> [--instance <id>] [--dir <path>] -- <command> [<arg>...]` | Runs the command in a terminal in a running instance, connected to the CLI's own, and exits with its exit code. | Credentials, binding, a terminal |
| `uniac service delete <name> [--dir <path>] [--silent]` | Deletes a service and waits until the platform has removed it (five-minute deadline); its volume is unbound and keeps its data. | Credentials, binding |
| `uniac volume delete <name> [--dir <path>] [--silent]` | Deletes a volume no service is bound to, and its data, and waits until the platform has removed it (five-minute deadline); `<name>` is `<service>.<volume>` as `status` lists it. | Credentials, binding |
| `uniac project delete <name> [--silent]` | Deletes a project with its services, endpoints and every volume and its data, unbound ones included; returns once the platform accepts the deletion. | Credentials |
| `uniac usage [--month <YYYY-MM>] [--project <name>]` | Prints what the account's usage cost in the current month, or `--month` one of its 24 most recent: total, categories (CPU, Memory, Network, Volume) and projects; `--project` prints that project's categories and a row per service. Changes nothing. | Credentials |
| `uniac domain buy <name>` | Starts the purchase of a name; prints its block once the price is read (up to 90 seconds), awaiting a person's approval from the bell in the dashboard. | Credentials |
| `uniac domain add <name>` | Adds a name the user's own DNS provider runs, at or under a registrable domain; prints its block with a `publish` row per record once the edge lists them (up to 90 seconds; the edge's registration takes about a minute). | Credentials |
| `uniac domain search <label> [--page <token>]` | Asks the registrar now which names the label can be bought under, 50 sold top-level domains at a time, `com`, `net`, `org`, `dev`, `app`, `io`, `co` and `xyz` first where sold, then name order: one line per name with its first-year and renewal prices, then the count and, while more remain, the command for the next batch. Leaves out a name that is taken, premium or under a trademark claim. Changes nothing. | Credentials |
| `uniac domain check <name>` | Checks the name at the registrar now: `available` with its one-year price and today's renewal price, or `unavailable` with `taken`, `premium` or `trademark_claim`. Changes nothing. | Credentials |
| `uniac domain tlds` | Lists the sold top-level domains and a standard name's prices under each. Changes nothing. | Credentials |
| `uniac domain list` | Prints the account's domains: each phase with its price, expiry or failure, its registration date, whether Uniac's edge serves it, the next step, and an added domain's records to publish. Changes nothing. | Credentials |
| `uniac domain retry <name>` | Starts a new purchase of a domain whose purchase failed; it waits for a person's approval again. | Credentials |
| `uniac domain auto-renew <name> on\|off` | Turns an active domain's yearly renewal on or off; off, it expires at the end of its registration, and a renewal already charged completes. | Credentials |
| `uniac domain delete <name> [--silent]` | Deletes an added domain in any phase, or a bought one that is `unavailable`, `declined`, `payment_failed` or `expired`, with its DNS records. | Credentials |
| `uniac domain records <name>` | Prints a bought domain's DNS records, each with its id, what it sets and its phase; for an added domain, says its records are at its DNS provider (exit 8). Changes nothing. | Credentials |
| `uniac domain record-add <name> <type> <host> <value> [--priority <n>]` | Adds an `MX`, `TXT` or `CNAME` record to a bought domain; written at the registrar once the domain is active. | Credentials |
| `uniac domain record-remove <name> <id> [--silent]` | Removes the record with that id from the bought domain. | Credentials |
| `uniac route list [--dir <path>]` | Prints the linked project's routes: domain, service and port, and each hostname's phase, with `purge pending` while a purge of it is pending. Changes nothing. | Credentials, binding |
| `uniac route purge <name> [--dir <path>]` | Purges what the edge's cache holds of each hostname the route holds, and prints the route with each `purge pending`; returns at once. `uniac route list` shows each `purge pending` until the cache holds nothing of it from before. | Credentials, binding |
| `uniac route delete <name> [--dir <path>] [--silent]` | Deletes a route at once; its hostnames stop being served. | Credentials, binding |
| `uniac approval list [--phase pending\|approved\|declined]` | Prints the account's approvals, newest first, and their decisions. Changes nothing; a person decides each at https://uniac.ai/approvals. | Credentials |
| `uniac auth login \| status \| token \| logout` | Browser sign-in; stored sessions and expiry; the selected credential; remove stored sessions. | — |

Flags may precede or follow the positional argument; a surplus argument is a
usage error. `-h` on any command prints its usage. The dashboard sets replica
counts and changes public endpoints
([Dashboard and removal](https://docs.uniac.ai/resources/service.md#dashboard-and-removal)).

## Which project a command targets

- `plan`, `deploy`, `link`, `status`, `logs`, `exec`, the `route` commands
  and the service and volume deletes find the local project from the current
  directory: a containing `workspace` root, else the
  nearest `uniac.yaml`. Above the project, only a `uniac.yaml` that declares
  `workspace` counts. A binding found below the root is an error.
- `.uniac/deploy.json` holds `project_name`, `project_slug`, `gateway_url`,
  `platform_url`; workspace packages share the root binding.
- `UNIAC_PROJECT_URL` (a gateway URL or slug) replaces the binding as the
  destination of `deploy`, `status`, `logs`, `exec`, the `route` commands
  and the service and volume deletes: the
  CLI finds the project in the account's project list, so `deploy` waits for its services and `status`
  reads it. A value naming no project on the account fails with
  `not_linked`: exit 4, or 125 from `exec`.
- `UNIAC_PLATFORM_URL` selects the platform API origin (default
  `https://api.uniac.ai`) for `project create`, `project delete`, `usage`,
  `domain`, `approval`, `link` and `auth`; a linked `deploy`, `status`,
  `logs`, `exec` or `route` command uses the binding's origin and fails on a
  conflict.
- Before image work, `deploy` checks the credential and that the bound
  project still matches by name, slug and gateway.

## Credentials

- `uniac auth login [--no-browser] [--manual] [--host <host>]` obtains a token
  through the website (account creation included), checks it with the
  platform, and stores it in `~/.uniac/auth.json` (mode 0600), one session per
  platform. A platform accepts only its own sign-in website's tokens; one it
  rejects fails the login and keeps the stored session. It waits up to five
  minutes for the browser redirect.
- Selection order: a nonempty `UNIAC_ACCESS_TOKEN`, else the stored session
  for the addressed platform. A stored token stops being used 60 seconds
  before its expiry; `uniac auth login` stores a new one.
- `auth status` prints each stored session's platform, issuer, identity and
  expiry, and whether that platform accepts it (expired sessions are not
  checked); it exits 1 when a platform rejects its session. `auth token`
  prints the selected credential; `logout` removes the
  stored sessions from this machine, and tokens already issued, including one
  set as `UNIAC_ACCESS_TOKEN`, stay valid at the platform until they expire.

## What `deploy` does, in order

`plan` → `link` (credential and project check) → `routes`, when the
project declares any (described below) → `build` (shared image work;
services sharing a source share the build) → `push <service>` →
`submit <service>` (`accepted`, `applied in place` or `unchanged`) →
`observe <service>`, when the submission returned a task (poll every two
seconds, five-minute deadline), in reference order: a service is submitted after the
declared services it references have settled, and services with no reference
between them are submitted together before any is awaited. Failure,
interruption or the five-minute deadline stops new local work, so services
after it in reference order are not attempted, and accepted remote work
continues; to return to an
earlier release, deploy that release's sources or images again.
A local release record is written under `~/.uniac/store` (`UNIAC_STORE_DIR`).

The `routes` step runs before any image work:

1. If the platform does not serve routes on the project, `deploy` exits 8
   before applying anything.
2. Each declared route is created when absent, updated when its domain,
   hostnames, service or port differ, and otherwise left alone. The
   account's domains are read, and a route whose domain the account does
   not have gets a `next` row naming `uniac domain buy` and
   `uniac domain add`.
3. Nothing is deleted, and nothing waits on a hostname. A refusal (a quota)
   exits 8 before the build, and what was applied before it stays.
4. After the release, each declared route is read again and printed with
   where it stands.

[Planning and deployment](https://docs.uniac.ai/cli/overview.md#planning-and-deployment).

## Deleting

- In a terminal, `service delete`, `volume delete`, `route delete`,
  `project delete` and `domain delete` show what they delete and ask for the
  typed name, and `domain record-remove` for the domain's name; another
  answer deletes nothing (exit 2). `--silent` skips the question and changes nothing else. Without a
  terminal, `--silent` is required, or the command exits 2 before any request.
- `service delete` and `volume delete` poll until what they delete is gone;
  after the deadline (exit 10) or an interruption the platform continues the
  deletion, and `uniac status` shows the service as `terminating` or the
  volume as `deleting`. A volume is gone once its storage is released. The
  platform refuses to delete a volume a service is bound to (exit 8).
- `project delete` returns once the platform accepts the deletion; the
  platform then removes the services, endpoints and volumes, and
  `project create` accepts the name again once it has. A repeated
  `project delete` finds no project of that name (exit 8). A directory linked
  to the deleted project keeps its binding, and `deploy` and `status` there
  exit 4 until `uniac link` selects another project. An agent deletes a
  project only when its user asks for it.
- `route delete` returns once the route is deleted: its hostnames stop being
  served at once. A deploy that declares the route creates it again.
- `domain delete` removes an added domain in any phase, and the account's
  claim ends at once; its routes' hostnames read `refused` or pass to a more
  specific domain covering them. It removes a bought domain and its DNS
  records at once; routes naming it stay, their hostnames `refused`. The
  platform refuses a bought domain's other phases with its reason (exit 8):
  an active one is let go with `uniac domain auto-renew <name> off` and
  deleted once `expired`. `domain record-remove` takes the record out of
  every read at once, and off the registrar after.
- Success prints `Deleted service <name> from project <project>.` (plus the
  kept volume), `Deleted volume <name> and its data from project <project>.`,
  `Deleted route <name> from project <project>. Its hostnames stop being
  served: <hostnames>.`, `Deleted domain <name>, which was <phase>.`, `Removed <record> from
  <domain>; the registrar's entry is removed after.`, or `Deleted project <name>.` and that the platform
  finishes removing its services, endpoints and volumes; failure prints the
  `status` error block.
  [Deleting services, volumes and projects](https://docs.uniac.ai/cli/overview.md#deleting-services-volumes-and-projects).

## Reading logs

- stdout gets `[<instance>] <line>` for every line, stdout or stderr alike;
  `<instance>` is the first 8 characters of the instance's key, more where
  two of the service's instances share them. The pruned-output notice
  (`earlier output was pruned before it could be read`), `Service <name> has
  no instances.` (exit 0) and error blocks go to stderr.
- Without `-f`: each instance's current run, one instance after another in
  key order, then exit. `--previous` reads the run before it (not with `-f`;
  an instance without one fails, exit 8). `--tail <n>` (0–100000) and
  `--since <RFC 3339>` narrow each run. `--instance` takes a key or a start
  of one that no other instance shares. `--timestamps` begins each line with
  its received time, RFC 3339 UTC to the second
  (`2026-11-03T14:02:07Z [5b1e0f8c] …`); a line kept in parts takes its first
  part's time.
- `-f` follows the instances the service has when it starts, at once, across
  restarts. The platform ends a followed read every five minutes and the CLI
  resumes it without losing or repeating a line, as after a dropped
  connection; a moved instance continues on its new node, a removed one's
  output ends, and an instance whose logs stay unavailable through five
  minutes of retries exits 9. An expired credential ends it with exit 3.
  Interrupting exits 0.
- An account holds 10 open reads and an instance 4, one per instance being
  read; beyond that the read fails (exit 8) naming the limit.
- One instance's failure prints its error block and the others go on; the
  exit code is the first failed instance's.
  [Reading logs](https://docs.uniac.ai/cli/overview.md#reading-logs),
  [Log output](https://docs.uniac.ai/cli/output.md#log-output).

## Running a command

- Everything after `--` is the argument list, run without a shell
  (`-- sh -c '…'` for one) or a terminal; arguments must be valid UTF-8. The
  command's stdout and stderr go to the CLI's, byte for byte.
- One instance runs it there. Several need `--instance` (a key or a unique
  start of one); without it nothing runs (exit 125) and the message lists
  the instances' short forms. A service without instances exits 125 too.
- `-i` sends the CLI's stdin, read to its end, at most 1 MiB (more exits 125
  before any request). The platform stops the command 120 s after it starts.
  At that timeout or an interrupt the platform stops the command's own
  process (SIGTERM, then SIGKILL 5 s later); the rest of a shell's pipeline
  or script and its background processes keep running.
- Exit: the command's own code; 125 for a CLI or platform failure (usage, no
  linked project or no usable credential, a description error, no instance
  chosen, a refusal, a cut stream, `the process could not be started`, an
  unobserved exit status); 126 not executable; 127 not found (not on `PATH`,
  no such file, or a missing `#!` interpreter); 130 on SIGINT or SIGTERM. A
  command can exit with these codes too; each of the CLI's own except 130
  also writes on stderr.
- One stderr line each: `uniac exec: <start failure>`,
  `… the platform stopped the command at its timeout`, `… the instance's
  container stopped while the command ran` (the code is then the command's
  status, such as 143 after SIGTERM; `; its exit status was not observed` and
  125 when the platform did not observe it), and `… output truncated: the
  command wrote <n> bytes to stdout and <m> to stderr, more than the platform
  sends` (past 16 MiB; the code is unchanged).
- Refusals print the `status` error block, never `retryable`: the instance is
  not running (its state named), 4 open execs on the account or 2 on the
  instance (the limit named), or the platform cannot run it now, which can
  follow a command that started and was stopped. Each run executes the
  command again.
  [Running a command](https://docs.uniac.ai/cli/overview.md#running-a-command),
  [Exec output](https://docs.uniac.ai/cli/output.md#exec-output).
- `-it` (`-t` requires `-i`) runs the command in a terminal connected to the
  CLI's own: the CLI's stdin must be a terminal, and the command holds at
  most 512 bytes (each checked before any request, exit 125 with
  `uniac exec: -t requires -i`, `… -t requires a terminal on standard input`
  or `… the command is over 512 bytes, the most a terminal takes`). The
  CLI's terminal is raw once the connection is open, so Ctrl-C goes to the
  program, and its window size follows. The terminal ends when the program
  exits (its code is the CLI's), after 15 minutes without input, at 1 hour,
  or with the instance's container; each of the last three writes
  `uniac exec: the terminal ended after 15 minutes without input`, `… the
  terminal ended at its 1-hour limit` or `… the terminal ended because the
  instance's container stopped`. A connection that closes first writes
  `uniac exec: the connection closed before the terminal ended, and the
  platform stopped its program` and exits 125. 130 is SIGINT or SIGTERM sent
  to the CLI itself. Refusals print the error block, as an exec's do, with
  caps of 4 open terminals per account and 2 per instance.
  [In a terminal](https://docs.uniac.ai/cli/overview.md#in-a-terminal).

## Output

- `deploy` and `status` print text reports to stdout. Progress goes to
  stderr (`UNIAC_PROGRESS=1` plain lines, `0` off).
- Report rows: `project`, `platform` (shown for platforms other than production), `root`,
  `service <name> [v<N>]`, `status <state> (observed/effective)` (the counts
  when the observed count is reported), `kind`, `size <N> vCPU, <M> MiB`,
  `lifecycle`, `deploying`, `replicas <N> requested`, `instance <short>
  <status>` (one per instance, `<short>` being the start of its key that
  `uniac logs` prefixes lines with, then `, started <RFC 3339 UTC>` once its
  container started; none for a service without instances), `endpoint <type>
  <address> → :<container port>`, `volume <name> at <path>`, `hold`,
  `warning`; `deploy` and whole-project `status` add the project's `volume`
  blocks, unbound volumes included, with `size <N>GiB` (while a growth is
  pending, `<N>GiB, growing to <M>GiB since <RFC 3339 UTC>`, the time when
  the platform recorded it) and `state` (`bound to <service>`,
  `available (no service is bound; data intact)`, `provisioning`,
  `releasing`, `deleting`).
- `usage` prints `month <YYYY-MM>` (`(current)` for this month), `priced
  through <RFC 3339 UTC>` and `total`, then a `Category` table (quantity:
  CPU in vCPU·h, Memory and Volume in GiB·h, Network in GiB, MiB or KiB;
  cost in US dollars, four decimals under a cent) and a `Project` table,
  largest first, a project whose cost prints as $0.00 left out. `--project` adds a
  `project` row and a `Service` table in the project's order, two lines per
  service: each category's quantity, then its cost beneath, and the total;
  an unused category is 0 at $0.00. Deleted projects sum into one
  `Deleted projects (<n>)` line, and deleted services with usage tied to no
  service into one `Deleted services` row, each last.
- `deploy` then prints a `route` block per declared route;
  `domain buy|add|list|retry|auto-renew` print `domain` blocks, `domain check` an `offer` block, `domain records|record-add`
  `record` blocks, `route list` and `route purge` `route` blocks,
  `approval list` `approval` blocks, each on stdout with the error block on
  stderr:

  ```text
  domain   example.com
    state  awaiting approval to buy it for $10.99 for one year; it renews each year at the registrar's renewal price, $10.99 today, while auto-renew is on
    next   approve or decline it from the bell in the dashboard

  domain     example.org
    state    verifying: publish the records below at your DNS provider
    next     publish the records below; Uniac checks them
    publish  CNAME _acme-challenge.example.org k7m2p4q6r3s5t2v4w6x3y5z2a4b6c3d5.uniac.net
    publish  CNAME *.example.org edge.uniac.ai
    publish  ANAME example.org edge.uniac.ai, or instead A example.org 203.0.113.10 and A example.org 203.0.113.11

  offer    example.net
    state  available for $10.99 for one year; it renews each year at the registrar's renewal price, $10.99 today
    next   run `uniac domain buy example.net`; a person approves the purchase from the bell in the dashboard

  record    rec_7d2
    domain  example.com
    sets    MX @ smtp.google.com, priority 1
    state   pending: being written at the registrar

  route       storefront
    change    created
    domain    example.com
    service   web, port 8080
    hostname  www.example.com: refused, the account does not hold example.com, or it is not active
    next      the account has no domain example.com: run `uniac domain buy example.com` to buy it, or `uniac domain add example.com` if your own DNS provider runs it
  ```

  `change` (deploy only) is `created` or `updated` for a route, absent when
  nothing changed. A domain's `state` is a sentence per phase (`requested:
  reading its price at the registrar`, `active until <time>; renews each
  year at the registrar's renewal price, <price> today` or `; auto-renew is
  off, so it expires then`, a failure with its reason; for an added domain
  `verifying: publish the records below at your DNS provider`, `verifying:
  the name's DNS delegates to another account, which holds it; …`,
  `verifying: Uniac's edge is listing the records to publish`, or `active:
  keep the records below published at your DNS provider`), `publish` a
  record of an added domain to publish (`<type> <name> <value>`, with
  `, or instead …` for the `A` records that may replace an apex's `ANAME`;
  a route hostname two labels or more below the domain adds its own
  `_acme-challenge` record once a route holds it), `registered` its registration date, `renewal` a renewal under
  way, `serving` whether Uniac's edge serves the held domain (`serving at the
  edge` or `being set up at the edge`), `next` the person's step (approve from the bell; run
  `uniac domain retry <name>`, after fixing the card for a failed payment;
  for a name unavailable for a premium price or a trademark, choose another
  name and `uniac domain delete <name>`; for a `verifying` added domain,
  `publish the records below; Uniac checks them`; in a route block, the
  domain the account does not have, with `uniac domain buy` and
  `uniac domain add`). A record's `state` is `pending`,
  `ready`, or `refused` until its domain is active.
  A route's `service` row adds `(the project has no service <name>)` when it
  has none; each `hostname` row is `ready at https://<hostname>`, for a
  ready one whose service the project lacks `set up at https://<hostname>,
  but answers 404 until service <name> exists`, `pending,
  waiting for the edge to confirm it serves it`, `refused, another route holds it`,
  `refused, the account does not hold <domain>, or it is not active`,
  `refused, it's under a more specific domain another account holds`, or
  `waiting for the platform to decide whether this route holds it`; a held
  hostname's row ends `; purge pending` while a purge of it is pending. An
  `approval` block has `action`, `subject`, `summary`, `state` (`pending
  since <time>`, `approved at`, `declined at`) and, pending, `next`.
  `domain search` prints a table, `name  first year  renews`, one line per
  name that can be bought now, then `<n> in this batch can be bought now;
  ...`, or `No name in this batch can be bought now.` for a batch with
  none; while more top-level domains remain, the last line is
  ``Next batch: `uniac domain search <label> --page <token>` ``. `domain tlds`
  prints `tld  first year  renews` and `<n> top-level domains are sold.`
  [Domains, routes and approvals](https://docs.uniac.ai/cli/output.md#domains-routes-and-approvals).
- Per-service `release` blocks record the submission outcome: `accepted`
  (a version's deployment to follow: a new version's, or one tried again or
  still in progress), `applied in place` (a task that changes the newest
  version in place), `unchanged` (no version made, no task row),
  `rejected`, `not attempted`, or `acceptance unconfirmed` (the server may
  have accepted it). `state unread` is reported as a warning. Warnings leave
  the exit code unchanged, and a name-only `service` row means the service's
  state was not read.

## Exit codes

`deploy`, `status`, `logs`, `service delete`, `volume delete`,
`project delete`, `usage` and the `domain`, `route` and `approval`
commands: 0 success · 2
`usage` (also a delete without `--silent` or a terminal, a mismatched
typed name, `logs -f --previous`, a `--month` not written `YYYY-MM`, an
`auto-renew` value other than `on`/`off`, or an unknown `--phase`) · 3 `auth` (no usable
credential or HTTP 401) · 4 `not_linked` (no or mismatched binding, a
`UNIAC_PROJECT_URL` naming no project, no projects to pick) · 5 `manifest` (description
or ownership failure, missing build directory or Dockerfile) · 6 `build`
(Docker daemon, pull or build failure) · 7 `push` (upload failure, or an
image digest that cannot be read; on a CLI earlier than 0.3.43,
`404 Not Found`, whose fix is `npm install -g @uniac/cli`) · 8 `deploy_failed`
(request or task failure, HTTP 403 or another refused platform read, a
refused delete such as a missing service or project or a volume a service is
bound to, a refused log read or an `--instance` matching no instance or
several, a month or project `usage` does not find, an operation the platform
does not serve, a refused domain request, retry or auto-renew change, or a
refused route write)
· 9 `unreachable` (transport errors and HTTP 502/503/504/521/522/523/530, or
an instance's logs unavailable through five minutes of retries) ·
10 `pending` (`deploy`, `service delete` or `volume delete` stopped observing
work the platform is still doing, after five minutes; nothing had failed by
then, and later services in reference order were not attempted) · 70
`internal`. `exec` prints these codes in its error blocks and exits as
[Running a command](#running-a-command) says. Other commands: 0, 1 on
failure, 2 on invalid invocation; `plan` reports a description failure as 1.
