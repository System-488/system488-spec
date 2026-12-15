# System 85 specification

The rules that let System 85 parts, builds and tools work together: the physical standard, how designs are made and packaged, how AI agents take part, and how the community finds, reviews and shares work.

The site at [system85.org](https://system85.org) presents this specification. This repository is the source.

| Section | Covers |
|---|---|
| [physical/](physical/) | The grid, holes, pins, axles, tolerances, and how to print and measure |
| [design/](design/) | How to design a part, assembly or build, and how to record the intent and prompts |
| [packages/](packages/) | How a repository publishes items: layout, `system85.yaml`, names and references |
| [agents/](agents/) | How language models find System 85, what they read, the skills they use, and how prompts are recorded |
| [coordination/](coordination/) | Discovery, indexing, review, versioning of the standard, and who decides |
| [schemas/](schemas/) | Machine-readable schemas for the files the specification defines |

Terms used throughout are defined in [glossary.md](glossary.md).

## Conventions

- Use generic names for generic hardware: friction pin, axle, pin hole, grid unit.
- Mark each rule as **required**, **recommended** or **optional**.
- Mark text that is still under discussion as **(proposed)**.
