_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Team Standards for Development

## Team Communication Standards (461 policy summary)
- Primary channel: Discord
- Response expectations: Same Day
- Meeting cadence: Once or Twice a week (as needed)
- Decision capture: [Decision Log (short design notes)](<Decision Log (short design notes)>) and/or [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)

## Coding Standards
- Languages & style guides: JavaScript, JavaScript XML
- Formatting: Prettier
- Linting: TBD
- Commenting & documentation: Descriptive comments for each function
- Static analysis: TBD

## Testing Plan & How to Run Tests
### What we test
- Unit tests: TBD
- Integration tests: TBD
- Manual checks / smoke tests: TBD

### Test data
- Seed data strategy: TBD
- Fixtures strategy: TBD
- Sensitive data policy: TBD

### How to run tests
```bash
# unit
TBD

# integration
TBD

# full suite
TBD
```

## Branching & Release
- Branch model: GitFlow
- Branch naming: Feature Branches
- Versioning/tagging: MAJOR.MINOR.PATCH, GitTags
- Release checklist:
  - [ ] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: Yes
- Required approvals: Yes
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: Complex features

## CI/CD
- Pipeline triggers: TBD
- Stages: build → lint → test → package → deploy (if any)
- Environments: dev/staging/prod (if any)
- Ownership: TBD

