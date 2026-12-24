<p align="center"><img src="brand/profile-banner.svg" alt="NeuroKai | Open music intelligence" width="100%"></p>

# NeuroKai

**Free tools for musicians, producers and catalog teams.** Check a mix, catch a release conflict or plan a video for your song. The browser checks run on your device.

[Check a catalog](https://neurokai.github.io/music-catalog-toolkit/) · [Check a mix](https://neurokai.github.io/audio-lab/) · [Plan a video](https://neurokai.github.io/promote-my-song/) · [Model royalties](https://neurokai.github.io/royalty-waterfall/)

## Does your chorus lose power in mono?

Open the **Audio Lab** example in [English](https://neurokai.github.io/audio-lab/?demo=1#en), [Português](https://neurokai.github.io/audio-lab/?demo=1#pt) or [Español](https://neurokai.github.io/audio-lab/?demo=1#es). The silent report flags an 8.4 dB drop at **0:39**. Try your own stereo mix and toggle **Mono** during the chorus. Can you still hear the same vocal details?

[See how the meter works](https://github.com/NeuroKai/neurokai.github.io/tree/main/audio-lab) · [Interpret the example with an assistant](https://github.com/NeuroKai/NeuroKai/blob/main/INSTALL.md#read-a-mix-report-without-installing-a-skill)

## What can I post about my song?

[Promote My Song](https://github.com/NeuroKai/NeuroKai/blob/main/PROMOTE-MY-SONG.md) turns one detail about your track into three short video scripts you can film in one take, without showing your face. Try the copy-and-paste version in [Português](https://github.com/NeuroKai/NeuroKai/blob/main/PROMOTE-MY-SONG.md#português), [Español](https://github.com/NeuroKai/NeuroKai/blob/main/PROMOTE-MY-SONG.md#español) or [English](https://github.com/NeuroKai/NeuroKai/blob/main/PROMOTE-MY-SONG.md#english). [Try it in the browser](https://neurokai.github.io/promote-my-song/) or [inspect the skill](https://github.com/NeuroKai/promote-my-song).

## Two tracks share a barcode. Is that a problem?

It depends on the release. Open the [Music Catalog Toolkit demo](https://neurokai.github.io/music-catalog-toolkit/), choose **Clean example** and change the second product ID to `demo-02`. Validate again. The same barcode now points to two releases. A repeated ISRC is a separate question about the recording.

Try it in [English](https://neurokai.github.io/music-catalog-toolkit/#en), [Português](https://neurokai.github.io/music-catalog-toolkit/#pt) or [Español](https://neurokai.github.io/music-catalog-toolkit/#es). Download the standalone page to use it offline. [Follow the example](https://neurokai.github.io/catalog-checks/) or [add the check to your own workflow](https://github.com/NeuroKai/neurokai.github.io/blob/main/.github/workflows/catalog.yml).

## Projects I maintain

| Project | What you can check | Reproduce the result |
| --- | --- | --- |
| [Music Catalog Toolkit](https://github.com/NeuroKai/music-catalog-toolkit) | ISRC format, UPC/EAN check digits and conflicting release IDs in a CSV | [Expected JSON](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/examples/catalog-demo.report.json) · [Installed CLI tests](https://github.com/NeuroKai/music-catalog-toolkit/actions/workflows/installation.yml) |
| [Audio Lab](https://github.com/NeuroKai/neurokai.github.io/tree/main/audio-lab) | Peaks, level differences and mono compatibility in a browser | [Numeric fixtures](https://github.com/NeuroKai/neurokai.github.io/blob/main/.github/tests/audio-lab.cjs) · [Run the example](https://neurokai.github.io/audio-lab/?demo=1#en) |
| [Music Catalog Guard](https://github.com/NeuroKai/music-catalog-guard) | Missing recordings, ambiguous matches and changed metadata across two snapshots | [Synthetic snapshots](https://github.com/NeuroKai/music-catalog-guard/tree/main/skills/music-catalog-guard/examples) · [Local MCP tools](https://github.com/NeuroKai/music-catalog-guard/blob/main/skills/music-catalog-guard/MCP.md) |
| [Royalty Waterfall](https://github.com/NeuroKai/royalty-waterfall) | How fees and advance recoupment affect each participant’s payout, down to the cent | [Interactive calculator](https://neurokai.github.io/royalty-waterfall/) · [Calculation tests](https://github.com/NeuroKai/royalty-waterfall/actions/workflows/tests.yml) |

## Use the tools locally

```sh
python -m pip install music-catalog-toolkit royalty-waterfall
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

## Help improve interoperability

[Find a first contribution](https://github.com/search?type=issues&q=is%3Aissue%20is%3Aopen%20user%3ANeuroKai%20label%3A%22good%20first%20issue%22) · [How a community contribution added a column alias](https://github.com/NeuroKai/music-catalog-toolkit/pull/17)

- **Testing a catalog export?** [Follow the verification checklist](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/independent-verification.md) and [report what you observed](https://github.com/NeuroKai/music-catalog-toolkit/issues/4). Include your version and the expected and actual results.
- **Building a catalog integration?** Start with the [column aliases and exit codes](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/rules.md). [Propose an export format](https://github.com/NeuroKai/music-catalog-toolkit/issues/new) with fictional headers and records.
- **Checking payout rounding?** [Share a synthetic calculation](https://github.com/NeuroKai/royalty-waterfall/issues/4) that someone else can repeat.

Please use invented examples only. Keep private catalogs, statements and contracts out of public reports.

[Brand assets](brand/README.md) · [Toolkit releases](https://github.com/NeuroKai/music-catalog-toolkit/releases) · [Synthetic benchmark](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/benchmark.md)
