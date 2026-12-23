<p align="center"><img src="brand/profile-banner.svg" alt="NeuroKai | Open music intelligence" width="100%"></p>

# NeuroKai

**Open intelligence for the music industry.** I maintain open-source tools for the people who check catalogs, move releases between distributors and reconcile music royalties.

[Try the catalog validator](https://neurokai.github.io/music-catalog-toolkit/) · [Model a royalty split](https://neurokai.github.io/royalty-waterfall/) · [Explore the projects](https://neurokai.github.io/)

## Two tracks share a barcode. Is that a problem?

It depends on the release. Open the [Music Catalog Toolkit demo](https://neurokai.github.io/music-catalog-toolkit/), choose **Clean example** and change the second product ID to `demo-02`. Validate again. The same barcode now points to two releases. A repeated ISRC is a separate question about the recording.

Try it without an account or a real catalog. [English](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/quickstart.md#english) · [Português](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/quickstart.md#português) · [Español](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/quickstart.md#español)

## Projects I maintain

| Project | What you can check | Reproduce the result |
| --- | --- | --- |
| [Music Catalog Toolkit](https://github.com/NeuroKai/music-catalog-toolkit) | ISRC format, UPC/EAN check digits and conflicting release IDs in a CSV | [Expected JSON](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/examples/catalog-demo.report.json) · [Installed CLI tests](https://github.com/NeuroKai/music-catalog-toolkit/actions/workflows/installation.yml) |
| [Music Catalog Guard](https://github.com/NeuroKai/music-catalog-guard) | Missing recordings, ambiguous matches and changed metadata across two snapshots | [Synthetic snapshots](https://github.com/NeuroKai/music-catalog-guard/tree/main/skills/music-catalog-guard/examples) · [Local MCP tools](https://github.com/NeuroKai/music-catalog-guard/blob/main/skills/music-catalog-guard/MCP.md) |
| [Royalty Waterfall](https://github.com/NeuroKai/royalty-waterfall) | How fees and advance recoupment affect each participant’s payout, down to the cent | [Interactive calculator](https://neurokai.github.io/royalty-waterfall/) · [Calculation tests](https://github.com/NeuroKai/royalty-waterfall/actions/workflows/tests.yml) |

## Use the tools locally

```sh
python -m pip install music-catalog-toolkit royalty-waterfall
music-catalog-check --help
royalty-waterfall --gross 10000 --fee 20 --advance 1000 --split Artist:70 --split Label:30
```

The example leaves 7,000 to split. The artist receives 4,900 and the label receives 2,100. [Catalog package](https://pypi.org/project/music-catalog-toolkit/) · [Royalty package](https://pypi.org/project/royalty-waterfall/)

For agent workflows, [install the skills](INSTALL.md) or inspect the [music business routing skill](skills/neurokai-music-business/SKILL.md). The local Python tools handle the checks and calculations. Catalog Guard is experimental. Snapshot comparisons cannot establish rights, delivery or stream continuity.

## Help improve interoperability

- **Testing a catalog export?** [Follow the verification checklist](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/independent-verification.md) and [report what you observed](https://github.com/NeuroKai/music-catalog-toolkit/issues/4). Include your version and the expected and actual results.
- **Building a catalog integration?** Start with the [column aliases and exit codes](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/rules.md). [Propose an export format](https://github.com/NeuroKai/music-catalog-toolkit/issues/new) with fictional headers and records.
- **Checking payout rounding?** [Share a synthetic calculation](https://github.com/NeuroKai/royalty-waterfall/issues/4) that someone else can repeat.

Please use invented examples only. Keep private catalogs, statements and contracts out of public reports.

[Brand assets](brand/README.md) · [Toolkit releases](https://github.com/NeuroKai/music-catalog-toolkit/releases) · [Synthetic benchmark](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/benchmark.md)
