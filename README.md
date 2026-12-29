Started this but did not finish as it was easier to get the VMs recreated in UTM than to convert the parallels VMS

### Coding-agent credential safety (2026-11-09)

Local Claude permission rules and saved agent transcripts may contain literal
credentials. Keep them outside Git; shared `.claude/settings.json` must use
variable references rather than secrets. `Secret safety` CI rejects tracked local
agent state and scans introduced commits with Gitleaks, including documentation,
example files, and password-bearing commands. Existing history was audited
separately; this CI job is not a claim that historical credentials are safe.
If a credential was committed, revoke or rotate it before considering the leak
resolved. Do not print secret values in scan logs, reviews, or handoffs.

## Branch protection and Dependabot

Verified on 2026-12-29: the default branch is [`main`](https://github.com/haraldweiss/parallells-converter/tree/main).
The active [Protect default branch ruleset](https://github.com/haraldweiss/parallells-converter/rules/30768495)
includes only `~DEFAULT_BRANCH` (currently `main`), with no exclusions or bypass
actors. It blocks branch deletion and force pushes (`deletion` and
`non_fast_forward`). There is no additional classic branch protection.

Feature branches and Dependabot's `dependabot/**` source branches are outside
this ruleset's scope. Their updates and rebases need no bot-wide bypass; no
global bot bypass is configured. See the [rulesets](https://github.com/haraldweiss/parallells-converter/rules)
and [branch protection settings](https://github.com/haraldweiss/parallells-converter/settings/branches).

[Dependabot configuration](.github/dependabot.yml) checks GitHub Actions
monthly. It does not set `rebase-strategy: disabled`, so automatic
rebasing remains enabled by default and is compatible with the ruleset's scope.
