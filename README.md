# OmniRoute skills for Claude Code

A Claude Code plugin that bundles the 45 agent skills from
[OmniRoute](https://github.com/cheaper-inference/OmniRoute) (`skills/` at commit `4681558d`, MIT).

The skills teach Claude how to drive an OmniRoute gateway through its REST API
(`omni-*`) and its `omniroute` CLI (`cli-*`). They need OmniRoute installed and
running (default `http://localhost:20128`):

```bash
npm install -g omniroute && omniroute
```

## Install

Push this folder to a GitHub repo, then in Claude Code:

```
/plugin marketplace add <owner>/<repo>
/plugin install omniroute@omniroute-skills
```

Or from a local checkout: `/plugin marketplace add ./omniroute-claude-plugin`.

## Notes

- `skills/ponytail` is a third-party skill (github.com/DietrichGebert/ponytail, MIT)
  that OmniRoute ships. It is not about OmniRoute and puts Claude in a persistent
  "simplest solution" mode on coding tasks. Delete that folder if you don't want it.
- Skill files are generated upstream; to update, recopy `skills/` from OmniRoute.
- `SKILLS-CATALOG.md` is OmniRoute's skills index.
