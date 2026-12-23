# Changelog

## [0.1.1]

- Use a published `@earendil-works/pi-roam` range (`^1.10.0`) for the `devDependencies` entry, so installing the plugin from a git source no longer fails with npm `ETARGET` for the unpublished `1.10.0` version.

## [0.1.0]

- Initial open-source release.
- Plugin ID `ruter.agent-profiles` with four editable built-in presets (Orchestrator, Architect, Developer, Code Reviewer) and custom roles for main conversations and subagents.
- Choose the new-session default profile in Agent Profiles; workspaces can inherit or override it.
- Pick a profile on the Coding start screen and in the session footer, with three switching policies: allow switch, prefer fresh conversation, and fresh-only.
- Bind a role snapshot to each conversation and keep up to 50 profile-switch history entries.
- Delegate to native subagents through the read-only `ruter__agent_profiles__profiles` tools (`list`, `get`, `resolve`), returning arguments ready for `pi__subagents__tools__spawn`.
- Localized UI and plugin metadata in English and Simplified Chinese, with English fallback.
