# Changelog

All notable changes to the ai-native-sdlc plugin (named healthalyst-sdlc
before 2.0.0). The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the plugin uses
[Semantic Versioning](https://semver.org/).

## [2.1.0] - 2026-12-02

### Changed

- `open-pull-request` saves screenshots where the repository's `CLAUDE.md`
  **Screenshots** section says, and never commits them unless the repository
  says to. When that section names a Slack channel and a Slack connector is
  available, it posts the screenshots there for stakeholders with a
  plain-English message and the pull request link, then deletes the local
  copies.
- `open-pull-request` treats a template's **Manual review** section as
  optional, and no longer assumes a code owner approves.

## [2.0.0] - 2026-11-29

The lifecycle is a general AI-native SDLC, inspired by Anthropic's AI-native
SDLC playbook, not one organisation's process. HealthAlyst was its first
user. See "Moving from healthalyst-sdlc" in the README.

### Changed

- **Breaking:** the plugin is renamed `healthalyst-sdlc` → `ai-native-sdlc`
  and the marketplace `healthalyst` → `ai-native-plugins`. Commands are now
  `/ai-native-sdlc:<skill>` and projects enable
  `ai-native-sdlc@ai-native-plugins`. The old names are removed, with no
  alias.
- **Breaking:** the environment variables `HEALTHALYST_PROTECTED_BRANCHES`
  and `HEALTHALYST_RELEASE_APPROVAL` are renamed
  `AI_NATIVE_SDLC_PROTECTED_BRANCHES` and `AI_NATIVE_SDLC_RELEASE_APPROVAL`.
- `open-pull-request` and `prepare-release` take the integration and
  production branches from a **Branches** section in the repository's
  `CLAUDE.md` or `AGENTS.md`, defaulting to `dev` and `main`, instead of
  hard-coding them. The push guardrail now routes to "the integration
  branch".
- `review-incident` and `security-reviewer` apply the data protection law
  the repository names (the Nigeria Data Protection Act and the GDPR are
  examples) instead of assuming Nigeria's.
- Skills, templates and agents speak of personal or sensitive data instead
  of patient or health data, so they fit any domain.

## [1.0.1] - 2026-11-27

### Changed

- `open-pull-request` leaves the pull request template's **Manual review**
  box unticked for the person, writes Claude's self-review findings under it,
  and explains that the Claude review check fails until a person reviews
  while the repository has no Anthropic API key.

## [1.0.0] - 2026-11-26

### Added

- Lifecycle skills: `write-intent`, `write-spec`, `write-plan`,
  `verify-change`, `write-adr`, `open-pull-request`, `prepare-release` and
  `review-incident`, with templates.
- `verifier` and `security-reviewer` agents.
- Guardrail hooks that keep environment files, private keys and credential
  files unread, and block pushes to protected branches, plain force pushes,
  `--no-verify`, merging pull requests, and unapproved production deploys.
