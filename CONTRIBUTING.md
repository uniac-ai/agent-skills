# Working on this repository

The documentation at [docs.uniac.ai](https://docs.uniac.ai) is the source of
every contract; the skill compresses it and names the page for each detail. Its
reader is an agent, or the engineer directing it, with an application that needs
to be running. Nothing here assumes access to Uniac's own source or documents how
the platform is built.

## Layout

```
skills/uniac/SKILL.md          what every task needs, and a table of what each reference covers
skills/uniac/references/       one file per kind of task, read when the task needs it
tools/validate.py              frontmatter, links and docs URLs
.claude-plugin/                Claude Code marketplace + plugin manifest
.codex-plugin/plugin.json      Codex plugin manifest
plugin.json                    agent-plugins.org manifest (Cursor imports it)
README.md                      what someone reads before installing the plugin
LICENSE                        MIT
```

The folder `assets` holds the icon that the Claude Code manifest names.

## Checks

`python3 tools/validate.py` checks every skill's frontmatter against the
strictest installers, that relative links resolve inside the skill, that no
site-route link (`/page`) remains, and that every `docs.uniac.ai` Markdown
URL answers. CI runs it and a live resolve through the ecosystem installer,
pinned for Node 18, on every pull request and push to `main`.

`SKILL.md` states its `Skill version` at the top. Agents compare it with the one
on `main` to learn that their copy is outdated, so a change under `skills/` raises
its last number. On a pull request, CI checks that it did.

The README says what the skill has an agent run, read, write and send. A change
to any of those changes the README with it.

Merging to `main` is the release: it is what the `skills` installer and the
plugin marketplace fetch. In Claude Code, the plugin's version is the commit it was
installed from, so every merge is a new version.
