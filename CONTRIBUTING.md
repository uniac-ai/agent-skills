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
.claude-plugin/                Claude Code marketplace + plugin manifest, and its icon
.codex-plugin/plugin.json      Codex plugin manifest
plugin.json                    agent-plugins.org manifest (Cursor imports it)
README.md                      what someone reads before installing the plugin
LICENSE                        MIT
```

The repository is the plugin's folder, so everything in it is installed with the
plugin. It holds text and images only, and its checks are steps of the workflow in
`.github/workflows/`.

## Checks

On every pull request and push to `main`, CI checks that every link in the skill
answers and stays inside the skill, that documentation links name a page's
Markdown, and that the `skills` installer, pinned for Node 18, finds the skill by its
name.

`SKILL.md` states its `Skill version` at the top. Agents compare it with the one
on `main` to learn that their copy is outdated, so a change under `skills/` raises
its last number. On a pull request, CI checks that it did.

The README says what the skill has an agent run, read, write and send. A change
to any of those changes the README with it.

Merging to `main` is the release: it is what the `skills` installer and the
plugin marketplace fetch. In Claude Code, the plugin's version is the commit it was
installed from, so every merge is a new version.
