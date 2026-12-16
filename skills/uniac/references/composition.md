# Composition: uniac.yaml

The application description, compressed. Complete contracts:
[Composition in YAML](https://docs.uniac.ai/composition/yaml.md),
[Service](https://docs.uniac.ai/resources/service.md),
[Volume](https://docs.uniac.ai/resources/volume.md),
[Domains and routes](https://docs.uniac.ai/resources/domain.md).

## File shape

| Top-level field | Required | Meaning |
|---|---|---|
| `version` | No | `1`, the format's version: [File version](#file-version). Every new file states it. |
| `resources` | Unless `workspace` is present | Resource name → typed resource. Names match `^[a-z0-9]+(?:(?:__?|-+)[a-z0-9]+)*$` and are unique in the file. |
| `workspace` | No | `name`, `description`, `includes` (literal relative directories, each with its own `uniac.yaml`). |
| `runtime` | No | `yaml`, the only value. |

Every resource needs `type`; unknown fields are rejected at every level.
Four types exist: `service`, `singleton` (both are definitions),
`deployment` (instantiation) and `route`.

## File version

The CLI reads one version of the format, and refuses a file of any other
before it builds or sends anything (`manifest`: exit 5 from `uniac deploy`, 1
from `uniac plan`). A file without `version` is version 1, and each file of a
workspace states its own.

- **The file is older than the CLI reads.** Update every file the CLI names,
  step by step from the table in
  [File version](https://docs.uniac.ai/composition/yaml.md#file-version), and
  run `uniac plan`. Before `uniac deploy`, tell the user which public
  addresses the updated files change: an address that a deploy removes does
  not come back.
- **The file is newer than the CLI reads.** Update the CLI with
  `npm install -g @uniac/cli`; the file stays as it is.
- **A stderr line starting ``Add `version: 1` to``** names the files that
  state no version. They deploy as version 1. Adding the line changes nothing
  that is deployed, and a CLI earlier than 0.3.46 refuses the key
  (`field version not found`), so first check the CLI wherever the files are
  deployed from, CI included.

## Definitions: `type: service` and `type: singleton`

| Field | Required | Meaning |
|---|---|---|
| `image` or `build` | Exactly one | `image: <OCI reference>`, or `build: <dir>` / `build: {root, context, dockerfile, target}`. Paths are relative to the directory holding this `uniac.yaml`; `root` defaults to `.`, `dockerfile` to `Dockerfile`, `target` to the last stage. `image: ""` counts as absent; `build: null` is invalid. |
| `env` | No | Variable name → string value. Names match `^[A-Za-z_][A-Za-z0-9_]*$`; `host` is reserved. Values may hold references (below). |
| `start_command` | No | Replaces the image's `ENTRYPOINT` and `CMD`; split with shell-style quoting and executed directly. |
| `vcpu` | No | An integer, 1–4: whole vCPUs per container. Omitted, the service keeps its current vCPUs; a new service gets 1. [Size](platform.md#size). |
| `memory_mib` | No | An integer, 512–16384: memory per container in MiB. Omitted, the service keeps its current memory; a new service gets 512. [Size](platform.md#size). |
| `volumes` | No, singleton only | A list of at most one `{name, size_gb, mount_path}` entry. `name` matches `^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`; `size_gb` is the size in GiB, 1–4096, and a larger value on a later deploy grows the volume; `mount_path` is absolute, other than `/`, without `.` or `..` segments or repeated or trailing slashes, outside `/proc`, `/sys` and `/dev`, and other than `/etc/resolv.conf`. |

The definition's name is a local label within its package.

## Instantiation: `type: deployment`

A deployment declaration instantiates one definition as one service, and its
resource name is the service's name: one DNS label (lowercase letters, digits
and dashes, at most 63 characters), unique across the whole project, other
than `localhost`, `ip6-localhost` and `ip6-loopback`, which name loopback.

| Field | Required | Meaning |
|---|---|---|
| `from` | Yes | A `service` or `singleton` definition in the same file. Several declarations may share one definition. |
| `replicas` | No | An integer, 0–4 for a `service` definition and 0–1 for a `singleton`. Omitted or `null` keeps the service's current count; a new service runs one. |
| `public_ports` | No | List of `{port: 1–65535, type: http \| tcp}`, one of each type at most. The service's whole exposure: omitted, `null` or `[]` removes it, endpoints set in the dashboard included; a list replaces it. |

Every deployment declaration in the project contributes its service, and a
definition runs once a declaration instantiates it. Deploying requires at
least one declaration. Renaming a declaration deploys a new service with its
own hostname, references and volume names; the service under the old name
and its volume stay in the project until `uniac service delete` and
`uniac volume delete` delete them.

## Routes: `type: route`

A route names a domain the account has, bought with `uniac domain buy` or
added with `uniac domain add`; the account's domains come from the CLI.

```yaml
storefront:
  type: route
  domain: example.com
  hostnames: [example.com, www.example.com]
  service: web
  port: 8080
```

| `route` field | Required | Meaning |
|---|---|---|
| `domain` | Yes | A domain the account has, whose hostnames the route serves; its hostnames are held once the account holds it. `uniac plan` and the deploy name a domain the account does not have. |
| `hostnames` | Yes | 1–10 distinct hostnames, each `domain` or a name under it, such as `example.com` and `app.example.com`; a wildcard is refused. An account's routes name at most 25 hostnames in all. |
| `service` | Yes | A service name of the project (a deployment declaration's name, in any package). A service not deployed yet is allowed; the route serves it once it exists. |
| `port` | Yes | An integer, 1–65535: the service's listen port. |
| `purge_on_deploy` | No | `true` or `false`, `true` when absent: whether the edge's cache drops what it holds of the hostnames once a new version of the service replaces the old one. `false` keeps the cache across deploys; the route is still purged by `uniac route purge` and when it comes to serve another service. |

A route's resource name is its name in the project: a DNS label, unique
across all packages, as service names are. It is not part of the generated
description or its digest. A route is independent of `public_ports`: a
service with none is reached at the route's hostnames. A file needs at
least one deployment declaration even when it declares routes.
[Routes](https://docs.uniac.ai/composition/yaml.md#routes).

## References inside `env` values

`${{<service>.<VAR>}}` reads a variable the named service declares;
`${{<service>.host}}`, the one builtin, is that service's name, its internal
hostname; `${{self.X}}` reads the declaring service's own value. Chains resolve
transitively. Every `${{` opener must form a valid reference. Service names in
references are local to the package: `uniac plan` rejects a service from
another package or one that does not exist.

Resolution happens when the referencing service's deployment version is
created, against the values the services already serving run with. On a
project's first deploy the siblings are still starting, so their references
are left out, with a warning, until the referencing service's next
deployment.

## Workspaces

A `workspace` document owns its directory tree; each listed `includes` entry
is a **package** with its own `uniac.yaml`, resource names and references.
Paths are literal relative directories below the root; `uniac plan` rejects
globs and nested workspaces and loads exactly the listed manifests.
Root-level `resources` may sit beside `workspace`. The project consists of
the root and its listed packages. Build paths stay relative to the manifest
that declares them, so `build: .` in two packages means two sources.

## A complete composition

An API built from `./api/Dockerfile` listening on 8080, and a private Redis
with durable storage; the API learns Redis's address through a reference.

```yaml
version: 1
runtime: yaml
resources:
  api_definition:
    type: service
    build: ./api
    env:
      CACHE_URL: "redis://${{cache.host}}:6379"
  cache_definition:
    type: singleton
    image: redis:7-alpine
    start_command: "redis-server --appendonly yes"
    volumes:
      - name: data
        size_gb: 1
        mount_path: /data
  api:
    type: deployment
    from: api_definition
    replicas: 2
    public_ports: [{port: 8080, type: http}]
  cache:
    type: deployment
    from: cache_definition
    public_ports: []
```

`api` runs two replicas and is public over HTTPS; `cache` is reachable only
inside the project, as `cache`; its volume is `cache.data`. On the project's first
`uniac deploy`, `cache` is still starting when `api`'s version is created, so
`CACHE_URL` is left out; a second `uniac deploy` sets it. `uniac plan --json` shows the generated
description: a `deployable` with one entry per service, `container.source`
as `ref` or `build`, `kind: singleton`, a declared `replicas` and a declared
`vcpu` and `memory_mib` where they apply, and a digest of the normalized
description, which formatting, ordering and default spellings leave
unchanged and an explicit build `target`, a declared `replicas` or a
declared size changes.

## What `uniac plan` catches

Ownership and included manifests, each file's schema and resource names,
`from` lookups, replica counts, endpoint ports and one endpoint per type, env
counts and lengths, the `size_gb` range, mount paths, unique service names,
build paths on disk, composed volume names, reference targets and variables,
reference cycles, that `vcpu` and `memory_mib` are integers, and each
route's shape and unique route names, all checked locally and offline; size
ranges are checked at deploy, and whether the account holds a route's domain
and the route's service exists when the deploy applies them. A `size_gb` below
the existing volume's is accepted and leaves the volume at its size.
