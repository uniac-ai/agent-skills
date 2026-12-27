# Platform: what runs, and how it behaves

Contents: [what a deploy changes](#what-a-deploy-changes),
[instances](#instances), [size](#size), [volumes](#volumes), [logs](#logs),
[commands in a container](#commands-in-a-container),
[the dashboard](#the-dashboard).

## What a deploy changes

A service's **deployment version** is the `v<N>` that `uniac status` prints:
its newest, which can still be in progress while the version it replaces
serves. A deploy compares each declaration, as written in the
file, with the service's newest version:

| What differs | What the deploy does |
|---|---|
| Nothing | Nothing. If that version's deploy is in progress, it goes on. |
| Only the replica count, the public address or a larger `size_gb` | Changes the version in place; its replicas keep running. |
| The image, `env`, `start_command`, size or volume | Makes a new version, which replaces the replicas. |

[Versions](https://docs.uniac.ai/resources/service.md#runtime-and-deployment-versions)

## Instances

Each replica is an **instance** with a key, a UUID, which `uniac status` prints
whole. `uniac logs` begins each line with the key's first 8 characters, and
`--instance` of `logs` and `exec` takes either. A change that replaces the
replicas and a scale-up start instances with new keys.

| Status | Meaning, and what to do |
|---|---|
| `starting` | The container is starting, or waits for a node with enough free memory. If it stays, there is no [room](#size) yet: wait, or ask for less memory or fewer replicas. |
| `healthy` | The container's process runs, and the instance receives new connections. The application may still not listen, and then connections are refused. |
| `unhealthy` | The process exited and is being restarted, at most 2 minutes apart. Read `uniac logs <service> --previous`, the run before the last restart. |
| `failed` | The container exited or could not start 5 times in a row, each within a minute; the platform places it again after a wait of up to 5 minutes. Read `uniac logs <service>`, and with `--previous` the run before. Without either, check the image and `start_command`. Then deploy a fix. |
| `terminating` | Being stopped, as the previous version's instances are during a deploy. |
| `unknown` | The platform cannot observe it now. Read again later. |

[Instances](https://docs.uniac.ai/resources/service.md#instances)

## Size

`memory_mib` is a hard limit for all processes of a replica together, and its
node keeps that much free for it. `vcpu` is a ceiling on shared CPU. Neither is
billed: the bill counts the [CPU and memory in use](https://uniac.ai/pricing.md).

A replica that waits for room keeps its deploy in progress. A `service` starts
its new replicas beside the old ones, which stop as the new ones' processes run,
so it needs room for both. A `singleton` has stopped its old replica, so it is
down until there is room, and a new deploy replaces the waiting replica. A lower
replica count set in the dashboard, or deleting the service, ends either wait.
[Size](https://docs.uniac.ai/resources/service.md#size)

## Volumes

| Event | Effect |
|---|---|
| A singleton declares a new `name` | A new volume, `<service>.<name>`, holding only `lost+found`. |
| It declares the name of a volume no service is bound to | The volume is bound again with its data, at the same or another `mount_path`. |
| The volume is bound to another service, or being deleted | The deploy is refused. |
| A larger `size_gb` | The volume grows while the service runs, with no restart. The container sees the space within seconds, and the larger size is charged from then. |
| An equal or smaller `size_gb` | No change. |
| The declaration is removed, or the service deleted | The volume is unbound and keeps its data, as `available`. |

Only [deleting](operations.md#deleting) a volume or its project destroys data.
While a growth is pending, `uniac status` shows both sizes; the platform
retries it, and the dashboard's volume window can withdraw it.
[Lifecycle](https://docs.uniac.ai/resources/volume.md#lifecycle)

## Logs

An instance keeps what it writes to stdout and stderr for its current run and
the run before it, the last 8 MiB of each; a run is one start of the container.
They are removed with the instance, by a change that replaces the replicas, a
scale-down, a pause or a delete, and start over when the platform moves the
instance to another node. An application that needs its logs for longer sends
them elsewhere.
[Logs](https://docs.uniac.ai/resources/service.md#logs)

## Commands in a container

`uniac exec` runs a program in a running instance as the image's user, with the
instance's environment and working directory. It adds no shell: a pipe or a
variable needs `-- sh -c '…'`. It shares the instance's memory, so a heavy
command can get the application OOM-killed.

| | `uniac exec` | `uniac exec -it` |
|---|---|---|
| Ends | At 120 seconds | After 15 minutes without input, or at 1 hour |
| Command | 64 KiB; stdin 1 MiB, with `-i`; output 16 MiB | 512 bytes |

An account can have 4 of each open at once, and an instance 2 of each. At the
end of the time, on an interrupt and on a lost connection, only the
program itself is stopped: processes it started keep running. So start longer
work in the background and look at its output later, or run it in `tmux`, which
also keeps a terminal's session. Output past 16 MiB is cut off, and only stderr
says so: the command can still exit 0. To copy out more, such as a database's
dump, write a file in the background, read it in parts, and compare checksums.

To bring a database in, let the new one's container fetch it in the background.
It connects to the old host itself, so the database needs no public address. For
a database `shop` in the service `db`:

```sh
printf %s "$OLD_DATABASE_URL" | uniac exec -i db -- sh -c 'cat > /tmp/old'
uniac exec db -- bash -c '(set -o pipefail
  pg_dump --no-owner --no-acl "$(cat /tmp/old)" | psql -v ON_ERROR_STOP=1 -U postgres shop
  echo "exit $?") > /tmp/copy.log 2>&1 &'
```

`/tmp/copy.log` ends with `exit 0` once all of it is in, owned by `postgres`.
Then compare the row counts, and delete `/tmp/old`.
[Exec](https://docs.uniac.ai/resources/service.md#exec),
[Terminal](https://docs.uniac.ai/resources/service.md#terminal)

## The dashboard

https://uniac.ai shows the account to a person:
`https://uniac.ai/projects/<project name>` a project, with its services, logs,
a console and usage, and [two pages for domains](domains.md#buying-a-name).
There, a person can set a replica count, change a public address, grow a volume
and delete things without `uniac.yaml`. So read `uniac status` before assuming
that the file is what runs.
