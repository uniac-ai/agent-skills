# Whole systems in uniac.yaml

Contents: [an application with everything](#an-application-with-everything),
[an agent that keeps its workspace](#an-agent-that-keeps-its-workspace),
[a static site](#a-static-site), [several folders](#several-folders),
[several repositories](#several-repositories), [staging](#staging),
[from a Compose file](#from-a-compose-file), [moving an application in](#moving-an-application-in),
[rules of the file](#rules-of-the-file).

## An application with everything

A website that people open, an API that only the website calls, a worker, a clock, a
database and a queue:

```yaml
version: 0.0.2
resources:
  web:
    type: service
    build: ./web
    env: {API_URL: "http://api:8000"}
    health_check: {http: {path: /health, port: 3000}}
    replicas: 2
    public_ports: [{port: 3000, type: http}]
  api:
    type: service
    build: ./api
    health_check: {http: {path: /health, port: 8000}}
    env: &settings
      DATABASE_URL: "postgres://postgres:${{db.POSTGRES_PASSWORD}}@db:5432/postgres"
      REDIS_URL: "redis://queue:6379"
  worker:
    type: service
    build: ./api
    env: *settings
    start_command: python worker.py
    replicas: 3
  clock:
    type: singleton
    build: ./api
    env: *settings
    start_command: python clock.py
  db:
    type: singleton
    image: postgres:17-alpine
    memory_mib: 1024
    env:
      POSTGRES_PASSWORD: {write_only: true}
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes: [{name: data, size_gb: 10, mount_path: /var/lib/postgresql/data}]
  queue:
    type: singleton
    image: redis:7-alpine
    start_command: redis-server --appendonly yes
    volumes: [{name: data, size_gb: 1, mount_path: /data}]
```

- `worker` and `clock` are the API's image with other programs, and `env: *settings` gives
  them its variables. YAML's `<<: *api` would give them every other field of `api` too, its
  `health_check` included, which can't be left out again.
- `clock.py` stays running, and starts each job when it is due. `type: singleton` keeps a
  second one from doing the same.
- `queue` writes its data to its volume, since Redis otherwise keeps it in memory alone.
- Services start in any order, so each one tries again until the others answer.
- The password is [given once](cli.md#passwords-and-keys), to the first deploy, so the file
  can be in version control.

## An agent that keeps its workspace

```yaml
version: 0.0.2
resources:
  agent:
    type: singleton
    build: .
    memory_mib: 2048
    env: {MODEL_API_KEY: {write_only: true}, WORKSPACE: /workspace}
    volumes: [{name: workspace, size_gb: 10, mount_path: /workspace}]
```

What it writes below `/workspace` outlives each deploy; what it installs elsewhere in the
container doesn't, so that belongs in its Dockerfile. It has a public port only if somebody
calls it over HTTP. Agents that must not see each other's files are services of their own,
each with its volume.

## A static site

The Dockerfile puts the built files into the image of a web server:

```dockerfile
FROM node:22-alpine AS build
WORKDIR /site
COPY . .
RUN npm ci && npm run build

FROM nginx:alpine
COPY --from=build /site/dist /usr/share/nginx/html
```

The service is `type: service` with `build: .` and `public_ports: [{port: 80, type: http}]`.
Under a [route](domains.md#the-cache), Uniac's cache answers for files whose headers allow it.

## Several folders

A root file joins folders that each have a `uniac.yaml` of their own:

```yaml
version: 0.0.2
workspace:
  name: payments
  description: Payments API and background processing
  includes: [./api, ./jobs]
```

They deploy together, to the one project that the root is linked to, whichever folder the
command runs in. The root's file can have `resources` too. Names are unique across all of
them. `includes` lists every folder below the root that has a `uniac.yaml`, without globs. A
build path is relative to the file that has it. A `${{…}}` reference stays within one file:
a service in another folder is called by its name, written out.

## Several repositories

Each repository has a `uniac.yaml` with services and routes of its own names, and is linked
to the same project. A deploy from one leaves the others' services alone, as long as nobody
uses `--destructive`. A service of another repository is called by its name; a `${{…}}`
reference to it isn't possible.

## Staging

```sh
uniac deploy --project shop-staging --create-if-missing   # the folder stays linked to the real one
```

It gets its own services, addresses and empty volumes, and its own value for each
[variable without one in the file](cli.md#passwords-and-keys), such as a key. What else
differs needs a copy of the file: a route's host name can be served in only one project, so
give staging another, or its `uniac.app` address.

## From a Compose file

| Compose | uniac.yaml |
|---|---|
| a service | `type: service`; `type: singleton` if it has a volume or must be alone |
| `build`, `image` | the same |
| `command`, `entrypoint` | `start_command`, which replaces both |
| `environment` | `env`. `${KEY}` isn't filled in: write the value, or `{write_only: true}` for a secret |
| `ports: ["8080:80"]` | `public_ports: [{port: 80, type: http}]`, only for what the internet may open |
| `ports: ["127.0.0.1:5432:5432"]`, `expose` | nothing: services reach each other on every port, over TCP alone |
| a named volume | an entry of `volumes`, with a size |
| a folder of the computer, such as `./conf:/etc/app` | `COPY` it into the image |
| a volume that several services share | one of them holds it, and the others call that one |
| `healthcheck` | `health_check`, with the path and the port that it asks for over HTTP; nothing for any other command. An image's own `HEALTHCHECK` isn't used either |
| `depends_on` | nothing: the application tries its connections again |
| `restart` | nothing: Uniac starts a process again when it ends |
| `deploy.replicas`, `mem_limit` | `replicas`, `memory_mib` |

An application without a Dockerfile needs one: its base image, what it installs and builds,
and its start command, listening on `0.0.0.0`.

## Moving an application in

1. **Ask the user** what the files can't tell:
   - how long the site may be down, and at what hour;
   - which data moves, and how large it is;
   - whether the new database may get the old one's address and password, to copy it from there;
   - which secrets the application needs, and who runs the domain's DNS;
   - whether the cost and the account's credit are fine with them.
2. **Describe it** and deploy it beside the old one, which keeps serving. Test it at its
   `uniac.app` address, with a copy of the data.
3. **Move the data** when the user says so. Try it once while the old one still serves, which
   shows how long it takes. Then stop what writes to the old database, and let the new one
   fetch it from there. The new Postgres is of the same version or a newer one. The old
   address, password and all, comes from a variable of your shell:
   ```sh
   printf %s "$OLD_DATABASE_URL" | uniac ssh db 'pg_dump "$(cat)" -Fc | pg_restore -U postgres -d postgres -1 --no-owner --no-acl'
   ```
   It goes in whole or not at all, so run it again after a break. To replace a trial's copy,
   add `--clean --if-exists`, and never once the application writes to the new database.
   Everything in it then belongs to `postgres`. Compare the number of rows on both sides
   before you go on.
4. **Move the domain last,** as [a live site](domains.md#a-name-that-the-user-has) does.
5. **Keep the old host** until the user has seen the new one work, and says that it can go.

## Rules of the file

- **An unknown field, or one without a value,** is refused. Only a variable can be `""`, or
  `~` for a value that is [given outside the file](cli.md#passwords-and-keys).
- **A name** has lowercase letters, digits and dashes, and at most 63 characters.
- **`build`** is a folder, or `{root, context, dockerfile, target}`: `root` is relative to the
  file and stays below it; `context` (default: the root) and `dockerfile` (default:
  `Dockerfile`) are relative to `root` and stay below it. Images are for `linux/amd64`.
- **`start_command`** has at most 1,024 characters. It is split as a shell would, and run
  without one: `sh -c '…'` for a pipe or a variable.
- **`health_check`** needs both its path and its port, which can be any port that the
  application listens on, public or not.
- **`env`** takes 64 variables of 4,096 characters each. `${{db.VAR}}` names a variable that
  `db` declares, `${{db.host}}` its name, and `${{self.VAR}}` one of the service itself.
- **A volume** has 1 to 4,096 GiB, and a mount path other than `/`. A new one holds
  `lost+found`, so a program that wants an empty folder gets one below the mount.
- **A deploy never makes a volume smaller,** and one whose name is new starts empty.

[All fields](https://docs.uniac.ai/resources/service.md#configuration),
[the format](https://docs.uniac.ai/composition/yaml.md),
[volumes](https://docs.uniac.ai/resources/volume.md)
