# Contributing

Thank you for your interest in contributing to THD Room Finder! This guide covers the conventions and workflow for the project.

## Getting Started

1. Fork the repository
2. Clone your fork with `git clone --recurse-submodules`
3. Set up your development environment (see [[Building from Source]])
4. Create a feature branch and start coding

## Branch Naming

| Prefix | Use case | Example |
|--------|----------|---------|
| `feature/` | New features | `feature/favorites-screen` |
| `fix/` | Bug fixes | `fix/crash-on-empty-periods` |
| `refactor/` | Code restructuring | `refactor/repository-flow` |

## Commit Messages

- **Imperative mood** — "Add room list screen", not "Added room list screen"
- **Under 72 characters** for the first line
- **One logical change per commit** — don't mix features with refactors
- Optionally add a blank line and a longer description for complex changes

Good examples:
```
Add room list screen with building filter
Fix crash when THabella returns empty periods
Refactor repository to use Flow instead of suspend
```

## Code Style

### Kotlin

- Follow the [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html)
- **No wildcard imports**
- **Trailing commas** on multi-line parameter lists
- **Explicit return types** on public functions
- Use `internal` visibility for module-scoped symbols

### Compose

- Composable functions: `PascalCase` (e.g., `RoomListScreen`, `RoomCard`)
- Preview functions: suffix with `Preview` (e.g., `RoomCardPreview`)
- **State hoisting:** screens receive state + event lambdas, not ViewModels directly
- Use `remember` and `derivedStateOf` to minimize recomposition

### Naming Conventions

| Kind | Convention | Example |
|------|-----------|---------|
| Screen composable | `<Feature>Screen` | `HomeScreen` |
| ViewModel | `<Feature>ViewModel` | `HomeViewModel` |
| Repository interface | `<Entity>Repository` | `RoomRepository` |
| Repository impl | `<Entity>RepositoryImpl` | `RoomRepositoryImpl` |
| Use case | `<Action><Entity>UseCase` | `GetFreeRoomsUseCase` |
| DTO | `<Entity>Dto` | `PeriodDto` |
| DB entity | `<Entity>Entity` | `RoomEntity` |
| Hilt module | `<Scope>Module` | `NetworkModule` |

## Architecture Rules

1. **Respect layer boundaries** — UI depends on Domain, Data implements Domain. Domain depends on nothing.
2. **Don't introduce new dependencies** without discussion. The tech stack is intentional.
3. **Error handling** — repositories return `Result<T>`. Never crash on bad API responses.
4. **Defensive parsing** — DTOs use `ignoreUnknownKeys = true` and nullable fields.

## Testing

- Write unit tests for ViewModels, use cases, and repositories
- Use **fakes** over mocks (see `FakeRoomRepository` in the test directory)
- Name tests descriptively: `` fun `shows error when repository fails`() ``
- Run the full suite before submitting a PR:

```bash
./gradlew test lint
```

## Pull Request Process

1. Ensure `./gradlew assembleDebug test lint` passes with no errors
2. Keep PRs focused — one logical change per PR
3. Write a clear PR description explaining what changed and why
4. Link any relevant issues

## Releasing

Releases are automated via GitHub Actions. To create a release:

1. Ensure all changes are merged to `main`
2. Tag the commit with a version: `git tag v1.0.0`
3. Push the tag: `git push origin v1.0.0`
4. The release workflow will build, test, sign, and publish the APK

See the [CI/CD section in the README](https://github.com/HlexNC/THD-Room-Finder#cicd) for details on required secrets.
