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
    # unit
    npm test

    # integration
    npm run test:integration

    # full suite
    npm run test:all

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

### Branching Strategy Overview
The team follows a GitFlow-inspired branching strategy to support parallel development while maintaining a stable main branch.

- main represents stable, production-ready code. Only tested and reviewed changes from dev are merged into main.
- dev is the primary integration branch where completed features are combined and tested together.
- feature/* branches are created from dev for individual tasks, features, or bug fixes. These branches are short-lived and focused on a single unit of work.

### Pull Request and Merge Workflow
All development work is completed in feature branches and merged via pull requests.
- Feature branches are opened as PRs targeting dev.
- Each PR requires at least one team member approval before merging.
- PR reviews focus on correctness, tests, security, and maintainability.
- Once a set of features in dev is stable and ready for release, dev is merged into main.

This workflow helps reduce merge conflicts, ensures code quality through review, and keeps unfinished work isolated from stable releases.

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
