# Using the CLI

What the commands print, and what follows from it. Every message and row stands in
[Output and errors](https://docs.uniac.ai/cli/output.md).

Contents: [before a deploy](#before-a-deploy), [the deploy](#the-deploy),
[`uniac status`](#uniac-status), [logs](#logs), [exec](#exec),
[copying data out](#copying-data-out), [deleting](#deleting),
[API tokens](#api-tokens), [deploys from CI](#deploys-from-ci).

## Before a deploy

```text
A deploy to project shop changes:
  service api: new version (env.API_KEY removed, env.LOG_LEVEL, public_ports removed, loses public port 5432 (tcp))
  service web: change in place (replicas)
  a new version of each other service in uniac.yaml whose build gives another image

`uniac deploy --destructive` also deletes what uniac.yaml doesn't state:
  service worker  deleted, its volume worker.data is kept
```

- **`new version`** replaces the service's containers. **`change in place`** keeps them.
- **`loses` and `removed`** are what the user has now and won't have afterwards. If they
  didn't ask for that, add it to the file, or ask them.
- **`access` or `public_ports`** can mean that a private address opens. So see in
  `uniac route list` which ones are private now, and that the file says so too.
- **`Not compared with the running project`** means that nothing of this was checked, and
  names the reason, such as a folder without a link. Repair that before you deploy: the exit
  code is 0 all the same.
- **`--json`** gives the same as `changes`, `losses` and `destructive_deletes`, which are
  `null` when nothing was compared. It lists a removed field without saying `removed`.

## The deploy

Every image is built and uploaded before anything that runs changes. Then the platform
carries out one deployment, also when the CLI is stopped. `uniac deployment show` prints
how far each change is:

| State of a change | Meaning |
|---|---|
| `completed` | Done. |
| `in progress` | Being carried out. A container has 5 minutes to pass its `health_check`. |
| `pending, waits for service db` | A service waits for those that its `env` refers to, and a route for its service. |
| `blocked: <reason>` | It can't go on. When the container keeps exiting or doesn't pass its `health_check`, deploy a fix. Otherwise the platform tries again. |

A project has one deployment at a time. A newer one, from another repository too, takes the
place of the one under way and carries on what that had left.

## `uniac status`

[A service during a deploy](../SKILL.md#the-cli) has old and new instances side by side. A
singleton with a volume:

```text
service     db  v2
  status    running (1/1)
  kind      singleton
  size      1 vCPU, 1024 MiB
  instance  1c9a4f77-8e2b-4b0f-9a3e-6d5c7b8a9f01 healthy, started 2026-12-02T11:00:03Z
  volume    db.data at /var/lib/postgresql/data

volume   db.data
  size   10GiB, growing to 20GiB since 2026-12-27T08:01:10Z
  state  bound to db
```

- **`(1/1)`** is how many containers run, `healthy` or not, of how many should.
- **`endpoint`** is the address, then the port that the application listens on. It is
  open to the whole internet, one of `tcp` too, unless `uniac route list` says `private`.
- **`hold`** is a reason of the account's, not the application's, why nothing runs:
  `account_compute_restricted` is a lack of credit, `account_suspended` an unpaid amount.
- **`growing to`** is a size that isn't there yet. **`available`** is a volume that no service
  uses; it has its data, and is charged.
- **A row that is missing** wasn't read. It doesn't mean that the thing isn't there.

| Instance | Meaning |
|---|---|
| `starting` | The container starts, or waits. `waiting for the health check` is one that hasn't passed yet. `no node has room for it` waits for a machine with its `memory_mib` free: ask for less, or for fewer replicas. |
| `healthy` | Its process runs and passes its `health_check`, if it has one, and it gets new connections. |
| `unhealthy` | Its process ended, and is started again after a wait of up to 2 minutes. Or it `does not pass the health check`. |
| `failed` | It ended or couldn't start five times in a row. The platform tries again after up to 5 minutes. |
| `terminating` | It is being stopped, as the old ones are during a deploy. |
| `unknown` | The platform can't see it now. Look again later. |

A `health_check` is asked every second until it first passes, then every 10 seconds. From
then on, 3 failures in a row keep new connections away until it passes again, and 6 start
the container again. One that hasn't passed 5 minutes after its start is started again too,
over and over, and charged like any other. `uniac exec` works in it meanwhile. These numbers
are fixed.

## Logs

`uniac logs` begins each line with the first 8 characters of the instance's key, which
`--instance` takes too. An instance keeps the current run and the one before it, the last 8
MiB of each. When a deploy, fewer replicas or a move to another machine ends the instance,
they are gone. So read a failing version's logs before you deploy the next one, and let an
application that needs them for longer send them elsewhere. `-f` doesn't end by itself: use
`--tail` and `--since 2026-12-27T14:00:00Z` instead.

## Exec

A command runs as the image's user, with the service's variables, inside its memory: a heavy
one can get the application killed. It ends with the command's own exit code. 125 is the CLI's
own failure, 126 and 127 a program that can't be run or isn't there. When the connection
breaks, look at what the command did before you repeat one that changes data.

What takes longer than 120 seconds runs in the background, with its output in a file:

```sh
uniac exec api -- sh -c '(python import.py; echo "exit $?") > /tmp/import.log 2>&1 &'
uniac exec api -- tail -3 /tmp/import.log
```

## Copying data out

A small database goes straight to a file here. Look at its last lines: output over 16 MiB is
cut off, with a note on stderr alone.

```sh
uniac exec db -- pg_dump -U postgres postgres > shop.sql
```

A larger one is written to the volume first, then fetched in parts of 15 MiB, and compared:

```sh
uniac exec db -- sh -c '(cd /var/lib/postgresql/data && pg_dump -U postgres -Fc postgres -f shop.dump; echo "exit $?") > /tmp/dump.log 2>&1 &'
uniac exec db -- sh -c 'cat /tmp/dump.log; cd /var/lib/postgresql/data; wc -c < shop.dump; sha256sum shop.dump'
for part in 0 1 2; do uniac exec db -- dd if=/var/lib/postgresql/data/shop.dump bs=1M skip=$((part * 15)) count=15; done > shop.dump
shasum -a 256 shop.dump
```

It is a copy only once it lies outside Uniac and has been read back.

## Deleting

Each `delete` prints what went. `uniac service delete` and `uniac volume delete` wait until it
is done, for up to five minutes; after that it goes on by itself, with exit code 10. A volume
that a service still uses is refused. The name of a deleted project is free again once the
platform has cleared it.

## API tokens

For CI, and for an agent that runs without its user. A token does what a login does, on every
project of the account, but it can't change a domain's renewal. Nor can it approve a purchase
or change payments: those are for a person in the dashboard.

- **Hand it on unseen.** It is printed once, and what is printed lands in your transcript:
  ```sh
  token=$(uniac token create ci) && echo "$token" | gh secret set UNIAC_ACCESS_TOKEN
  ```
- **One for each place that uses it,** named after it, so that one can be deleted alone.
- **It ends after 90 days,** or as `--expires 30d` or `--expires never` says.
- **One that leaked, or has no more use,** goes with `uniac token delete <name> --silent`,
  and stops at once. The tokens that it created stay: `uniac token list` shows what created
  each.

## Deploys from CI

The job needs Docker, the token, and the project's slug. This is a step of a GitHub workflow:

```yaml
- run: npx -y @uniac/cli@0.3.57 deploy
  env:
    UNIAC_ACCESS_TOKEN: ${{ secrets.UNIAC_ACCESS_TOKEN }}
    UNIAC_PROJECT_URL: "a1b2c3"
```

- **Name the CLI's version.** Without one, the job takes each new release, which can refuse the
  file as it is. When its output says that the CLI is deprecated, try the newest with
  `uniac plan`, then raise the version in the job.
- **A file with secrets isn't in the repository.** A step before this one writes the whole
  `uniac.yaml` from a secret of the repository.
- **Without `--destructive`.** In a job it asks nothing, and it deletes what the file lacks.
