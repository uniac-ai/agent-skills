# Domains, routes and DNS records

A **domain** belongs to the account and can serve several projects. A **route**
belongs to a project and sends names under a domain to one of its services. A
name works once the account holds the domain and a deployed route names it, in
either order. Complete contracts:
[Domains and routes](https://docs.uniac.ai/resources/domain.md),
[what the CLI prints](https://docs.uniac.ai/cli/output.md#domains-routes-and-approvals).

Contents: [buying a name](#buying-a-name),
[adding a name the user owns](#adding-a-name-the-user-owns), [routes](#routes),
[the edge's cache](#the-edges-cache),
[DNS records on a bought domain](#dns-records-on-a-bought-domain),
[deleting a domain](#deleting-a-domain).

Start with `uniac domain list`. A domain that is `active` needs only a route. A
name the user owns, with DNS at another provider, is
[added](#adding-a-name-the-user-owns), at no charge. Only a new name is bought.

## Buying a name

A purchase charges the account's card now and again every year, so the user
picks the name, sees both prices, and agrees before you start it.

1. **Find a name.** `uniac domain search <label>` lists the names that can be
   bought now, with first-year and renewal prices, for 50 top-level domains at a
   time; its last line is the command for the next 50. `uniac domain check
   <name>` asks about one name. Both use up the account's 100 registrar lookups
   an hour, so run a further batch only when the user wants more.
2. **Ask the user** for a yes to the exact name, its price for the first year
   and its renewal price.
3. **`uniac domain buy <name>`** starts the purchase. It charges nothing yet.
4. **A person approves it** at https://uniac.ai/approvals; you cannot. Give the
   user the link; `uniac approval list` shows what waits and what was decided.
   After the approval, the card is charged and the name registered, with Uniac
   as the registrant.
5. **`uniac domain list`** shows it `active`, or why the purchase failed and
   what comes next. `uniac domain retry <name>` is a new purchase, so ask again
   first. If a registry refuses a name after the charge, Uniac refunds it.

A name that is `taken`, `premium` or under a `trademark_claim` cannot be bought.
`uniac domain tlds` lists the top-level domains sold.

A bought domain renews each year, at the registrar's price then, from 30 days
before it expires. To let it go, ask the user, then run
`uniac domain auto-renew <name> off`: it stays `active` until it expires. The
command takes a login, not an [API token](operations.md#api-tokens). At
https://uniac.ai/domains, the user can turn renewal off and on and retry a
purchase.

## Adding a name the user owns

`uniac domain add <name>` takes a name such as `example.com` or
`shop.example.com` and prints the records to publish. The user, or you with
access to their DNS, publishes them exactly as printed:

| Record | For |
|---|---|
| `CNAME _acme-challenge.<name>` | Proves that the account holds the name, and renews its certificate. Keep it for good. |
| `CNAME *.<name>` | Every name under it. |
| `CNAME <name>`, or `ANAME` at an apex such as `example.com` | The name itself, if a route serves it. A provider without `ANAME` uses `ALIAS`, a flattened `CNAME`, or the `A` records after `or instead`. |

- **Publish plain DNS records.** A proxied record hides the target, and the
  domain never turns `active`. Cloudflare proxies a new `CNAME` by default, so
  set each to DNS only.
- **A name a route serves must resolve to Uniac alone.** Remove its other `A`
  and `AAAA` records. `*` does not cover a name with a record of its own, such
  as an existing `www`: point that record at Uniac too.
- **A live site moves last.** Publish `_acme-challenge` first, and deploy the
  route once the domain is `active`. Change the records of the site's own names,
  at a moment the user picks, only once `uniac domain list` also says
  `serving at the edge`: then its certificate is there. The route's names turn
  `ready` only after that change. Mail records stay as they are.
- **The domain turns `active`** usually within 20 minutes of publishing.
  `uniac domain list` shows it, and keeps listing the records.
- **A name two or more levels below the domain**, such as `a.b.example.com`,
  needs an `_acme-challenge` record of its own, which `uniac domain list` shows
  once a deployed route names it.
- **`the name's DNS delegates to another account`** means that the published
  `_acme-challenge` record is not the one printed here. Whoever runs a name's
  DNS decides which account holds it, also for a name below another account's.

## Routes

```yaml
  storefront:
    type: route
    domain: example.com
    hostnames: [example.com, www.example.com]
    service: web
    port: 8080
```

| Field | Meaning |
|---|---|
| `domain` | A domain the account has, or is getting. |
| `hostnames` | 1–10 names: the domain itself or names under it, no wildcard. An account's routes have at most 25 on the account's domains. |
| `service`, `port` | The service and its listen port. The service is one of the file's or another that the project has; `uniac deploy --destructive` takes only one of the file's. |
| `purge_on_deploy` | `false` keeps the edge's cache when a deploy replaces the service's replicas. `true` when absent. |

`uniac deploy` creates or updates the declared routes, each after its service,
and waits for none of their hostnames. `uniac route list` shows where each
hostname stands:

| State | What to do |
|---|---|
| `ready at https://…` | Request it: `ready` says nothing about the application. |
| `set up at …, but answers 404` | Deploy the service the route names. |
| `pending` | Wait a few minutes. On an added domain, check that the name resolves only to Uniac. |
| `refused, no active domain of the account covers it` | Buy or add the domain, or wait until it is `active`. The route then takes the name without another deploy. |
| `refused, another route holds it` | One route holds a hostname, the first that named it, in any project. Remove it there. |
| `refused, it's under a domain another account holds` | Another account's domain is the closest one above it. |

`uniac route delete <name>` stops a route's hostnames at once. Taking the route
out of `uniac.yaml` does not. A hostname that the file gives to another route
moves there and stays served, and a route left with none is deleted, so a route is
renamed by changing its key. A deploy also deletes a route whose service the
project no longer has.

The list also has a route for each
[public endpoint](../SKILL.md#making-a-service-public), such as `web-http` at
`web-k3x9.uniac.app` for the service `web`. It follows the service's
`public_ports`: change or remove it there.

## The edge's cache

A route's hostnames on the account's domains have a cache in front of the
service; an `http` public endpoint's address has none. The cache is free, and
its answers are not billed as egress, so give a response that is the same for
every visitor a lifetime. The cache keeps only a response whose headers state
one: `CDN-Cache-Control`, for the edge alone, else `Cache-Control` with
`s-maxage` or `max-age`, else `Expires`. It keeps none with `no-store`,
`no-cache`, `private`, `Set-Cookie` or `Vary: *`. For a request with a cookie or
an `Authorization` header, it uses only responses marked `public`, `s-maxage` or
`CDN-Cache-Control`, so never mark a personal page that way. `x-cache: HIT` or
`MISS` on a response says who answered.

A deploy that replaces the service's replicas empties the route's cache, and so
does `uniac route purge <name>`, for content that changes without a deploy.

## DNS records on a bought domain

For mail, or to prove the domain to another service. A domain the user added has
its records at their own provider.

`uniac domain record-add <name> <type> <host> <value> [--priority <n>]` adds a
record, `uniac domain records <name>` lists them with their ids, and
`uniac domain record-remove <name> <id>` removes one.

- `MX` goes at `@`, the domain itself, with a priority. `TXT` goes at `@` or at
  a name that starts with `_`, such as `_dmarc`. `CNAME` goes only at a name
  that starts with `_`, such as `selector1._domainkey`. For a website name such
  as `www`, use a route.
- A `TXT` value has at most 255 characters, too few for a 2048-bit DKIM key: use
  the `CNAME` the mail provider offers for DKIM.
- At most 20 records. To change one, remove it and add the new one.
- A record added before the domain is `active` is written once it is.

## Deleting a domain

`uniac domain delete <name>` ends an added domain in any phase. Of a bought one
it removes only a purchase that failed or was declined, or a domain that
expired. Its routes stay, and their hostnames stop. Like `record-remove` and
`route delete`, it asks for a typed name, as
[every delete](operations.md#deleting) does.
