<p align="center"><img src="brand/profile-banner.svg" alt="NeuroKai | Open music intelligence" width="100%"></p>

# NeuroKai

I maintain [Music Catalog Toolkit](https://github.com/NeuroKai/music-catalog-toolkit) and [Music Catalog Guard](https://github.com/NeuroKai/music-catalog-guard). I build open-source tools to catch release conflicts before delivery and find missing recordings after a catalog migration.

[Try a two-track CSV](https://neurokai.github.io/music-catalog-toolkit/?example=clean#en) · [Compare two catalogs](https://github.com/NeuroKai/music-catalog-guard/tree/main/skills/music-catalog-guard/examples) · [Explore all tools for musicians](https://neurokai.github.io/)

## Two tracks share a barcode. Is that a problem?

It depends on the release. Open the [Music Catalog Toolkit demo](https://neurokai.github.io/music-catalog-toolkit/), choose **Clean example** and change the second product ID to `demo-02`. Validate again. The same barcode now points to two releases. A repeated ISRC is a separate question about the recording.

Try it in [English](https://neurokai.github.io/music-catalog-toolkit/#en), [Português](https://neurokai.github.io/music-catalog-toolkit/#pt) or [Español](https://neurokai.github.io/music-catalog-toolkit/#es). Download the standalone page to use it offline. [Follow the example](https://neurokai.github.io/catalog-checks/) or [add the check to your own workflow](https://github.com/NeuroKai/neurokai.github.io/blob/main/.github/workflows/catalog.yml).

## Community checks and fixes

- [An independent tester reproduced four synthetic cases](https://github.com/NeuroKai/music-catalog-toolkit/issues/4#issuecomment-8177138919) on Linux ARM64, including the product ID change above.
- Contributors added [support for `track_isrc`](https://github.com/NeuroKai/music-catalog-toolkit/pull/17) and [fixed a missed conflict with `release_title`](https://github.com/NeuroKai/music-catalog-toolkit/pull/22). [Compare the two header spellings](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/upgrade.md) before using exit codes in CI.
- A [Guard contribution](https://github.com/NeuroKai/music-catalog-guard/pull/5) fixed quoted headers with repeated byte order marks. [The bundled copy includes the fix](https://github.com/NeuroKai/music-catalog-toolkit/pull/66).

[Report a reproducible check](https://github.com/NeuroKai/music-catalog-toolkit/issues/4) with the revision, expected result and actual result. Use fictional data only.

## Projects I maintain

| Project | What you can check | Reproduce the result |
| --- | --- | --- |
| [Music Catalog Toolkit](https://github.com/NeuroKai/music-catalog-toolkit) | ISRC format, UPC/EAN check digits and conflicting release IDs in a CSV | [Expected JSON](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/examples/catalog-demo.report.json) · [Installed CLI tests](https://github.com/NeuroKai/music-catalog-toolkit/actions/workflows/installation.yml) |
| [Music Catalog Guard](https://github.com/NeuroKai/music-catalog-guard) | Missing recordings, ambiguous matches and changed metadata across two snapshots | [Synthetic snapshots](https://github.com/NeuroKai/music-catalog-guard/tree/main/skills/music-catalog-guard/examples) · [Local MCP tools](https://github.com/NeuroKai/music-catalog-guard/blob/main/skills/music-catalog-guard/MCP.md) |
| [Royalty Waterfall](https://github.com/NeuroKai/royalty-waterfall) | How fees and advance recoupment affect each participant’s payout, down to the cent | [Interactive calculator](https://neurokai.github.io/royalty-waterfall/) · [Calculation tests](https://github.com/NeuroKai/royalty-waterfall/actions/workflows/tests.yml) |
| [Audio Lab](https://github.com/NeuroKai/neurokai.github.io/tree/main/audio-lab) | Peaks, level differences and mono compatibility in a browser | [Numeric fixtures](https://github.com/NeuroKai/neurokai.github.io/blob/main/.github/tests/audio-lab.cjs) · [Run the example](https://neurokai.github.io/audio-lab/?demo=1#en) |

## Use the tools locally

In a fresh Python 3.9+ environment, install the [reviewed Toolkit revision](https://github.com/NeuroKai/music-catalog-toolkit/commit/74702876796e4453ddee105878f7e375288d10ee) and the royalty calculator. If you already use Toolkit 0.2.1, [compare your export headers](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/upgrade.md) before changing your workflow.

```sh
python -m pip install "music-catalog-toolkit @ https://github.com/NeuroKai/music-catalog-toolkit/archive/74702876796e4453ddee105878f7e375288d10ee.zip"
python -m pip install royalty-waterfall
music-catalog-check --help
royalty-waterfall --gross 10000 --fee 20 --advance 1000 --split Artist:70 --split Label:30
```

The example leaves 7,000 to split. The artist receives 4,900 and the label receives 2,100. [Catalog package](https://pypi.org/project/music-catalog-toolkit/) · [Royalty package](https://pypi.org/project/royalty-waterfall/)

## Agent workflows

[Choose a skill](INSTALL.md) for song promotion, metadata, migration audits or royalty calculations. Preview the available skills with the optional CLI before installing.

```sh
DISABLE_TELEMETRY=1 npx skills@1.12.2 add NeuroKai/music-catalog-toolkit --list
```

The [music business routing skill](skills/neurokai-music-business/SKILL.md) helps choose among the tools. The local Python tools handle the checks and calculations. Catalog Guard is experimental. Snapshot comparisons cannot establish rights, delivery or stream continuity.

## Does your chorus lose power in mono?

Open the **Audio Lab** example in [English](https://neurokai.github.io/audio-lab/?demo=1#en), [Português](https://neurokai.github.io/audio-lab/?demo=1#pt) or [Español](https://neurokai.github.io/audio-lab/?demo=1#es). The silent report flags an 8.4 dB drop at **0:39**. Try your own stereo mix and toggle **Mono** during the chorus. Can you still hear the same vocal details?

[See how the meter works](https://github.com/NeuroKai/neurokai.github.io/tree/main/audio-lab) · [Interpret the example with an assistant](https://github.com/NeuroKai/NeuroKai/blob/main/INSTALL.md#read-a-mix-report-without-installing-a-skill)

## What can I post about my song?

[Promote My Song](https://github.com/NeuroKai/NeuroKai/blob/main/PROMOTE-MY-SONG.md) turns one detail about your track into three short video scripts you can film in one take, without showing your face. Try the copy-and-paste version in [Português](https://github.com/NeuroKai/NeuroKai/blob/main/PROMOTE-MY-SONG.md#português), [Español](https://github.com/NeuroKai/NeuroKai/blob/main/PROMOTE-MY-SONG.md#español) or [English](https://github.com/NeuroKai/NeuroKai/blob/main/PROMOTE-MY-SONG.md#english). [Try it in the browser](https://neurokai.github.io/promote-my-song/) or [inspect the skill](https://github.com/NeuroKai/promote-my-song).

## Help improve interoperability

- **Testing a catalog export?** [Follow the verification checklist](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/independent-verification.md) and [report what you observed](https://github.com/NeuroKai/music-catalog-toolkit/issues/4). Include your version and the expected and actual results.
- **Building a catalog integration?** Start with the [column aliases and exit codes](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/rules.md). [Propose an export format](https://github.com/NeuroKai/music-catalog-toolkit/issues/new) with fictional headers and records.
- **Checking payout rounding?** [Share a synthetic calculation](https://github.com/NeuroKai/royalty-waterfall/issues/4) that someone else can repeat.

Please use invented examples only. Keep private catalogs, statements and contracts out of public reports.

[Brand assets](brand/README.md) · [Toolkit releases](https://github.com/NeuroKai/music-catalog-toolkit/releases) · [Synthetic benchmark](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/benchmark.md)
