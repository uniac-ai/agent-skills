# Uniac

Deploy, host and run web apps, websites, agents, databases and background workers on
[Uniac](https://uniac.ai), the cloud platform for AI agents. This plugin holds
one skill, `uniac`, which gives your coding agent an expert's working knowledge
of the platform: it describes your application, deploys it, checks that it
answers, and finds out why when it doesn't.

## What to ask for

- "Deploy this project to Uniac and give me its address."
- "Host this app on Uniac with a Postgres database."
- "Run this script on Uniac as a background worker."
- "My last Uniac deployment failed. Find out why and fix it."
- "What does this project cost a day on Uniac, and how long will my credit last?"

## Install

In Claude Code:

```
/plugin marketplace add uniac-ai/agent-skills
/plugin install uniac@uniac
```

In Codex:

```sh
codex plugin marketplace add uniac-ai/agent-skills
codex plugin add uniac@uniac
```

In Grok Build and other agents:

```sh
npx -y skills@1.5.15 add uniac-ai/agent-skills -g
```

The [setup guide](https://docs.uniac.ai/setup) says how to update a copy that you
installed in one of these ways.

Deploying takes an agent that can run commands on a machine with Node 18 or later
and Docker running, and a Uniac account, which you can create when the agent asks
you to sign in. What you run is paid from the account's credit
([pricing](https://uniac.ai/pricing.md)).

## What your agent does with it

The plugin is text for your agent to read: it has no hooks, servers or scripts, and
nothing in it runs by itself. The skill has your agent do the following.

- **Run the `uniac` command**, a compiled program from the npm package
  [`@uniac/cli`](https://www.npmjs.com/package/@uniac/cli). Your agent asks you before it
  installs it with `npm install -g`, and before it updates it. The command sends Uniac your
  application's images, which it builds with Docker or pulls; what your `uniac.yaml` says,
  environment variables included; the passwords and other companies' keys that are given to
  it for them; the projects, domains and DNS records your agent sets up; the domain names it
  looks up; and the commands it runs in your containers, with any input it gives them and
  what goes through a port of your computer that it connects to a container. Your dashboard
  shows the variables as they are written, and of a write-only one its name alone. For an
  image from a private registry, Docker uses your login on your machine, and Uniac doesn't
  get that.
- **Keep files on your machine**: the command stores your sign-in in
  `~/.uniac/auth.json`. When `UNIAC_ACCESS_TOKEN` is set, it signs in to Uniac
  with that instead. When you want to reach your containers with your own `ssh`, `scp`
  or `sftp`, it also keeps a key pair in `~/.uniac/ssh` and adds a line to
  `~/.ssh/config`. Your agent copies files and data out of your containers when a
  deployment would lose them or you want a copy.
- **Move your data in**, when you move an application to Uniac: a copy to test with, then
  all of it when you say so, after it stops what writes to the old database. If you agree,
  your new database's container gets the address and password of the old one, and copies the
  data from there.
- **Create API tokens for your account**, if you agree, when CI deploys your application
  or an agent works without you. A token acts for your whole account until it is deleted
  or ends, after 90 days unless you want another time or none. Your agent stores it where
  it is used, such as your GitHub repository's secrets, and deletes it when it is no longer
  needed. When one leaks, your agent deletes it and the tokens created with it, changes your
  application's secrets with you, and deploys every service again. To reach an address that
  you keep private, it creates a token for that address alone, which ends after 12 hours
  unless your agent sets another time.
- **Read your Uniac account** through the command: the state, logs and variables of
  your services, with any password or key in them that isn't write-only, the files and data
  in their containers, and, once a session, what they cost and the credit left. It tells
  you when the credit would run out within 14 days.
- **Read the output of a job that deploys your application**, such as a GitHub
  workflow.
- **Write files in your project**: `uniac.yaml`, which describes the application,
  `.uniac/deploy.json`, which names the project it deploys to, `.uniac/setup.json`,
  which names a deployment that isn't started yet, a Dockerfile where
  one is missing, a CI job that deploys the application when you want one, the version
  of the command wherever your project names it, CI included, and the changes to your
  code that a deployment, its health check or a fix needs.
- **Try something out**, if you agree to it, when no text says how Uniac behaves: in a
  small project, paid from your credit, which it deletes afterwards.
- **Publish DNS records at your DNS provider**, if you gave it access, when you add a
  domain you own to Uniac.
- **Read public pages**: the documentation at docs.uniac.ai and the prices at uniac.ai.
  When the documentation doesn't settle a failure, it searches the forum at
  community.uniac.ai. It posts there only what you ask it to, and only if you connected it
  to the forum with your account.
- **Ask you first**, unless you requested it, before it installs or updates the command,
  creates an API token, adds the line to `~/.ssh/config`, or runs a command that deletes a
  service, a volume, a route, a project or a domain, turns off a domain's renewal,
  changes a DNS record you already have, makes a volume larger, or opens a database or a
  private address to the internet. If a deployment would take away a service, a public
  address, a variable, a volume or files written outside one, it keeps that or asks you.
  Before it buys a domain it always asks. Your card is charged once you approve the purchase
  at uniac.ai/notifications, and again each year until the renewal is turned off. Only you,
  on the website, buy credit, subscribe, or turn on auto-reload, which then buys credit by
  itself.

## Help

- [Documentation](https://docs.uniac.ai)
- [Support forum](https://community.uniac.ai/c/support/8), support@uniac.ai for
  account matters, or security@uniac.ai to report a vulnerability
- [Privacy policy](https://uniac.ai/privacy) and [terms](https://uniac.ai/terms)

To change this repository, read [CONTRIBUTING.md](CONTRIBUTING.md). MIT license.
