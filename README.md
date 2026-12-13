# cap-surveillance-4k

Capability surveillance_4k: evidence and checks that unlock it in the readiness engine.

| | |
|---|---|
| Sector | Assurance |
| Kind | capability |
| Default project type | `capability-unlock` |
| Risk tier | high |
| Physical impact | yes |
| Unlocks in phase | Assurance |

## Systems in this repository

- `assurance.surveillance`: 4K surveillance

## What every pull request here must pass

- Readiness evidence is complete and current (capability-unlock)
- Assurance sign-off (capability-unlock)
- Independent safety review (capability-unlock)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/cap-surveillance-4k/security/advisories/new), never to an issue.
