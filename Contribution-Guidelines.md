# Contribution Guidelines

## Branching Strategy

- main: stable and runnable version
- All development must be done in feature branches
- Pull request required before merging
- At least one approval required

## Branch Naming

- feature/<module>-<description>
- fix/<description>

Examples:
- feature/auth-login
- feature/booking-create
- fix/login-validation

## Commit Message Format

Use:
type(scope): short description

Types:
- feat
- fix
- docs
- test
- refactor
- chore

Examples:
- feat(auth): implement login API
- fix(booking): prevent double cancellation
- docs(wiki): update sprint plan