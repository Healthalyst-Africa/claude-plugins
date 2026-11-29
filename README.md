# AI-native Claude plugins

A Claude Code plugin marketplace, **ai-native-plugins**, for running software
delivery the AI-native way. It holds one plugin, **ai-native-sdlc**, which
gives any repository the same delivery lifecycle: clear intent before
building, proof before review, and enforced guardrails instead of habits. It
is inspired by Anthropic's
[AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
and sized for teams of one to three developers.

## What the plugin provides

### Skills, by lifecycle stage

| Stage    | Skill                               | Produces                                                                 |
| -------- | ----------------------------------- | ------------------------------------------------------------------------ |
| Plan     | `/ai-native-sdlc:write-intent`      | `docs/changes/<issue>-<name>/intent.md`, and the intake issue on request |
| Design   | `/ai-native-sdlc:write-spec`        | `spec.md`, with concerns listed for a person to decide                   |
| Build    | `/ai-native-sdlc:write-plan`        | `plan.md`: files, order of work, risks, rejected options, proof          |
| Test     | `/ai-native-sdlc:verify-change`     | Check results, browser evidence and reviewer verdicts                    |
| Any      | `/ai-native-sdlc:write-adr`         | `docs/adrs/NNN-title.md` using MADR 4.0                                  |
| Deploy   | `/ai-native-sdlc:open-pull-request` | A pull request into the integration branch with evidence (person only)   |
| Deploy   | `/ai-native-sdlc:prepare-release`   | A read-only readiness report for integration → production                |
| Maintain | `/ai-native-sdlc:review-incident`   | A blameless review in `docs/incidents/` and what catches it next time    |

Skills read each repository's `AGENTS.md`, `CLAUDE.md` and `REVIEW.md`
instead of hard-coding one organisation's rules.

### Agents

- `verifier` checks a finished change against its specification, plan and
  rules with fresh context, and answers Pass or Fail.
- `security-reviewer` reviews a change for security and for the handling of
  personal and sensitive data, read-only.

### Guardrail hooks

These run before every matching tool call, and they block the call if the
hook itself fails:

- **Sensitive files:** `Read`, `Edit`, `Write`, `NotebookEdit` and `Grep`
  never open `.env` files (templates such as `.env.example` are fine),
  private keys or credential files.
- **Shell commands:** `Bash` and `PowerShell` commands may not:
  - read those files;
  - push to a protected branch (by default `main`, `dev` or `staging`);
  - force-push without a lease, or pass `--no-verify`;
  - merge pull requests;
  - deploy to production unless the release manager set
    `AI_NATIVE_SDLC_RELEASE_APPROVAL` for the session.

Hooks and permission rules are the enforcement layer on Windows, where Claude
Code has no sandbox. They complement, and never replace, GitHub rulesets,
secret scanning and code review.

## Configuring it for a repository

The plugin works with defaults; each repository states what differs.

| Setting                | Where                                                        | Default                       |
| ---------------------- | ------------------------------------------------------------ | ----------------------------- |
| Protected branches     | Plugin setting `protected_branches`, or the environment variable `AI_NATIVE_SDLC_PROTECTED_BRANCHES` | `main,dev,staging` |
| Integration branch     | A **Branches** section in the repository's `CLAUDE.md` or `AGENTS.md` | `dev`, else the default branch |
| Production branch      | The same **Branches** section                                | `main`                        |
| Data protection law    | The repository's `AGENTS.md` (for example "Nigeria Data Protection Act" or "GDPR") | None: the skills ask the person to check the reporting duty |
| Engineering handbook   | Linked from the repository's `CLAUDE.md`                     | None                          |

## Install

A repository opts in through its `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "ai-native-plugins": {
      "source": {
        "source": "github",
        "repo": "Healthalyst-Africa/claude-plugins"
      }
    }
  },
  "enabledPlugins": { "ai-native-sdlc@ai-native-plugins": true }
}
```

Each developer then installs the plugin once:

```sh
claude plugin marketplace add Healthalyst-Africa/claude-plugins
claude plugin install ai-native-sdlc@ai-native-plugins --scope project
```

On a Team or Enterprise plan, an administrator can force the plugin on for
everyone with managed settings instead.

### Moving from healthalyst-sdlc

Version 2.0.0 renamed the plugin from `healthalyst-sdlc` and the marketplace
from `healthalyst`; the old names no longer exist. In each repository that
used them:

1. In `.claude/settings.json`, rename the `extraKnownMarketplaces` key
   `healthalyst` to `ai-native-plugins`, and replace
   `"healthalyst-sdlc@healthalyst": true` with
   `"ai-native-sdlc@ai-native-plugins": true`.
2. Replace `/healthalyst-sdlc:` with `/ai-native-sdlc:` in `AGENTS.md`,
   `CLAUDE.md`, `REVIEW.md` and docs.
3. In CI that installs the plugin (for example an agent evals workflow),
   change the install line to
   `claude plugin install ai-native-sdlc@ai-native-plugins`.
4. Rename the environment variables `HEALTHALYST_PROTECTED_BRANCHES` and
   `HEALTHALYST_RELEASE_APPROVAL` to `AI_NATIVE_SDLC_PROTECTED_BRANCHES` and
   `AI_NATIVE_SDLC_RELEASE_APPROVAL` wherever they are set.
5. Add a **Branches** section and the data protection law to `CLAUDE.md` or
   `AGENTS.md` if they differ from the defaults above.
6. Each developer runs `claude plugin marketplace remove healthalyst`, then
   the install commands above.

## Developing the plugin

```sh
npm test
claude plugin validate plugins/ai-native-sdlc --strict
claude --plugin-dir plugins/ai-native-sdlc
```

- Hook decisions live in `plugins/ai-native-sdlc/hooks/hook-rules.mjs` as
  pure functions; every rule has allowed and blocked cases in `tests/`.
- Hooks use only Node.js built-ins, so they run anywhere Claude Code runs.
- Use complete words in names, with no abbreviations.
- Bump `version` in `plugin.json` and add a `CHANGELOG.md` entry with every
  change. Repositories pick up the new version on their next plugin update.
- Changes to hooks and skills change how every repository's agent behaves:
  they need a pull request reviewed by a code owner, and the repositories'
  agent evals should pass against the new version.
