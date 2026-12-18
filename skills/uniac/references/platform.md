# Platform: what runs, and how it behaves

Complete contracts: [Service](https://docs.uniac.ai/resources/service.md),
[Volume](https://docs.uniac.ai/resources/volume.md),
[How Uniac works](https://docs.uniac.ai/index.md).

## Versions

A service's **deployment version** is the `v<N>` that `uniac status` prints:
its newest, which can still be in progress while the version it replaces
serves. A deploy compares each declaration, as written in the
file, with the service's newest version:

| What differs | What the deploy does |
|---|---|
| Nothing | Nothing. If that version's deploy is in progress, it goes on. |
| Only the replica count or the public address | Changes the version in place; its replicas keep running. |
| Only a larger `size_gb` | Grows the volume while the service runs. |
| `env`, `start_command`, size or volume, with the same image | Changes the version in place, keeping its `v<N>`, and replaces the replicas. |
| The image | Makes a new version, which replaces the replicas. |

A `service` starts the new replicas beside the old ones, so it needs room for
both. A `singleton` stops the old replica first.
[Versions](https://docs.uniac.ai/resources/service.md#runtime-and-deployment-versions)

## Instances

Each replica is an **instance** with a key, a UUID. `uniac status`, `logs` and
`exec` name it by the key's first 8 characters. A change that replaces the
replicas and a scale-up start instances with new keys.

| Status | Meaning, and what to do |
|---|---|
| `starting` | Waiting for a node with enough free memory, or the container is starting. If it stays, the memory asked for has no room yet: the deploy waits for it. Ask for less memory or fewer replicas, or wait. |
| `healthy` | The container's process runs, and the instance receives new connections. The application may still not listen, and then connections are refused. |
| `unhealthy` | The process exited and is being restarted. Read `uniac logs <service> --previous`. |
| `failed` | The container could not start and has never run, so it has no logs; the platform keeps starting it. Check the image and `start_command`, then deploy a fix. |
| `terminating` | Being stopped, as the previous version's instances are during a deploy. |
| `unknown` | The platform cannot observe it now. Read again later. |

[Instances](https://docs.uniac.ai/resources/service.md#instances)

## Size

`memory_mib` is a hard limit for all processes of a replica together, and is
reserved for it. `vcpu` is a ceiling on shared CPU. A changed size is made in
place and replaces the replicas.

A replica that waits for room keeps its deploy in progress. A `singleton` has
stopped its old replica by then, so it is down until there is room, and a new
deploy replaces the waiting one. A new deploy of a `service` needs room beside
the earlier replicas that keep serving until its own are `healthy`; a lower
replica count set in the dashboard, or deleting the service, ends the wait.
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
| `uniac volume delete <service>.<name>` | The data is destroyed. Refused while a service is bound to the volume. |
| `uniac project delete <name>` | Every volume is destroyed, bound or not. |

While a growth is pending, `uniac status` shows both sizes; the platform
retries it, and the dashboard's volume window can withdraw it.
[Lifecycle](https://docs.uniac.ai/resources/volume.md#lifecycle)

## Logs

An instance keeps what it writes to stdout and stderr for its current run and
the run before it, the last 8 MiB of each; a run is one start of the container.
Logs survive restarts. They are removed
with the instance, by a change that replaces the replicas, a scale-down, a
pause or a delete, and
start over when the platform moves the instance to another node. An application
that needs its logs for longer sends them elsewhere.
[Logs](https://docs.uniac.ai/resources/service.md#logs)

## Commands in a container

`uniac exec` runs a program in a running instance as the image's user, with the
instance's environment and working directory. It adds no shell: a pipe or a
variable needs `-- sh -c '…'`. It shares the instance's memory, so a heavy
command can get the application OOM-killed.

| | `uniac exec` | `uniac exec -it` |
|---|---|---|
| Ends | At 120 seconds | After 15 minutes without input, or at 1 hour |
| Command | 64 KiB; stdin 1 MiB; output 16 MiB | 512 bytes |
| Open at once | 4 per account, 2 per instance | 4 per account, 2 per instance |

At the end of the time, on an interrupt and on a lost connection, only the
program itself is stopped: processes it started keep running. So start longer
work in the background and look at its output later, or run it in `tmux`, which
also keeps a terminal's session.
[Exec](https://docs.uniac.ai/resources/service.md#exec),
[Terminal](https://docs.uniac.ai/resources/service.md#terminal)

## The dashboard

https://uniac.ai shows the account to a person:
`https://uniac.ai/projects/<project name>` a project, with its services, logs,
a console and usage, and [two pages for domains](domains.md#buying-a-name).
There, a person can set a replica count, change a public address, grow a volume
and delete things without `uniac.yaml`. So read `uniac status` before assuming
that the file is what runs.
