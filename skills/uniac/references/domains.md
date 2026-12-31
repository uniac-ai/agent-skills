# Domains, routes, DNS records and the cache

A **domain** belongs to the account, a **route** to a project. A name works once the account
holds its domain and a deployed route names it, in either order.
[Domains and routes](https://docs.uniac.ai/resources/domain.md) has the exact states and limits.

Contents: [a new name](#a-new-name), [a name that the user has](#a-name-that-the-user-has),
[the route](#the-route), [a private address](#a-private-address),
[where a host name stands](#where-a-host-name-stands),
[DNS records on a bought name](#dns-records-on-a-bought-name), [the cache](#the-cache),
[letting a name go](#letting-a-name-go).

Start with `uniac domain list`. A domain that is `active` needs only a route.

## A new name

1. **`uniac domain search <word>`** lists what can be bought, with both prices, and ends with
   the command for more. `uniac domain check <name>` asks about one.
2. **Ask the user** for a yes to the exact name, its price for the first year, and its price
   for each later one.
3. **`uniac domain buy <name>`** starts the purchase, and charges nothing yet.
4. **The user approves it** at https://uniac.ai/notifications. Then the card is charged, and the
   name is registered, with Uniac as the registrant.
5. **`uniac domain list`** says `active`, or why it failed and what comes next.
   `uniac domain retry <name>` is a new purchase, so ask again first.

A name that is taken, sold at a premium, or under a trademark can't be bought. A bought name
renews each year, at the price of then, from 30 days before its end.

## A name that the user has

It stays with its registrar, at no charge. `uniac domain add <name>` prints the records for its
DNS, and `uniac domain list` prints them again. The user publishes them, or you with access to
their DNS:

| Record | What for |
|---|---|
| `CNAME _acme-challenge.<name>` | Proves that the name is the account's, and renews its certificate. It stays for good. |
| `CNAME *.<name>` | Every name below it that has no record of its own. |
| `CNAME <name>`, or `ANAME` at the top, as of `example.com` | The name itself. Without `ANAME`, take `ALIAS`, a flattened `CNAME`, or the `A` records after `or instead`. |

- **None goes through a proxy.** At Cloudflare, set each to **DNS only**.
- **A name that a route serves leads to Uniac alone.** Its other `A` and `AAAA` records go.
- **The domain is `active`** usually within 20 minutes.
- **A live site moves last,** so that visitors notice nothing:
  1. Publish `_acme-challenge.<name>` alone, and wait until the domain is `active`.
  2. Deploy the route, and wait until `uniac domain list` says `serving at the edge`: now the
     certificate is there.
  3. Change the site's own records to those that were printed, when the user says so. Mail
     records stay as they are.
- **`the name's DNS delegates to another account`** means that the published
  `_acme-challenge` isn't the one printed here.

## The route

```yaml
  storefront:
    type: route
    domain: example.com
    hostnames: [example.com, www.example.com]
    service: web
    port: 8080
```

`hostnames` has 1 to 10 names, each the domain or below it, and no wildcard. The service needs no
public port for it. A host name that the file gives to another route moves there, and is served
all the while. A name two levels below the domain, as `a.b.example.com`, needs an
`_acme-challenge` record of its own, which `uniac domain list` shows once a route names it.

`uniac route list` also shows a route for each public port, such as `web-http`. That one
follows `public_ports`, and is changed there.

## A private address

`access: private`, on a route or on a public port of `type: http`, lets in only who is signed in to
the account that owns the project. Uniac's edge checks each request, before the service gets it:

| Who asks | What they get |
|---|---|
| A person with a browser | The sign-in at uniac.ai, then the page that they wanted. That holds for up to 12 hours, at this host name alone. Another account is refused. |
| A program with a token | The service's answer. |
| Everything else, such as a webhook, a monitor, or `curl` as it is | `401`, `sign in with uniac to open this address`. What these call has to be public. |

```sh
curl --cookie "__Host-uniac-access=$(uniac route token web-http)" https://web-k3x9.uniac.app
```

- **A token** opens one host name for 12 hours, or for what `--expires` says, from `1h` to `30d`. It
  does so for whoever has it, so keep it out of files and logs. For a route with several names,
  `--hostname <name>` says which. Deleting the route ends it early.
- **A page can't call another private address.** Give a site and the API that it calls one host name.
- **The service** sees nothing of the sign-in. Its own cookies and `Authorization` arrive as they were
  sent, and the project's other services call it by name as before, without a token.
- **The file has to say it.** It takes CLI 0.3.55 or later, in a deploy job too: an older one
  refuses `access`. Without the line the deploy works, and opens the address.
- **To close an address at once,** deploy that change alone. If the same deploy brings a new version
  of the service, a route closes only when that version runs.

## Where a host name stands

| `uniac route list` says | What to do |
|---|---|
| `ready at https://…` | Request it: `ready` says nothing about the application. |
| `set up at …, but answers 404` | Deploy the service that the route names. |
| `pending` | Wait some minutes. For a name that the user has, check that it leads to Uniac alone, and through no proxy. |
| `refused, no active domain of the account covers it` | Buy or add the domain, or wait until it is `active`. No other deploy is needed. |
| `refused, another route holds it` | The first route that named it has it, in any project. Take it out there. |
| `refused, it's under a domain another account holds` | Another account has the closest domain above it. |

## DNS records on a bought name

For mail, or to prove the name to another service:

```sh
uniac domain record-add example.com MX @ smtp.google.com --priority 1
uniac domain records example.com                  # with the id of each
uniac domain record-remove example.com <id> --silent
```

- `MX` stands at `@`, the domain itself, beside a route for the same name. `TXT` stands at `@` or
  at a name that begins with `_`, such as `_dmarc`. `CNAME` stands only at a name that begins
  with `_`. For a website's name, such as `www`, use a route.
- A `TXT` has at most 255 characters. For a longer DKIM key, take the `CNAME` that the mail
  provider offers.
- To change a record, remove it and add the new one.

## The cache

Uniac's cache stands in front of every public host name of a route on the account's domains, and
answers for the service. What it answers is free, and isn't billed as traffic. It keeps only a response
whose headers give it a lifetime: `CDN-Cache-Control`, for this cache alone, else `Cache-Control`
with `s-maxage` or `max-age`, else `Expires`. It keeps none with `no-store`, `no-cache`, `private`,
`Set-Cookie` or `Vary: *`. So give a page that is the same for every visitor a lifetime, and never a
personal one. `x-cache: HIT` or `MISS` in a response says who answered.

It is emptied by a deploy that replaces the service's containers, unless the route has
`purge_on_deploy: false`, and by `uniac route purge <route>`. An address under `uniac.app` has no
cache, and neither has a private one.

## Letting a name go

`uniac domain auto-renew <name> off` lets a bought name end with its year. It takes a login, not an
API token. `uniac domain delete <name>` ends an added domain at once; of a bought one it removes
only a purchase that failed, or a name whose year is over. Its routes stay, and their host names
stop.
