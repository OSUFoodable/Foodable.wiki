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
- Linting: ESLint (planned; initial setup may be deferred) 
- Commenting & documentation: Descriptive comments for each function
- Static analysis: Basic linting planned; advanced static analysis out of scope for early sprints

## Testing Plan & How to Run Tests
### What we test
- Unit tests: Planned for core backend logic and utilities
- Integration tests: Planned for API routes and database interactions
- Manual checks / smoke tests: Required for all major user flows before demo or release

### Test data
- Seed data strategy: Simple seed scripts for development and testing
- Fixtures strategy: Lightweight mock data where applicable
- Sensitive data policy: No real user credentials or secrets committed to the repository

### How to run tests
```bash
# unit
npm test

# integration
npm run test:integration

# full suite
npm run test:all
```
(Exact commands may evolve as the testing framework is finalized.)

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
- Required approvals: Yes (At least one team member)
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: Complex features

## CI/CD
- Pipeline triggers: Pull requests and merges to main
- Stages: build → lint → test → package → deploy (if any)
- Environments: dev/staging/prod (if any)
- Ownership: Shared responsibility across the development team

