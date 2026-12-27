# Uniac

Deploy, host and run web apps, websites, agents, databases and background workers on
[Uniac](https://uniac.ai), the cloud platform for AI agents. This plugin's one skill,
`uniac`, tells your coding agent how the platform behaves, so that it can describe
your application, deploy it, check that it answers, and find out why when it doesn't.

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

In Cursor and other agents:

```sh
npx -y skills@1.5.15 add uniac-ai/agent-skills -g
```

Deploying takes an agent that can run commands on a machine with Node 18 or later
and Docker running, and a Uniac account, which you can create when the agent asks
you to sign in. What you run is paid from the account's credit
([pricing](https://uniac.ai/pricing.md)).

## What your agent does with it

The plugin is text for your agent to read: it has no hooks, servers or scripts, and
nothing in it runs by itself. The skill has your agent do the following.

- **Run the `uniac` command**, a compiled program from the npm package
  [`@uniac/cli`](https://www.npmjs.com/package/@uniac/cli), which it installs and
  updates without asking. The command sends Uniac your application's images, built
  with Docker or pulled with your Docker logins; your `uniac.yaml`, with the
  variables and passwords in it, which your dashboard shows as they are written; the
  projects, variables, domains and DNS records your agent sets up; the domain names it
  looks up; and the commands it runs in your containers, with their input, such as the
  address and password of a database you move to Uniac.
- **Keep files on your machine**: the command stores your sign-in in
  `~/.uniac/auth.json` and a record of each deployment in `~/.uniac/store`.
- **Create an API token** when CI deploys your application or an agent works without
  you. It acts for your whole account, and your agent stores it where it is used, such
  as your GitHub repository's secrets.
- **Read your Uniac account**: the state, logs and variables of your services, the
  files and data in their containers, what they cost, and the credit left, to tell
  you how long it lasts.
- **Write files in your project**: `uniac.yaml`, which describes the application and
  stays out of version control, a copy of it without the secrets,
  `.uniac/deploy.json`, which names the project, and what your request needs, such as
  a Dockerfile, a CI job or a fix in your code.
- **Set DNS records at your provider**, if you gave it access, for a domain you own.
- **Read public pages**: the documentation, the prices, and the newest versions of the
  command on npm and of the skill in this repository.
- **Ask you first** before it runs one of `uniac`'s `delete` commands, enlarges a
  volume, buys a domain, ends a domain's renewal or changes a DNS record you have, and
  before a deployment takes away an address, a variable, a volume or files outside
  one. A domain charges your card once you approve it at uniac.ai/notifications, and
  again each year until its renewal is turned off. Only you, on the website, buy
  credit, subscribe, or turn on auto-reload, which then buys credit by itself.

## Help

- [Documentation](https://docs.uniac.ai)
- [Support forum](https://community.uniac.ai/c/support/8), support@uniac.ai for
  account matters, or security@uniac.ai to report a vulnerability
- [Privacy policy](https://uniac.ai/privacy) and [terms](https://uniac.ai/terms)

To change this repository, read [CONTRIBUTING.md](CONTRIBUTING.md). MIT license.
