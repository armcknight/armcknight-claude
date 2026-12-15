# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.0] 2026-12-15

### Added

- `resolve` command to resolve outstanding git conflicts.

## [2.0.0] 2026-11-03

### Changed

- Don't try to run Sentry MCP before committing or opening a PR.

### Fixed

- Keep CHANGELOG entries short.

## [1.0.0] 2026-10-12

### Changed
- The repository is renamed from `armcknight/claude-armcknight` to `armcknight/armcknight-claude` to match the plugin name. GitHub redirects the old URL, so existing marketplace installs continue to work. For new installs, use `/plugin marketplace add armcknight/armcknight-claude`.
- **Breaking:** `pr` comments `@sentry review` only in a repository that `getsentry` owns. In a repository with a different owner, it skips the Seer review step.
- **Breaking:** `pr` addresses review comments from the PR author in a new commit, and flags comments from other humans for manual handling. Before, it flagged all human comments, and only in the Seer review step, so it skipped them in a repository that `getsentry` does not own.

## [0.2.1] 2026-10-08

### Fixed
- `pr` skipped the screenshot UI-test step when it found earlier work for the branch — a finished review, an existing commit, or a closed PR whose description it copied. It now makes the screenshot decision on every run, writes the description from the current branch instead of copying an earlier PR's, and states the decision in the description: the test it added or named, or why none applies.

## [0.2.0] 2026-10-08

### Changed
- **Breaking:** the plugin is renamed from `claude-armcknight` to `armcknight-claude`, so every command moves from `/claude-armcknight:<command>` to `/armcknight-claude:<command>`. Claude Code now reserves plugin names that start with `claude-`, and `claude plugin validate` rejected the old one, which blocked every release. The marketplace (`armcknight`) and the repository keep their names.

  To migrate an install: `/plugin uninstall claude-armcknight@armcknight`, then `/plugin marketplace update armcknight` and `/plugin install armcknight-claude@armcknight`. Update anything that calls the commands by name, such as [superlinear](https://github.com/armcknight/superlinear).

### Added
- `pr` adds or extends a screenshot UI test for a change an end user can see, in repos that have such a target, so CI can comment the screenshots on the PR. It names the test in the PR description, and names existing tests that already show the change in a `<!-- ui-screenshots: … -->` marker there.

## [0.1.1] 2026-08-10

### Added
- `make validate`, `make patch/minor/major`, `make release` and `make release-rc`, plus `ci` and `release` workflows delegating to `armcknight/workflows`. The release job fails if the tag disagrees with the manifest version, since a tag alone moves no installs.
- `Brewfile` covering the tools the commands shell out to, and the `brew trust dorkitude/linctl` step it needs — without which `brew bundle` aborts on the untrusted tap and installs nothing at all.

### Changed
- `finish` tears down the worktree with `work finish` from [workr](https://github.com/armcknight/workr) rather than the fish function it came from.

## [0.1.0] 2026-08-08

### Added
- Initial extraction from a private dotfiles repo, where these commands lived in `configuration/.claude/commands/` and were installed by rsyncing into `$HOME`.
- Seven commands — `start`, `review`, `commit`, `pr`, `merge`, `finish`, `cleanup` — namespaced as `/claude-armcknight:<command>`.
- `description` and `argument-hint` frontmatter on every command. Without it the metadata loads empty at runtime, silently.
- `merge` and `finish` read their branch argument as `$1`. They previously used fish's `$argv[1]`, which Claude Code never substitutes and which reached the model as literal text.
