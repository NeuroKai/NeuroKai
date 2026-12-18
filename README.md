<p align="center"><img src="brand/profile-banner.svg" alt="NeuroKai — Open music intelligence" width="100%"></p>

# NeuroKai

**Open intelligence for the music industry.**

AI agents, tools and infrastructure for artists, labels, distributors and music professionals.

Music is not just art. It is structured data, economics and systems design. AI is not just generation. It is orchestration. NeuroKai builds the intelligence layer that helps operate, administer, develop, analyze and transform the music business, in the open.

## Try the tools

| Tool | Audience | Get started |
| --- | --- | --- |
| Music Catalog Validator | Artists, labels, distributors | [Browser preview](https://neurokai.github.io/music-catalog-toolkit/) · [Source and CLI](https://github.com/NeuroKai/music-catalog-toolkit) |
| Royalty Waterfall | Artists, managers, labels | [Browser calculator](https://neurokai.github.io/royalty-waterfall/) · [Source and CLI](https://github.com/NeuroKai/royalty-waterfall) |

The catalog browser preview supports quoted CSV fields and comma, semicolon or tab delimiters. The Python libraries are the reference implementations. Releases are available in each product repository.

## Installable AI Agent Skills

| Skill | Use case |
| --- | --- |
| [Music Catalog Toolkit](https://github.com/NeuroKai/music-catalog-toolkit/tree/main/skills/music-catalog-toolkit) | Local metadata quality control and identifier checks |
| [Music Catalog Guard](https://github.com/NeuroKai/music-catalog-toolkit/tree/main/skills/music-catalog-guard) | Read-only migration snapshot audit (experimental) |
| [Royalty Waterfall](https://github.com/NeuroKai/royalty-waterfall/tree/main/skills/royalty-waterfall) | Deterministic royalty scenario modeling |
| [NeuroKai Music Business](skills/neurokai-music-business/SKILL.md) | Route tasks to the right installed tool |

Each product skill includes a SKILL.md and local Python scripts; the routing skill contains instructions only. [Installation and verification](INSTALL.md). No API key is needed for the local scripts.

## Catalog Guard: migration evidence

Compare local source and target catalog snapshots using [Music Catalog Guard](https://github.com/NeuroKai/music-catalog-toolkit/tree/main/skills/music-catalog-guard). The experimental auditor reports missing occurrences, ambiguous matches and metadata differences; it does not verify platform delivery or authorize takedowns. An optional [local MCP adapter](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/skills/music-catalog-guard/MCP.md) exposes read-only identifier and snapshot checks. [Synthetic benchmark and integration CI](https://github.com/NeuroKai/music-catalog-toolkit/actions/workflows/catalog-guard-integrations.yml) and clean Python wheel installation checks are public.

## Products

### [music-catalog-toolkit](https://github.com/NeuroKai/music-catalog-toolkit)
Open tools for music metadata and catalog infrastructure: ISRC and UPC/EAN validation with check digits, context-aware catalog checks (a UPC identifies a release, an ISRC identifies a recording), and royalty split simulation in exact cents. For distributors, labels and catalog managers preparing migrations and deliveries. Status: v0.2.0 on PyPI (`pip install music-catalog-toolkit`), MIT licensed. See [CI results](https://github.com/NeuroKai/music-catalog-toolkit/actions).

### [royalty-waterfall](https://github.com/NeuroKai/royalty-waterfall)
Open simulator for the order money actually moves in an independent music deal: distributor fee, advance recoupment and net royalty splits, in exact cents. The calculation engine is deterministic; AI may explain a scenario, it never does the math. For artists, labels and executives modeling a deal before signing. Status: v0.2.0 on PyPI (`pip install royalty-waterfall`), MIT licensed. See [CI results](https://github.com/NeuroKai/royalty-waterfall/actions).

## Principles

- **Deterministic where money and identifiers are involved.** Validation and calculation are code with tests, not model guesses.
- **Privacy first.** Tools run locally, catalogs and statements are not sent anywhere.
- **Interoperable and vendor neutral.** Open formats, documented rules, no lock-in.
- **Honest status.** No invented adoption, features or certifications. What is listed here exists and is tested.

## Brand identity

[Brand system and assets](brand/README.md) · [Installable skills](INSTALL.md)

## Direction

Artist, label, distribution, rights and royalty, release and marketing, and executive intelligence, built as core libraries first, then interfaces, agent infrastructure (skills and MCP) and products. Roadmap lives in each repository.

## Contributing

Try a tool with synthetic data and tell us what worked, what was unclear and what is missing. [Catalog feedback](https://github.com/NeuroKai/music-catalog-toolkit/issues) · [Royalty feedback](https://github.com/NeuroKai/royalty-waterfall/issues). Issues, reproducible bug reports and pull requests are welcome in each repository. See CONTRIBUTING there. Synthetic data only in examples and tests, never real catalogs or statements.
