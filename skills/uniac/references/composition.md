# Composition: uniac.yaml

Complete contracts:
[Composition in YAML](https://docs.uniac.ai/composition/yaml.md),
[Service](https://docs.uniac.ai/resources/service.md),
[Volume](https://docs.uniac.ai/resources/volume.md).

Contents: [example](#a-complete-example), [file shape](#file-shape),
[references in `env` values](#references-in-env-values),
[workspaces](#workspaces),
[what `uniac plan` leaves to the deploy](#what-uniac-plan-leaves-to-the-deploy).

## A complete example

An API built from `./api/Dockerfile`, with two replicas, and a private Postgres
with a volume.

```yaml
version: 0.0.1
resources:
  api_definition:
    type: service
    build: ./api
    env:
      DATABASE_URL: "postgres://postgres:${{db.POSTGRES_PASSWORD}}@${{db.host}}:5432/postgres"
  db_definition:
    type: singleton
    image: postgres:17-alpine
    memory_mib: 1024
    env:
      POSTGRES_PASSWORD: "<a generated password>"
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - name: data
        size_gb: 10
        mount_path: /var/lib/postgresql/data
  api:
    type: deployment
    from: api_definition
    replicas: 2
  db:
    type: deployment
    from: db_definition
```

- The deployment declarations `api` and `db` are the services; the volume is
  `db.data`.
- A new volume contains `lost+found`, and Postgres refuses a data directory
  that is not empty, so `PGDATA` is a directory below the mount.
- The file now holds a password, so it stays out of
  [version control](../SKILL.md#behaviors-to-plan-for).

## File shape

| Top-level field | Meaning |
|---|---|
| `version` | `0.0.1`, the version of this format, written x.y.z. Each file of a workspace states its own. |
| `resources` | Name → resource. Each has a `type`: `service` or `singleton` (definitions), `deployment`, or `route` ([fields](domains.md#routes)). Required unless `workspace` is present. |
| `workspace` | The [packages](#workspaces) that make up one project. |
| `runtime` | `yaml`, the default and only value. |

An unknown field is an error at every level. Names are lowercase letters and
digits joined by dashes or underscores, and unique in the file, so a definition
and its deployment declaration need different names. A deployment
declaration's or a route's name is also a DNS label, with no underscore and at
most 63 characters, unique across the project, and other than `localhost`. A
project has at least one deployment declaration.

### Definitions

| Field | Meaning |
|---|---|
| `image` or `build` | Exactly one. `image: <reference>`, or `build: <dir>`, or `build: {root, dockerfile, context, target}`. `root` is relative to this file and stays inside its directory; `dockerfile` (default `Dockerfile`) and `context` (default the root) are relative to `root` and stay inside it; `target` defaults to the last stage. |
| `env` | Name → string. At most 64 variables of 4096 characters. `host` is reserved. |
| `start_command` | Replaces the image's `ENTRYPOINT` and `CMD`. It is split with shell quoting and run without a shell. |
| `vcpu` | The limit of vCPUs per replica, a whole number, 1–4; 1 for a new service. |
| `memory_mib` | The limit of memory per replica, 512–16384; 512 for a new service. |
| `volumes` | Singletons only, at most one entry: `name` (lowercase letters, digits and dashes), `size_gb` (1–4096 GiB) and `mount_path` (absolute, not `/`). |

### Deployment declarations

| Field | Meaning |
|---|---|
| `from` | Required: a definition in the same file. Several declarations can share one, each as its own service. |
| `replicas` | 0–4 for a `service`, 0 or 1 for a `singleton`; 1 for a new service. 0 pauses the service. |

Neither service of the example has an address outside the project:
[Making a service public](../SKILL.md#making-a-service-public) adds one.

## References in `env` values

- `${{db.VAR}}` is a variable that the service `db` declares, `${{db.host}}`
  its private hostname, and `${{self.VAR}}` the service's own variable. They
  can stand inside a longer string and refer to one another in turn.
- The name is a deployment declaration's, not a definition's, in the same file.
  In a workspace, a service of another package is still reached by its name as
  a host; write that name out.
- Every `${{` must be a valid reference, so `env` cannot hold a literal one.

A service reads its references when a change replaces its replicas. A deploy
waits for a referenced service first, so a first deploy fills them in. Later, a
changed value in `db` reaches `api` only with a change to `api`'s own image,
`env`, `start_command`, size or volume. Services that reference each other in a
cycle start with those references left out, with a warning.

## Workspaces

```yaml
version: 0.0.1
workspace:
  includes: [./api, ./jobs]
```

Each included directory is a **package** with its own `uniac.yaml`. The root
file can have `resources` of its own. All packages deploy together, to one
project, whichever of their directories the command runs in, so service and
route names are unique across them. Definitions and references stay within a
package, and a build path is relative to the file that declares it. `includes`
takes literal paths below the root, no globs and no nested workspace, and every
`uniac.yaml` below the root is listed.

## What `uniac plan` leaves to the deploy

`uniac plan` checks everything above, except the ranges of `vcpu` and
`memory_mib`, whether an image can be pulled or built, and whether the project
has the service a route names.
