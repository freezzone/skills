# freezzone skills

Agent skills I wrote for my own work, shared as a Claude Code plugin and in the open [Agent Skills](https://agentskills.io) format, so they also work in Codex, Cursor, GitHub Copilot, Antigravity CLI and other agents that read `SKILL.md` files.

There is one skill so far: `iterate-one-by-one`.

## iterate-one-by-one

Agents are good at producing long lists: twenty review findings, a dozen PR comments, a page of grammar fixes. They are bad at letting you go through such a list. You get one long message, you answer "1 yes, 2 no, 3 maybe but…", and half of your answers get lost or misread.

This skill makes the agent walk you through the list one item per message. Each item is shown as the same card: where it is, what the problem is, the code or text around it, a concrete proposal as a diff, numbered options and the agent's recommendation. You pick an option, the agent records it and shows the next card. At the end you get a table of all decisions, and the agent carries them out.

It helps with lists like these:

- comments on your pull request
- findings from a code review, by a person or by an agent
- feedback on a text: grammar, wording, structure
- review points on a ticket or a spec

By default the agent changes nothing until you have decided the last item. With `eager`, it applies each decision right after you make it. Anything that writes outside your working copy, for example posting a PR reply or updating a ticket, waits for your go-ahead in both modes. The agent asks for it at the end, or the option on the card says that it posts.

### What a card looks like

```
Item 3/8 · Wrong verb in the migration summary
Where: docs/migration.md:14
Problem: "effected" means "brought about". The sentence means "had an effect on".
Context: The migration effected around 40 components, most of them forms.
Proposal:
  - The migration effected around 40 components, most of them forms.
  + The migration affected around 40 components, most of them forms.
Options:
1. Use "affected"
2. Rewrite as "changed around 40 components"
3. Don't fix
4. Skip
5. Move to end
Recommendation: 1, "affected" is the correct verb and keeps the sentence as it is.
```

You answer `1`, or "2 but say 'touched'", or ask a question about the item. You can also go back to an earlier item, or give an instruction for many items at once, such as "accept all remaining typos".

## Install in Claude Code

Add this repository as a plugin marketplace and install the plugin in one command. In a Claude Code session (v2.1.275 or later):

```
/plugin install freezzone-skills --marketplace freezzone/skills
```

Claude Code asks you to confirm the marketplace, then opens the plugin's details, where you choose the install scope.

From your shell (v2.1.292 or later), without starting a session:

```bash
claude plugin install freezzone-skills --marketplace freezzone/skills
```

This installs the plugin for your user, in every project.

On older versions, run `/plugin marketplace add freezzone/skills` first, then `/plugin install freezzone-skills@freezzone`.

Start the skill with:

```
/freezzone-skills:iterate-one-by-one
```

You can add what the list is, for example `/freezzone-skills:iterate-one-by-one PR comments` or `/freezzone-skills:iterate-one-by-one eager review findings`. Without arguments, the agent uses the list that is already in the conversation.

The skill only starts when you call it. The agent does not start it on its own.

## Install in other agents

The [`skills`](https://www.npmjs.com/package/skills) command-line tool installs skills from a GitHub repository into the skills folders of the agents it finds on your machine:

```bash
npx skills add freezzone/skills
```

It asks which agents to install for and whether to install for the current project or for your user. Some options:

- `-g` installs for your user instead of the current project.
- `-a <agent>` installs for the agents you name. Run `npx skills --help` for the full list of options.
- `-l` lists the skills in this repository without installing anything.

Then start the skill with `/iterate-one-by-one` in Claude Code, Cursor and GitHub Copilot, or with `$iterate-one-by-one` in Codex. In these agents it starts only when you call it. In other agents, call it the way your agent calls skills by name.

## Install by hand

Copy the folder `skills/iterate-one-by-one/` into your agent's skills folder:

- Claude Code: `~/.claude/skills/`, or `.claude/skills/` in a project
- Codex: `~/.agents/skills/`, or `.agents/skills/` in a project
- Other agents: see their documentation for where skills go

In Claude Code, a skill installed this way is called `/iterate-one-by-one`, without the plugin prefix.

## Claude.ai and the Claude desktop app

Open **Customize > Plugins**, choose **Add > Add marketplace** and enter `freezzone/skills`, then add the `freezzone-skills` plugin. A plugin from a marketplace gets new versions on its own. To start the skill in a chat, type `/` in the message box and select `iterate-one-by-one`. Typing `freezzone-skills` narrows the list.

You can also download `freezzone-skills.zip` from the [latest release](https://github.com/freezzone/skills/releases/latest) and add it with **Add > Upload plugin**. A plugin uploaded this way does not update itself. To get a new version, download the zip from the latest release and upload it again.

## Updating

In Claude Code, refresh the marketplace:

```
/plugin marketplace update freezzone
```

Claude Code installs a new version only when the version number in `.claude-plugin/plugin.json` changes. It goes up with every change to a skill.

If you installed with `npx skills add`, run `npx skills update`. If you copied the folder by hand, copy it again.

## If the name clashes with another skill

In Claude Code, the plugin prefix (`freezzone-skills:`) keeps the name apart from your other skills. For other agents, or for a copy you installed by hand, you can rename the skill. Change two things together, because the Agent Skills format requires them to match:

1. the folder name, for example `skills/iterate-one-by-one/` to `skills/one-by-one/`
2. the `name:` line at the top of `SKILL.md`, for example `name: one-by-one`

With the `skills` tool, `npx skills add freezzone/skills --rename one-by-one` installs the skill under a new name in one step.

## License

[MIT](LICENSE)
