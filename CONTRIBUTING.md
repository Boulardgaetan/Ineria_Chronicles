# Contributing to Ineria Chronicles

This document describes the development guidelines, conventions and workflows used throughout the Ineria Chronicles project.

Its purpose is to ensure consistency, maintainability and code quality as the project grows.

## 1. Development Philosophy

Ineria Chronicles follows a modular development approach, with an emphasis on:

- **Modularity:** Each module should have clearly defined responsibilities.
- **Maintainability:** Code should remain easy to understand, modify and extend.
- **Testability:** Components should be designed to facilitate automated testing.
- **Documentation:** Architectural decisions and module responsibilities should be documented.
- **Consistency:** Development conventions should be applied throughout the project.

Development should prioritize clear responsibilities and well-defined interfaces over premature optimization or unnecessary complexity.

## 2. Project Organization

The source code is organized into independent modules, each responsible for a specific area of the game.

Each major module should contain a `README.md` describing:

- Its purpose and responsibilities.
- Its internal components.
- Its interfaces and dependencies.
- Its communication with other modules.
- Its implementation constraints.

Class diagrams should be maintained alongside the documentation they describe.

Global architectural diagrams belong in `docs/architecture/`.

## 3. Development Workflow

Development follows a documentation-first and test-driven approach.

Before implementing a module, four questions must be addressed:

1. **What should the module do? — Functional Specification**

   Define the module's responsibilities, expected behavior, operating rules and constraints. Specifications are maintained in `docs/specifications/`.

2. **How should the module do it? — Architectural Design**

   Define the module's internal structure, components, interfaces and dependencies. Architectural documentation is maintained in `docs/architecture/`.

3. **How can individual components be tested? — Unit Testing**

   Define and implement tests to verify that individual components behave as expected, independently of the rest of the module. These tests are located in `tests/unit/`.

4. **How can the module's overall behavior be tested? — Integration Testing**

   Define and implement tests to verify that the module's components work together correctly and that the module satisfies its specifications. These tests are located in `tests/integration/`.

Once these aspects have been established, implementation can begin.

The development process follows these steps:

1. Define the module's functional specifications.
2. Design and document its architecture.
3. Define and write unit and integration tests.
4. Implement the required functionality.
5. Run the test suite and quality checks.
6. Update the documentation and tests whenever relevant design decisions or expected behaviors change.

Implementation should satisfy the documented requirements and the associated tests.

### Test-Driven Development

The project follows the Red-Green-Refactor cycle:

- **Red:** Write a test that describes the expected behavior and verify that it fails.
- **Green:** Implement the minimum functionality required to pass the test.
- **Refactor:** Improve the implementation while preserving the expected behavior.

Tests should focus primarily on observable behavior rather than internal implementation details.

## 4. Coding Conventions

The project uses Python and follows consistent coding practices.

### General Rules

- Use English for identifiers, comments and documentation.
- Prefer descriptive names over abbreviations.
- Keep functions and classes focused on a single responsibility.
- Avoid unnecessary coupling between modules.
- Use type hints where they improve clarity.
- Document public interfaces and non-obvious behavior.

### Code Quality

The following tools are used:

| Tool | Purpose |
| --- | --- |
| Ruff | Linting and formatting |
| Pytest | Automated testing |
| Pytest-cov | Test coverage |

Run the following commands before considering a change complete:

```bash
ruff check .
ruff format --check .
pytest --cov=rpg2d --cov-report=term-missing
```

## 5. Testing Conventions

Tests are organized according to their scope:

- `unit/`: Tests individual classes and components independently.
- `integration/`: Tests interactions between components and verifies the overall behavior of a module.
- Additional test categories may be introduced when justified.

### Testing Guidelines

- Each component should have tests covering its main responsibilities.
- Tests should cover normal behavior, edge cases and expected failures.
- Tests should be deterministic and independent whenever possible.
- External dependencies should be isolated or mocked when appropriate.
- Regression tests should be added when fixing bugs.
- Integration tests should verify that components collaborate correctly and that module-level requirements are satisfied.

Test names should clearly describe the behavior being verified.

## 6. Commit Conventions

All commit messages must follow this format:

```text
<category>/<module>: <verb> <direct object>
```

### Categories

| Category | Purpose |
| --- | --- |
| `documentation` | Documentation and UML diagrams |
| `test` | Automated tests |
| `feature` | New functionality |
| `fix` | Bug fixes |
| `refactor` | Internal code restructuring |
| `build` | Project configuration and dependencies |
| `ci` | Continuous integration |
| `style` | Formatting and code style |

### Rules

1. Write all commit messages in English.
2. Use the base form of the verb.
3. Start the description with an uppercase letter.
4. Clearly identify the purpose of the change.
5. Keep each commit focused on a single logical change.
6. Do not add a period at the end of the message.

### Examples

```text
documentation/core: Define module responsibilities
documentation/gameplay: Add class diagrams
test/world: Add collision detection tests
feature/core: Implement event bus
fix/gameplay: Correct player movement
refactor/narrative: Simplify quest management
ci/project: Update automated test workflow
```

## 7. Branching Strategy

The `main` branch represents the stable integration branch.

Development work should be performed on dedicated branches.

Branch names follow this general format:

```text
<category>/<scope>
```

Examples:

```text
documentation/overall
feature/core
feature/gameplay
test/world
fix/narrative
```

Changes should be integrated into `main` through pull requests once the required quality checks pass.

The CI pipeline must pass before a pull request can be merged.

## 8. Documentation Guidelines

Documentation is considered an integral part of development.

### README Files

Each major module should have a README describing its design and intended behavior.

Documentation should distinguish between:

- Planned behavior.
- Current implementation.
- Known limitations.
- Future improvements.

### UML Diagrams

Class diagrams should represent the intended structure of each module.

Their source files should be version-controlled alongside the documentation.

Diagrams must be updated whenever relevant architectural changes are introduced.

## 9. License and Contributions

Ineria Chronicles is a publicly visible project, but its source code is not released under an open-source license.

All rights are reserved by the author.

Public access to the repository does not grant permission to reuse, modify, redistribute or commercially exploit its source code.

External contributions are not currently accepted without prior authorization from the author.
