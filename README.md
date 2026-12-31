# Design Studio plugin

Five design skill sets joined into one Claude Code plugin, led by a `design-studio` skill that runs them as one workflow: brief → research → plan and review → build → motion → check and polish.

## Install (Claude Code)

From a GitHub copy of this folder:

```
/plugin marketplace add <github-user>/<repo>
/plugin install design-studio@design-studio
```

From a local copy (unzip first):

```
/plugin marketplace add /path/to/design-studio
/plugin install design-studio@design-studio
```

Then ask for any site or UI work, or call it directly with `/design-studio:design-studio`. Individual skills stay callable too, for example `/design-studio:impeccable audit` or `/design-studio:emil-design-eng`.

## What's inside

- `skills/design-studio/` — the combined workflow skill (new).
- 27 bundled skills from Anthropic, leonxlnx, pbakaus, nextlevelbuilder and Emil Kowalski (see THIRD_PARTY_NOTICES.md).
- `agents/` — Impeccable's five reviewer and helper agents.
- `hooks/hooks.json` — Impeccable's design checks after edits. Taste Skill's browser gate runs from its own skill.

Some scripts need Node 22+ (Taste, Impeccable) or Python 3 (UI UX Pro Max).
