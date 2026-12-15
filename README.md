# OmniRoute skills for Claude Code

A Claude Code plugin that bundles the 45 OmniRoute agent skills from
[OmniRoute](https://github.com/cheaper-inference/OmniRoute) (`skills/` at commit `4681558d`, MIT).

The skills teach Claude how to drive an OmniRoute gateway through its REST API
(`omni-*`) and its `omniroute` CLI (`cli-*`). They need OmniRoute installed and
running (default `http://localhost:20128`):

```bash
npm install -g omniroute && omniroute
```

## Install

In Claude Code:

```
/plugin marketplace add Papachuil/OmniRoute-Skills
/plugin install omniroute@omniroute-skills
```

Or from a local checkout: `/plugin marketplace add ./OmniRoute-Skills`.

## Notes

- OmniRoute also ships a third-party `ponytail` skill; it is left out of this plugin.
- Skill files are generated upstream; to update, recopy `skills/` from OmniRoute.
- `SKILLS-CATALOG.md` is OmniRoute's skills index.
