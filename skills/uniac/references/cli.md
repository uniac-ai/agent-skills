# Using the CLI

What the commands print, and what follows from it. Every message and row stands in
[Output and errors](https://docs.uniac.ai/cli/output.md).

Contents: [before a deploy](#before-a-deploy), [passwords and keys](#passwords-and-keys),
[the deploy](#the-deploy),
[`uniac status`](#uniac-status), [logs](#logs),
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
- **`because db.POSTGRES_PASSWORD changes`** stands at a service that refers to that value,
  and so gets a new version with it, also one that the file doesn't have.
- **`access` or `public_ports`** can mean that a private address opens. So see in
  `uniac route list` which ones are private now, and that the file says so too.
- **`Not compared with the running project`** means that nothing of this was checked, and
  names the reason. Repair that before you deploy. For a folder without a link the exit code
  is 0 all the same.
- **`A deploy needs a value for each of these`** means that it will stop until you
  [give them](#passwords-and-keys).
- **`--json`** gives the same as `changes`, `losses`, `destructive_deletes` and
  `missing_values`, which are `null` when nothing was compared. It lists a removed field
  without saying `removed`.

## Passwords and keys

A variable that the file has as `NAME: {write_only: true}` keeps the value that its service
has, so each deploy after the first needs nothing more. When there is no value yet,
`uniac deploy` names the variable and ends with exit code 2, before it builds.

**A service that is new** gets its value in a deployment that isn't started yet:

```sh
uniac deploy --no-start                                     # builds all; nothing that runs changes
openssl rand -hex 24 | uniac env set db POSTGRES_PASSWORD   # for each value that is missing
uniac deployment start                                      # brings it live
```

**A service that runs** gets it at once, without a build, in a new version. This is also how a
key that leaked is replaced:

```sh
<what prints the key> | uniac service env set api STRIPE_KEY --write-only
```

`--write-only` is for a variable that the service doesn't have yet: it keeps the value from
everybody who can read the project. The command names each other service that refers to the
variable: run `uniac service env refresh <service>` for it.

The next deploy keeps the value where the file has the variable as `{write_only: true}` or
`~`. A value in the file replaces it, and a variable that the file doesn't have goes.

- **Never print a secret, or write it into a command:** both land in your transcript. Pipe it
  from what makes it or holds it. When only the user has it, ask them to run the command in
  their own terminal, without the pipe: it asks for the value and doesn't show it.
- **Several at once** are lines of `NAME='value'` from standard input, without a name behind
  the service. The single quotes keep each value as it is, one with a `'` in it too:
  ```sh
  printf "STRIPE_KEY='%s'\nMAIL_KEY='%s'\n" "$STRIPE_KEY" "$MAIL_KEY" | uniac env set api
  ```
- **`NAME: ~` is the same for a value that may be seen:** whoever can read the project sees
  it. Give that one as `uniac env set api LOG_TARGET=<value>`, and never a secret.
- **A database keeps its first password in its volume,** so another one in the variable locks
  the application out. Change it in the database first, then with `uniac service env set`,
  and then for each service that refers to it.
- **`uniac env` and the dashboard never show a write-only value,** but what runs in the
  container can read it. A user who wants a copy prints it in their own terminal, with
  `uniac ssh db printenv POSTGRES_PASSWORD`; in yours it would land in your transcript. The
  value goes with its service, while the volume stays.
- **From a project's first write-only variable on,** `uniac deploy` and `uniac env` need CLI
  0.3.65 or later there. When a deploy job names an older one, raise it in the same change.
- **A variable that becomes write-only** keeps its value. Whoever could see the project could
  read it until then, so tell the user, who may want a new one.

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

### Step by step

`uniac deploy` takes four steps, and each is a command too:

| Step | Command |
|---|---|
| A deployment begins, as the project runs now | `uniac deployment create` |
| What the file describes goes into it | `uniac deployment update`, or `uniac deployment update api` for that one and its routes alone |
| Images are built and uploaded | `uniac build api` |
| It starts | `uniac deployment start` |

- **For one service, while others in the file aren't ready:** name it at `update` and `build`.
  Without the build, it keeps the image that it runs.
- **Nothing that runs changes before the start.** A start that would delete something refuses,
  and says what: ask the user before `--destructive`.
- **One that isn't started** is kept for 7 days. `uniac deployment show` prints what it changes
  and still needs, and `uniac deployment discard` throws it away.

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
over and over, and charged like any other. `uniac ssh` works in it meanwhile. These numbers
are fixed.

## Logs

`uniac logs` begins each line with the first 8 characters of the instance's key, which
`--instance` takes too. An instance keeps the current run and the one before it, the last 8
MiB of each. When a deploy, fewer replicas or a move to another machine ends the instance,
they are gone. So read a failing version's logs before you deploy the next one, and let an
application that needs them for longer send them elsewhere. `-f` doesn't end by itself: use
`--tail` and `--since 2026-12-27T14:00:00Z` instead.

## Copying data out

A database's dump or a folder goes straight to a file here, however large. It is whole if the
exit code is 0:

```sh
uniac ssh db pg_dump -U postgres -Fc postgres > shop.dump
uniac ssh api tar -C /data/uploads -cz . > uploads.tgz
```

A database in use leaves as a dump: its file, copied while it is written to, can be broken.
Either is a copy only once it lies outside Uniac and has been read back.

## Deleting

Each `delete` prints what went. `uniac service delete` and `uniac volume delete` wait until it
is done, for up to five minutes; after that it goes on by itself, with exit code 10. A volume
that a service still uses is refused. The name of a deleted project is free again once the
platform has cleared it.

## API tokens

For CI, and for an agent that runs without its user. A token does what a login does, on every
project of the account, but it can't change a domain's renewal. Nor can it approve a purchase
or change payments: those are for a person in the dashboard.

- **Ask the user before you create one,** and name the place that will keep it. It is printed
  once, and what is printed lands in your transcript, so hand it on directly:
  ```sh
  token=$(uniac token create ci) && echo "$token" | gh secret set UNIAC_ACCESS_TOKEN
  ```
- **One for each place that uses it,** named after it, so that one can be deleted alone.
- **It ends after 90 days,** or as `--expires 30d` or `--expires never` says.
- **One that has no more use** goes with `uniac token delete <name> --silent`. It stops at
  once, except over SSH: it can open a connection for 5 more minutes, and what is open then
  can last up to 90 minutes longer. The tokens that it created stay: `uniac token list` shows
  what created each.
- **After a leak,** delete it and every token that it created, and tell the user: whoever had
  it could read every variable and file, a write-only one inside the container. Once the 5
  minutes are over, [change the secrets](#passwords-and-keys) with the user. Each service needs
  a new version, which ends what the token left running there: for one without a secret,
  change a variable in the file, and deploy.

## Deploys from CI

The job needs Docker, the token, and the project's name. This is a step of a GitHub workflow:

```yaml
- run: npx -y @uniac/cli@0.3.65 deploy --project shop --create-if-missing
  env:
    UNIAC_ACCESS_TOKEN: ${{ secrets.UNIAC_ACCESS_TOKEN }}
```

- **Name the CLI's version.** Without one, the job takes each new release, which can refuse the
  file as it is. When its output says that the CLI is deprecated, try the newest with
  `uniac plan`, then raise the version in the job.
- **The job holds none of the application's secrets.** The services keep their
  [write-only variables](#passwords-and-keys), so the file in the repository is enough. A new
  project has none of the values yet: make its first deploy from here.
- **`--create-if-missing`** creates the project in the first run. A name that is written wrong
  creates another one, so take it from `uniac project list` when the project is there.
- **An image from a private registry,** in the file or in a Dockerfile's `FROM`, needs a
  `docker login` to it in a step before this one. Uniac itself needs no sign-in to it.
- **Without `--destructive`.** In a job it asks nothing, and it deletes what the file lacks.
