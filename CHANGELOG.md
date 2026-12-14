# Changelog

Releases are tagged `vX.Y.Z`, and the same number is the `version` in `.claude-plugin/plugin.json`: plugin users receive a release when it changes. A workflow tags and publishes the GitHub release once the new version reaches `main`. Versions follow [semantic versioning](https://semver.org): a major version changes where the queue lives or how it is written, a minor one adds behaviour, a patch fixes.

## 2.1.1 — 2026-12-14

### Changed

- The README shows the one-step install, `claude plugin install todo --marketplace alexisjamet/todo-skill`, and says to run `/reload-plugins` when the skill does not show up straight away.

## Unreleased

### Changed

- Ids have four characters, a letter, a digit, a letter, a digit (`k7q2`), so a line also reads as an id for the `^id` to-do format of `pyduan/agentic-organization`, whose parser wants four to eight. Three-character ids already in a queue stay valid.
- `drop` no longer deletes: the task is ticked with `dropped: <reason>` and kept. Done tasks are no longer deleted after 7 days; `/todo` and the page show the last week's. Why a task ended is worth more later than the tick.
- The page's "Remove" button becomes "Drop", and does the same.

### Added

- Open questions come back: every confirmation and report ends with the `[?]` tasks still waiting for the user, as the `#decide` rule of the same format does at every session start.
- `todo.sh questions` prints the blocked lines, and nothing when there are none. `todo.sh drop <id> [reason]`.

## 2.1.0 — 2026-11-12

### Added

- Run options can be written in square brackets, after the project: `/todo api: [subagent, haiku, low] …`. Inside brackets or braces, a bare level is the effort, and `subagent` is accepted as well as `sub-agent`.

### Changed

- The README's examples are concrete and explained, the task id included.

## 2.0.1 — 2026-11-12

### Fixed

- The frontmatter of `SKILL.md` was not valid YAML: its description held an unquoted `: `. Claude Code loaded it all the same, but strict parsers refused it, GitHub's preview among them. The description and `allowed-tools` are now quoted strings.
- The description held angle brackets (`/todo <task>`), which claude.ai reports as XML tags when it syncs the plugin and strips from the text it stores. It now says the same thing in words.

## 2.0.0 — 2026-11-12

The queue becomes personal and leaves the repositories.

### Changed

- The queue lives in the **Todo Queue**, a private claude.ai artifact with its own database, readable by its user alone and shared by all of their sessions. Its page lets them add a task, answer a question, reorder, remove, and free a task held by a dead session.
- Nothing is written into a repository any more: the `todo` branch, its push and the `## For <project>` sections are gone. A project that still has a `todo` branch gets its open lines imported once.
- A request that needs the user's choice or approval is blocked with its question instead of being started later without asking.
- A queued task that asks for a merge or a deployment waits for the user's confirmation in the conversation.
- Run options are recognised only at the end of a request or in braces.
- An agent's branch is no longer rebased when it reports back; rebasing belongs to merging, with `--force-with-lease`.

### Added

- Each task has a short id, the UTC time it was added and was done, to the second, and the full URL of its pull request.
- A task in progress carries the tag of the session that took it. Taking a task is atomic: two sessions never start the same one.
- Stacked work: a task that builds on an unmerged pull request branches from it.
- `/todo first <id>` and `/todo drop <id>`.
- A task that changes no code ends with `no PR: <result>`.
- `skills/todo/scripts/todo.sh`: the queue as a local file in the git directory, for sessions without artifacts.
- Tests for the helper script, and eval cases for `claude plugin eval`.

### Fixed

- Writing the list failed when the `todo` branch did not exist yet, on a second `/todo` in a session, and with two sessions in one clone.
- The default branch was not found when `origin/HEAD` was not set.
- An agent could create a second worktree inside the one it was given.
- Forks were ruled out for a task with a model, but not for one with an effort.

## 1.1.0 — 2026-11-12

- A task can say who runs it: `sub-agent`, a model, an effort.

## 1.0.0 — 2026-11-12

- First version: a `/todo` queue across projects, with parallel agents; lists on a `todo` branch; nothing merged or deployed unless asked.
