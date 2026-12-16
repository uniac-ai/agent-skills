# Platform behavior

What Uniac does with a deployed composition, compressed. Complete contracts:
[How Uniac works](https://docs.uniac.ai/index.md),
[Service](https://docs.uniac.ai/resources/service.md),
[Volume](https://docs.uniac.ai/resources/volume.md),
[Domains and routes](https://docs.uniac.ai/resources/domain.md).

## Services, replicas and versions

- A service's identity (name, endpoints, volume) persists
  across replica replacements and deployment versions.
- Each deploy compares a declaration, as written, with its service's newest
  **deployment version**. An unchanged declaration changes nothing, and no
  version is made; after a failed deploy, it tries that deploy again on the
  same version. A change of only `replicas` or `public_ports` is applied in
  place to an `active` version whose deploy succeeded, adding or removing
  only the replicas the count needs; any other change (image, start command,
  `env`, size, volume) makes a new version. The newest successful version
  serves and older ones retire. A deploy succeeds once the containers it adds
  are started and those it replaces or drops are removed, `replicas: 0`
  included; a container
  that exits after starting does not fail it, and one that cannot start
  does. A
  service keeps its type: a deploy that switches it between `service` and
  `singleton` is rejected.
- **Stateless** services run interchangeable replicas; connections may land on
  any of them. The declaration's `replicas` (0–4) sets the count on each
  deploy; without it, a deploy keeps the service's count, set in the
  dashboard or by an earlier deploy, including zero, and a new service starts
  with one replica. `uniac status` reports requested, effective and observed
  counts.
- **Singleton** services run at most one replica: `replicas` and the
  dashboard accept 0 or 1.
  Replacement stops the old replica first, so each version change has a gap;
  a successor that fails to start leaves the service stopped.
- Each replica runs as an **instance**, `healthy` while its container's
  process runs; it receives new connections only while `healthy`, and
  connections before the application listens are refused. The platform
  restarts a container whose process exits (`unhealthy` meanwhile); after
  five consecutive restarts that each ran for less than a minute, the
  container stays stopped (`failed`). Services start independently of one
  another.
- An instance's **key** is a UUID it keeps for its life, across a move to
  another node; a new version, a size change, a scale-up and the replacement
  of a `failed` instance start instances with new keys.
- **Logs** are kept with an instance's placement on its node: what it writes
  to stdout and stderr, for its current run and the run before it (a run is
  one container start), each run's last 8 MiB, across restarts and while
  `failed`. They go with the instance when a deploy replaces its version, a
  scale-down, pause or delete removes it, or the platform replaces it after
  it failed; a move starts its runs over. An instance whose container never
  started has none.
- An **exec** runs one command to completion in a running instance's
  container, as the container's own process: the image's user, the
  instance's environment and working directory, its hardening and limits (a
  command's CPU, memory and processes count against the instance's size),
  with no shell added and no terminal. A command is 1 to 256 strings (64 KiB
  together), stdin at most 1 MiB, the timeout a fixed 120 s; output
  past 16 MiB across both streams is counted, not sent. At the timeout or a
  disconnect the command's own process gets SIGTERM, then SIGKILL 5 s later;
  processes it started (the rest of a pipeline or script, background ones)
  are not signalled and keep running. A stream cut on the way stops the
  command the same way and reports no outcome. An account holds 4 open execs
  and an instance 2. An instance that is not running refuses it with its
  state. Each exec runs the command again, and a refusal that the platform
  cannot run it now can follow a command that started and was stopped. The
  platform records every exec for its operators (who, which command, how it
  ended); stdin and output are not recorded.
- A **terminal** runs a program interactively in a running instance's
  container, as an exec's command runs, with `TERM=xterm` and a
  pseudo-terminal of the requested size (80 by 24 by default). Its command is
  1 to 256 strings, at most 512 bytes together. It ends with `exited`,
  `idle` (15 minutes without input), `deadline` (1 hour),
  `container_stopped` or `start_failed`, or when its connection closes or is
  lost (including platform updates and 45 s without a message from the
  client); its program then gets SIGHUP, then SIGKILL 5 s later, and
  background processes keep running. Nothing resumes a terminal; `tmux` or
  `screen` inside keeps a session. An account holds 4 open terminals and an
  instance 2, counted apart from execs. The platform records who opened which
  program, its size and how it ended, not what was typed or printed.
- A `start_command` replaces the image's `ENTRYPOINT` and `CMD`; the image
  itself is unchanged.

Details: [Runtime and deployment versions](https://docs.uniac.ai/resources/service.md#runtime-and-deployment-versions),
[Instances](https://docs.uniac.ai/resources/service.md#instances),
[Logs](https://docs.uniac.ai/resources/service.md#logs),
[Exec](https://docs.uniac.ai/resources/service.md#exec),
[Terminal](https://docs.uniac.ai/resources/service.md#terminal).

## Size

- `memory_mib` is a hard limit for a container's processes together: past
  it, a process is OOM-killed. `vcpu` is a ceiling on shared CPU.
- A size belongs to a version: a deploy that declares another size makes a
  new version, one that omits a value keeps the service's current value, and
  a new service gets 1 vCPU and 512 MiB. A version from before sizing, at
  256 MiB, moves to 512 MiB when a new version omits `memory_mib`.
- Each replica's memory is reserved on its node. A replica no node has room
  for stays `starting`, and its deploy stays in progress until a node has
  room. Deleting the service always ends the wait; a lower replica count set
  in the dashboard replaces a waiting change to the serving version's count;
  a new singleton deploy replaces it; a new stateless deploy replaces it
  only once running, so it must fit beside the serving version and the
  waiting version's placed replicas. A stateless deploy needs room for the
  new version beside the old; a singleton's old replica stops first, so it
  can stay stopped until room appears, even at the same size.

Details: [Size](https://docs.uniac.ai/resources/service.md#size).

## Observed state (`uniac status`)

| Fact | Meaning |
|---|---|
| Serving version `v<N>` | The deployment currently serving. |
| Lifecycle | `preparing`, `active`, `retiring`, `retired`; only non-`active` phases are printed. |
| Size | The serving version's vCPUs and memory in MiB. |
| Replicas | Requested count, effective count after platform policy, observed count of `healthy` or `unhealthy` instances (unreported while a replica cannot be observed). |
| Instances | Each instance's status — `starting`, `healthy`, `unhealthy`, `failed`, `terminating`, `unknown` — and start time, a previous version's included while it stops. |
| Deploying | An in-flight task and its current step. |
| Hold | A platform-side reason the service is not converging. |
| Warning | A non-fatal platform condition, such as a reference left out. |

A missing row leaves that fact unknown: reports leave out rows they could
not read, `lifecycle` when it is `active`, and `replicas` when the requested
and effective counts match.

## Networking

- Private: inside its project, every service is reached at its name, on any
  port the application listens on.
- Public: `http` gives an `https://<hostname>` address that Uniac issues on the
  shared edge, and a request times out after 60 seconds. `tcp` gives a
  Uniac-issued public hostname and an allocated port, which stays allocated
  while the endpoint exists. Both forward to the application's declared
  listen port. Each service has one endpoint of each type at most, on ports
  1–65535.
- The application chooses its listen port and the endpoint names it; an
  application that reads `PORT` gets it from a declared `env` value.
- Outbound: connections to public addresses pass on every port except TCP
  25, which is reset; mail goes through a provider's submission ports (465,
  587) or its HTTPS API.

Details: [Networking and endpoints](https://docs.uniac.ai/resources/service.md#networking-and-endpoints).

## Domains and routes

- A domain belongs to the account, bought through Uniac or run by the
  account's own DNS provider. Uniac buys a name for one year from its
  registrar and registers it with Uniac as the registrant and WHOIS privacy
  on. It sells a top-level domain its registrar sells for one year with
  WHOIS privacy, no registry fields, no nameserver check and ASCII names, at
  most $100 a year, first year and renewal. The set is read each day;
  `uniac domain tlds` lists it with each one's prices.
- A purchase: the price is read (the registrar's one-year price and renewal
  price), a person approves or declines it
  from the bell in the dashboard, availability is read again, the account's
  card is charged, then the domain is registered.

| Phase | Meaning | Next step |
|---|---|---|
| `requested` | Price being read | Wait |
| `awaiting_approval` | Price known; waits for a person | Approve or decline at https://uniac.ai/approvals |
| `awaiting_payment`, `registering` | Approved; charging, then registering | Wait |
| `active` | Held until its expiry | Auto-renew on or off |
| `expired` | Ended without a renewal | — |
| `unavailable` | `taken` (registered, or another account is buying it) or `premium` (sold at a premium price, which Uniac does not offer) | Retry if it may have come free |
| `declined` | A person declined | Retry to ask again |
| `payment_failed` | `card_declined` or `no_payment_method`; nothing registered | Fix or add the card, then retry |
| `registration_failed` | `registry_refused` after payment | Uniac refunds the charge; retry starts a new purchase |

- Renewal: auto-renew is on from the request; the renewal is charged from
  30 days before expiry, a failed charge tried again daily until expiry, and
  the registration extended a year once paid. With auto-renew off nothing is
  charged and the domain expires; a renewal already charged completes.
  Turning auto-renew off is how a bought domain is let go.
- A name the account's own DNS runs (source `external`), at or under a
  registrable domain, is `verifying` until its DNS delegates to it, then
  `active`. It lists the records to publish: `CNAME _acme-challenge.<name>`
  to its own label in Uniac's challenge zone, `CNAME *.<name>` to the edge
  name, and at the name a `CNAME`, or at an apex an `ANAME` (an `ALIAS` or a
  flattened `CNAME` does the same) with an `A` record per edge address as
  its alternative, each a plain DNS record, never a proxied one (Cloudflare's
  orange cloud answers its own addresses). A route hostname two labels or more below the name adds
  its own `CNAME _acme-challenge.<hostname>` while a route holds it. The
  edge reads the delegation every five minutes; the
  domain whose label has been delegated for 10 minutes holds the name, and
  each other account's claim reads `verifying` with `delegated_elsewhere`.
  While no label is delegated, the holder stays. At most 10 per account and
  8 claims per name; a name that is, or is under, a domain bought through
  Uniac is refused. Deleting one ends the claim at once, in any phase.
- A hostname is held by the active domain with the most specific name
  covering it, of any account: `example.com` and `shop.example.com` can be
  two accounts'.
- A route belongs to a project: a DNS-label name, a held `domain`, 1–10
  `hostnames`, each the domain or a name under it (no wildcards), a `service`
  and its listen `port`. An account's routes name at most 25 hostnames.
- A route holds a hostname when its account holds the domain that holds the
  hostname (`active`) and no earlier route holds it: one route per hostname across the platform, the
  earliest created, the next taking over when it lets go. Holding is decided
  after each route change and each change to the account's domains.
- A held hostname is `ready` once the edge confirms it serves the name with
  its certificate, and, on an external domain, the name resolves only to the
  edge's IPv4 addresses: set up, and reaching the service at
  `https://<hostname>` once the project has it (404 until then). It's
  `pending` before that, and whenever the edge stops confirming it.
  `refused` is `domain_not_held`, `in_use` or `under_another_domain` (a
  more specific domain another account holds covers it). A route's state says nothing about whether the application
  answers on the port.
- A route is independent of `public_ports`, may name a service not yet
  deployed (shown as no service), and stays until deleted. An update keeps
  serving the hostnames it keeps; a delete stops serving at once.
- A route's purge empties what the edge's cache holds of each hostname the
  route holds, and answers at once. Each held hostname's purge reads
  `pending` until the cache holds nothing of it from before, then `done`; a
  hostname never purged reads `done`. A hostname that comes to lead to
  another service, or to none, is purged too.
- The edge's cache stands in front of every held hostname. A `GET` or `HEAD`
  without `Range` or `Upgrade` is answered from a copy when the cache holds
  one, keyed by hostname, path with query and each `Vary` header but
  `Accept-Encoding`; one it holds none for reaches the service as a `GET`
  (`Accept-Encoding: gzip` or none). Other requests,
  and a service's public endpoints, reach the service as sent. Responses
  carry `x-cache: HIT` or `MISS`, with `Age`.
- A copy's lifetime is `CDN-Cache-Control`'s `max-age` where present, else
  `s-maxage`, `max-age`, a future `Expires`, with `stale-while-revalidate`;
  a response without one is not kept. Kept out: `no-store`, `no-cache` or
  `private` (from `CDN-Cache-Control` where present), `Set-Cookie`,
  `Vary: *`, `text/event-stream`, `Content-Length` over 100 MiB. A request
  with `Authorization` or `Cookie` uses a copy only when the response has
  `public` or `s-maxage`, or any `CDN-Cache-Control`. A copy also leaves
  after a new version of the route's service has replaced the old one, unless
  the route sets `purge_on_deploy: false`.

Details: [Domains](https://docs.uniac.ai/resources/domain.md#domains),
[Top-level domains](https://docs.uniac.ai/resources/domain.md#top-level-domains),
[Routes](https://docs.uniac.ai/resources/domain.md#routes),
[Hostnames](https://docs.uniac.ai/resources/domain.md#hostnames),
[Caching](https://docs.uniac.ai/resources/domain.md#caching),
[Purge](https://docs.uniac.ai/resources/domain.md#purge).

## Environment

- Values are strings: up to 64 variables per service, names up to 128 and
  values up to 4096 characters. Undeclared variables keep the image's
  defaults.
- References (`${{other.VAR}}`, `${{other.host}}`, `${{self.VAR}}`) resolve
  when the referencing service's deployment version is created, against the
  values the services already serving run with, and stay with that version.
  On a project's first deploy the siblings are still starting, so their
  references are left out with a warning.
- A deploy compares `env` as written, references unresolved: a left-out
  reference is filled in, and another service's new or changed value picked
  up, only by the service's own next new version, which a change to its own
  declaration makes. Changing `env` ships a new version and restarts the
  service's replicas.
- Values are stored with the deployment as written, and the dashboard shows
  the serving version's values.

Details: [Environment and references](https://docs.uniac.ai/resources/service.md#environment-and-references),
[Resolution](https://docs.uniac.ai/resources/service.md#resolution).

## Volumes

| Event | Effect |
|---|---|
| Declaring a new `name` on a singleton | Provisions a fresh volume (containing `lost+found`), named `<service>.<name>`, up to 127 characters. |
| Declaring a name no service is bound to | Binds it with its data, even at a different `mount_path`. |
| Declaring a name another service is bound to | Rejected: a volume is bound to one service at a time. |
| Declaring a volume being deleted | Rejected when the deploy is submitted. |
| Declaring an existing volume with a `size_gb` above its requested size | Grows it: the deploy makes a new version and completes without waiting, and the running container sees the space within seconds, without a restart. |
| Declaring an existing volume with a `size_gb` at or below its requested size | Accepted, and nothing changes: the volume keeps its size, a pending growth stays pending, and the size alone makes no new version. |
| Removing the declaration, or deleting the service | Unbinds it; the data stays in the volume, which the project lists as `available` once its storage is released. |
| Deleting the volume (dashboard, name confirmation) | Destroys the data; the volume is gone once its storage is released. Rejected while a service is bound to it. |
| Deleting the project | Destroys every volume, bound or not. |

`size_gb` is 1–4096 GiB and a minimum: a deploy raises a volume's requested
size and never lowers it, and a volume never shrinks. The requested size is
the volume's size except while a growth is pending: until the storage has
grown, the requested size is above the size, and the growth is retried. The
dashboard's volume window requests a size without a deploy: **Grow** takes a
size at or above the volume's size, and **Withdraw**, offered while a growth
is pending, requests the volume's own size, which withdraws the growth. A
volume still being created takes the largest size declared for it. Storage is
charged at the volume's size, the grown size from the minute the volume shows
it. A singleton service is bound to at most one volume.
Whole-project `uniac status` lists volumes with size and state (`bound`,
`available`, `provisioning`, `releasing`, `deleting`).

Details: [Volume](https://docs.uniac.ai/resources/volume.md),
[Lifecycle](https://docs.uniac.ai/resources/volume.md#lifecycle),
[States](https://docs.uniac.ai/resources/volume.md#states).

## Projects and the dashboard

- A project keeps live state independently of the description: a service
  or route removed from `uniac.yaml` stays until it is deleted. Deleting the
  project deletes its routes; the account's domains stay.
- The dashboard at https://uniac.ai shows projects, volumes and, per
  service, its state, public endpoints, deployment activity and resource
  usage. It sets replica counts, changes public endpoints, and deletes
  services, volumes and projects, each confirmed by typing its name; the CLI
  deletes services and volumes too. Deleting a service reports `terminating`
  until removal completes;
  see [Dashboard and removal](https://docs.uniac.ai/resources/service.md#dashboard-and-removal).
- Project names match `^[a-z][a-z0-9-]{0,62}$` and are unique per account;
  the platform assigns a slug used in the project's gateway URL and in
  bindings. The dashboard addresses a project by name:
  `https://uniac.ai/projects/<name>`.
- The dashboard's https://uniac.ai/approvals lists pending approvals, each
  naming the domain and its prices, with Approve and Decline; only a person
  signed in there decides one, and its bell opens the same list.
  https://uniac.ai/domains lists the account's domains, with Retry for a
  failed purchase and Auto-renew for an active domain.
