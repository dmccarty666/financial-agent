# Contributing to Financial Agent

## Branch Model

```
main          ← production releases, tagged
develop       ← default, all PRs target here
release/*     ← milestone cuts from develop
hotfix/*      ← emergency fixes → main + develop
feature/*     ← card-level work from develop
```

## Standards

- Commits: [Conventional Commits](https://www.conventionalcommits.org/)
- No secrets or credentials in any file
- Use Doppler for API keys: `doppler run -- python -m financial_agent`

## Before Opening a PR

1. Update `CHANGELOG.md` under `[Unreleased]`
2. No `.env` files or API keys in any file