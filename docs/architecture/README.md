# Architecture Documentation

This directory contains the architectural documentation of **Ineria Chronicles**.

It provides an overview of the project's structure, the responsibilities of its main modules, and the relationships between them.

## Architecture Overview

The following diagram illustrates the overall architecture of the project, including its main modules and their interactions.

![Global Architecture](./images/SystemOverview.svg)

## Event Communication Overview

The following diagram illustrates how modules communicate through events when necessary, highlighting the role of the Event Bus in decoupling the different systems.

![Event Communication](./images/EventCommunication.svg)

## Module Documentation

Each module has its own documentation describing its responsibilities, internal structure, interfaces, dependencies, and implementation details.

The main modules are:

| Module | Responsibility |
| --- | --- |
| Application | Application lifecycle |
| Core | System orchestration |
| Gameplay | Gameplay mechanics |
| World | World management |
| Narrative | Narrative progression |
| Hub | Hub development |
| Presentation | User experience |
| Infrastructure | Technical services |

Refer to each module's documentation for further details.

## UML Diagrams

Architecture diagrams are maintained using [PlantUML](https://plantuml.com/).

- `.puml` files contain the editable diagram sources.
- `.svg` files contain the generated diagrams used in this documentation.

Whenever a diagram is modified, its corresponding SVG should be regenerated and committed alongside the source file.

To generate an SVG diagram locally:

```bash
java -jar plantuml.jar -tsvg -o images SystemOverview.puml
```
