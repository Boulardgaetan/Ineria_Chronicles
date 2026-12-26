# Ineria Chronicles

**A 2D Metroidvania game developed with Python and Pygame.**

Ineria Chronicles is a personal game development project focused on creating a 2D Metroidvania experience. The project aims to combine exploration, combat, progression and narrative within an interconnected world.

Beyond the game itself, this project is also an opportunity to explore software architecture, modular development and good engineering practices through a complete application.

## Project Goals

The main objectives of Ineria Chronicles are to:

- Build an interconnected world encouraging exploration and discovery.
- Develop engaging gameplay mechanics, including combat and character progression.
- Implement a narrative system supporting quests, dialogues and scripted sequences.
- Create a modular and maintainable codebase.
- Apply software engineering best practices throughout development.

## Technology Stack

- **Python** — Main programming language.
- **Pygame** — 2D graphics, input handling and game development.
- **Pytest** — Automated testing.
- **Ruff** — Code linting and formatting.
- **GitHub Actions** — Continuous integration.

## Architecture

The project follows a modular architecture designed to keep different areas of the game independent and maintainable.

The codebase is organized around several major areas:

| Module | Responsibility |
|---|---|
| Application | Application lifecycle, game sessions and main loop |
| Common | Common abstractions |
| Core | Game management and communication between systems |
| Gameplay | Player mechanics, combat, abilities and items |
| World | Maps, interactions, triggers and world state |
| Narrative | Quests, dialogues and scripted sequences |
| Hub | NPCs and hub progression |
| Presentation | Rendering, interface and audio |
| Infrastructure | Asset management, localization, saving and configuration |
| Tests | Automated testing and regression prevention |

The architecture is intended to evolve alongside the project, while keeping responsibilities clearly separated.

## Development Status

<badge color="warning">In development</badge>

Ineria Chronicles is currently in its initial development phase. The project is being structured before the implementation of its main gameplay systems.

Features and architecture may evolve as development progresses.

## Development Setup

Clone the repository:

```bash
git clone https://github.com/Boulardgaetan/Ineria_Chronicles.git
cd Ineria_Chronicles
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Install the development dependencies:

```bash
pip install -e ".[dev]"
```

Run the automated tests:

```bash
pytest
```

Check code quality:

```bash
ruff check .
ruff format --check .
```

## Contributing

Development guidelines, architectural conventions and testing
procedures are described in [CONTRIBUTING.md](CONTRIBUTING.md).

## License and Copyright

© 2026 — All rights reserved.

This repository is publicly available for viewing and educational reference only.

No permission is granted to reuse, modify, distribute or commercially exploit the source code without prior written authorization from the author.
