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
`main` has no classic branch protection, and this repository has no branch
rulesets. No ruleset branch scope, exclusions, or global bot bypass is configured;
the default branch is currently unprotected. See the [rulesets](https://github.com/haraldweiss/parallells-converter/rules)
and [branch protection settings](https://github.com/haraldweiss/parallells-converter/settings/branches).

[Dependabot configuration](.github/dependabot.yml) checks GitHub Actions
monthly. It does not set `rebase-strategy: disabled`, so automatic
rebasing remains enabled by default. No repository ruleset restricts updates to
Dependabot's `dependabot/**` source branches; no bot-wide bypass is needed.
