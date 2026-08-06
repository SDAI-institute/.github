<p align="center">
  <img src="assets/sdai-institute.svg" alt="SDAI" width="420">
</p>

<h1 align="center">SDAI</h1>

<p align="center">
  Open tools and applied software for process modeling, techno-economic analysis, and life cycle assessment.
</p>

<p align="center">
  <a href="https://sdai-labs.com">Website</a>
  ·
  <a href="#featured-projects">Featured Projects</a>
  ·
  <a href="#in-development">In Development</a>
  ·
  <a href="#contribute">Contribute</a>
</p>

---

## What We Build

We build software that connects process models to their environmental and economic results, so assumptions, inventories, and scenarios stay inspectable end to end.

- Life cycle assessment tooling following the ISO 14040 and 14044 standards
- Techno-economic analysis for production routes and process alternatives
- Process and bioprocess simulation linked to inventory and cost results
- Model Context Protocol servers that expose LCA and process tools to AI agents
- Scenario and route comparison workflows with explicit, reviewable assumptions

## Ecosystem

### SDAI Institute

The open scientific layer. The Institute develops transparent methods, open tools, and shared research infrastructure so sustainability work can be inspected, reused, and improved by the community.

### SDAI Labs

The applied delivery layer. Labs turns these methods into usable software and engineering workflows for teams that need decision-ready results. See [sdai-labs.com](https://sdai-labs.com).

## Featured Projects

Available and openly developed:

| Project | Focus | Language |
| --- | --- | --- |
| [openlca-ipc](https://github.com/SDAI-institute/openlca-ipc) | Python library for openLCA via the IPC protocol, for calculating LCA to ISO 14040/14044 | Python |
| [openlca-mcp](https://github.com/SDAI-institute/openlca-mcp) | Model Context Protocol server exposing openLCA to AI agents, built on `openlca-ipc` | Python |

Open research and prototypes:

| Project | Focus | Language |
| --- | --- | --- |
| [openlca-copilot](https://github.com/SDAI-institute/openlca-copilot) | Natural-language interface that translates conversation into openLCA actions (PyQt6, CrewAI, olca-ipc) | Python |
| [green_hydrogen](https://github.com/SDAI-institute/green_hydrogen) | Techno-economic analysis for green hydrogen production | Python |
| [LCA-Skills](https://github.com/SDAI-institute/LCA-Skills) | AI skills for life cycle assessment under ISO 14040/14044 | — |
| [AI-agents-for-ESG](https://github.com/SDAI-institute/AI-agents-for-ESG) | Agent workflows for calculating and reducing carbon footprints | Python |

## In Development

Not yet public. Repositories will be linked here as they open.

| Project | Focus |
| --- | --- |
| LCAgo | LCA workspace for product footprints and scenario analysis |
| BioFlow Studio | Bioprocess simulation, techno-economic analysis, and route comparison |
| Brightway MCP | Model Context Protocol server for the Brightway 2.5 framework |
| BioSTEAM MCP | Model Context Protocol server for BioSTEAM process models |

## Methods And Practice Areas

- Life cycle assessment (ISO 14040 / 14044)
- Techno-economic analysis
- Process and bioprocess systems modeling
- Inventory construction and data quality
- Scenario definition and route comparison
- Carbon accounting with value-chain context
- Circular and eco-design strategies
- AI-assisted environmental modeling

## Contribute

SDAI is built for researchers, developers, sustainability practitioners, students, and organizations that want transparent and useful tools.

You can contribute by:

- Opening issues for bugs, method questions, or documentation gaps
- Proposing improvements to models, workflows, and assumptions
- Contributing examples, tutorials, and reproducible case studies
- Building integrations with sustainability, data, and AI systems

New here? Start with [openlca-ipc](https://github.com/SDAI-institute/openlca-ipc) or [openlca-mcp](https://github.com/SDAI-institute/openlca-mcp) and read the repository documentation.

## Mission

SDAI exists to connect rigorous environmental and process engineering methods to practical decisions, through open research, reproducible workflows, and software that shows its assumptions.
