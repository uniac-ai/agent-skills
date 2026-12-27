# Composition: uniac.yaml

Complete contracts:
[Composition in YAML](https://docs.uniac.ai/composition/yaml.md),
[Service](https://docs.uniac.ai/resources/service.md),
[Volume](https://docs.uniac.ai/resources/volume.md).

Contents: [example](#a-complete-example), [file shape](#file-shape),
[a file of version 0.0.1](#a-file-of-version-001),
[references in `env` values](#references-in-env-values),
[workspaces](#workspaces),
[what `uniac plan` leaves to the deploy](#what-uniac-plan-leaves-to-the-deploy).

## A complete example

An API built from `./api/Dockerfile`, with two replicas, and a private Postgres
with a volume.

```yaml
version: 0.0.2
resources:
  api:
    type: service
    build: ./api
    env:
      DATABASE_URL: "postgres://postgres:${{db.POSTGRES_PASSWORD}}@${{db.host}}:5432/postgres"
    replicas: 2
  db:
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
```

- `api` and `db` are the services; the volume is `db.data`.
- A new volume contains `lost+found`, and Postgres refuses a data directory
  that is not empty, so `PGDATA` is a directory below the mount.
- The file holds a password, so keep it out of version control.

## File shape

| Top-level field | Meaning |
|---|---|
| `version` | Required: `0.0.2`, the version of this format, written x.y.z. Each file of a workspace states its own. |
| `resources` | Name → resource. Each has a `type`: `service`, `singleton`, or `route` ([fields](domains.md#routes)). Required unless `workspace` is present. |
| `workspace` | The [packages](#workspaces) that make up one project. |

An unknown field is an error at every level, and so is a field or list item
without a value (`null`, `""` or nothing); only a variable in `env` can be
`""`. A name is a DNS label: lowercase
letters, digits and dashes, at most 63 characters, unique across the project's
services or routes, and other than `localhost`. A project has at least one
service.

### Services

| Field | Meaning |
|---|---|
| `image` or `build` | Exactly one. `image: <reference>`, or `build: <dir>`, or `build: {root, dockerfile, context, target}`. `root` is relative to this file and stays inside its directory; `dockerfile` (default `Dockerfile`) and `context` (default the root) are relative to `root` and stay inside it; `target` defaults to the last stage. |
| `env` | Name → string. At most 64 variables of 4096 characters. `host` is reserved. |
| `start_command` | Replaces the image's `ENTRYPOINT` and `CMD`. It is split with shell quoting and run without a shell. |
| `vcpu` | The limit of vCPUs per replica, a whole number, 1–4; 1 for a new service. |
| `memory_mib` | The limit of memory per replica, 512–16384; 512 for a new service. |
| `volumes` | Singletons only, at most one entry: `name` (lowercase letters, digits and dashes), `size_gb` (1–4096 GiB) and `mount_path` (absolute, not `/`). |
| `replicas` | 0–4 for a `service`, 0 or 1 for a `singleton`; 1 for a new service. 0 pauses the service. |
| `public_ports` | The service's addresses outside the project: [Making a service public](../SKILL.md#making-a-service-public). Neither service of the example has one. |

Services that share fields can use YAML's anchors and merge keys: with
`api: &api` on one, `<<: *api` in another takes every field that it does not
state itself, `type`, `replicas` and `public_ports` included.

## A file of version 0.0.1

There a service takes two resources, the second named like the service:

```yaml
version: 0.0.1
resources:
  cache_definition:
    type: singleton
    image: redis:7-alpine
  cache:
    type: deployment
    from: cache_definition
    replicas: 1
```

In 0.0.2 it is one, `cache: {type: singleton, image: redis:7-alpine, replicas: 1}`:

1. Keep the name of each `type: deployment`: it is the service's, and its
   volume's.
2. Replace its `type: deployment` and `from` with every field of the resource
   that `from` names, `type` included. Write out what a YAML alias (`*x`) in
   them names.
3. Delete the resources that a `from` named, and each `service` or `singleton`
   that none named, which would otherwise run too. A file left without a
   resource goes, with its line in `includes`.
4. Delete `runtime` and what has no value, as the refusal from `uniac plan`
   lists by line. There, an empty variable becomes `""` and `build: ""`
   becomes `build: .`.
5. Write `version: 0.0.2` in every file of the workspace, in place of any other
   version.

`uniac plan` then prints the `Artifact` digest that
`npx -y @uniac/cli@0.3.51 plan` prints for the file as it was, so run that
before the change. Both deploy the same.

## References in `env` values

- `${{db.VAR}}` is a variable that the service `db` declares, `${{db.host}}`
  its private hostname, and `${{self.VAR}}` the service's own variable. They
  can stand inside a longer string and refer to one another in turn.
- The name is a service's in the same file. In a workspace, a service of another
  package is still reached by its name as a host; write that name out.
- Every `${{` must be a valid reference, so `env` cannot hold a literal one.

A service reads its references when a change replaces its replicas. A deploy
waits for a referenced service first, so a first deploy fills them in. Later, a
changed value in `db` reaches `api` only with a change to `api`'s own image,
`env`, `start_command`, size or volume. Services that reference each other in a
cycle start with those references left out, with a warning.

## Workspaces

```yaml
version: 0.0.2
workspace:
  includes: [./api, ./jobs]
```

Each included directory is a **package** with its own `uniac.yaml`. The root
file can have `resources` of its own. All packages deploy together, to one
project, whichever of their directories the command runs in, so service and
route names are unique across them. References stay within a package, and a
build path is relative to the file that declares it. `includes`
takes literal paths below the root, no globs and no nested workspace, and every
`uniac.yaml` below the root is listed.

## What `uniac plan` leaves to the deploy

`uniac plan` checks everything above, except the ranges of `vcpu` and
`memory_mib` and whether an image can be pulled or built. Only in a linked
directory can it tell whether the project has the service that a route names.
