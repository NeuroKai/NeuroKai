# Install NeuroKai Agent Skills

Pick the task you need. Promote My Song works with text alone. The three catalog and royalty skills include Python scripts. The routing skill only helps the agent choose a tool. Review the source before installing and use synthetic data when testing an agent.

| Task | Source | First check |
| --- | --- | --- |
| Plan three short videos | [promote-my-song](skills/promote-my-song/SKILL.md) | [Try one shot with a sheet of paper](PROMOTE-MY-SONG.md) in English, Portuguese or Spanish. |
| Validate a CSV | [music-catalog-toolkit](https://github.com/NeuroKai/music-catalog-toolkit/tree/main/skills/music-catalog-toolkit) | Two recordings on one release should share a barcode without a conflict. |
| Compare snapshots | [music-catalog-guard](https://github.com/NeuroKai/music-catalog-guard/tree/main/skills/music-catalog-guard) | The included target lacks one recording. |
| Model a payout | [royalty-waterfall](https://github.com/NeuroKai/royalty-waterfall/tree/main/skills/royalty-waterfall) | After a 20% fee and 100 in recoupment, 1,000 leaves 700 to split. |
| Select a tool | [neurokai-music-business](skills/neurokai-music-business/SKILL.md) | Ask which installed skill handles a migration comparison. |

## Verify the installed catalog checker

Save the [two-track example](https://github.com/NeuroKai/music-catalog-toolkit/blob/main/docs/upgrade.md) as `catalog.csv`. From a folder containing that file and the cloned repository, run the skill script directly.

```sh
python3 music-catalog-toolkit/skills/music-catalog-toolkit/scripts/catalog_check.py catalog.csv --format json
```

Expect one barcode conflict and exit 1. Change only `Outro` to `Luz` and run it again. Expect `[]` and exit 0. To test a copied skill, point the command at the installed script. Updating the Python package leaves previously copied skill files unchanged. To compare the same example with the [0.3.0 Python package](https://pypi.org/project/music-catalog-toolkit/0.3.0/), run `music-catalog-check catalog.csv --format json` in its environment. Expect the same results for both files.

## Read a mix report without installing a skill

[Open the silent Audio Lab example](https://neurokai.github.io/audio-lab/?demo=1#en) and choose **Copy for AI**. Paste the example into a text assistant. If clipboard access is blocked, download the example JSON instead. No plugin or audio upload is required.

> Which two timestamps deserve a listening check? For each, explain one possible cause, one uncertainty and one reversible test. Use the numbers only. Do not claim you heard the recording.

**Check the answer.** The fictional report marks a peak at 13.25 seconds and a mono drop of 8.4 dB at 39 seconds. The numbers alone cannot identify a specific instrument or prove audible distortion.

For your own work, review the text before sending it to an assistant. The report contains measurements. **Copy example link** shares only the public teaching example.

## Optional CLI

With Node.js, Git and a POSIX shell, inspect the [CLI](https://github.com/vercel-labs/skills) and list the skills. The first invocation may download the CLI. Listing does not install a skill.

```sh
export DISABLE_TELEMETRY=1
npx skills@1.12.2 add NeuroKai/music-catalog-toolkit --list
```

Choose the relevant command, then select the destination in the interactive installer. The catalog toolkit also carries a bundled migration skill. Prefer the standalone Guard repository for migration work. Install each skill once.

```sh
npx skills@1.12.2 add NeuroKai/music-catalog-toolkit --skill music-catalog-toolkit
npx skills@1.12.2 add NeuroKai/music-catalog-guard --skill music-catalog-guard
npx skills@1.12.2 add NeuroKai/royalty-waterfall --skill royalty-waterfall
npx skills@1.12.2 add NeuroKai/NeuroKai --skill promote-my-song
npx skills@1.12.2 add NeuroKai/NeuroKai --skill neurokai-music-business
```

[Discovery checks](https://github.com/NeuroKai/NeuroKai/actions/workflows/discovery.yml) use list mode only. The external CLI has [its own telemetry settings](https://www.skills.sh/docs/cli). The environment variable above disables telemetry for these commands in the same shell. Use the manual option below to avoid the external CLI.

## Manual installation

These commands use Git and a local shell, with Python 3.9+ for product skills. Choose a new working directory and avoid overwriting existing skill folders.

```sh
git clone https://github.com/NeuroKai/music-catalog-toolkit.git
git clone https://github.com/NeuroKai/music-catalog-guard.git
git clone https://github.com/NeuroKai/royalty-waterfall.git
git clone https://github.com/NeuroKai/NeuroKai.git
```

For Codex, copy each selected directory (including scripts and LICENSE) into `~/.agents/skills/`; for Claude Code use `~/.claude/skills/`. For project scope use `.agents/skills/` or `.claude/skills/` inside the project.

Example for Codex, when the destination folders do not already exist:

```sh
mkdir -p ~/.agents/skills
cp -R music-catalog-toolkit/skills/music-catalog-toolkit ~/.agents/skills/
cp -R music-catalog-guard/skills/music-catalog-guard ~/.agents/skills/
cp -R royalty-waterfall/skills/royalty-waterfall ~/.agents/skills/
cp -R NeuroKai/skills/promote-my-song ~/.agents/skills/
cp -R NeuroKai/skills/neurokai-music-business ~/.agents/skills/
```

Start a new session and ask to use the installed skill. Verify the actual platform's skill support and permissions; do not assume a chat-only client can run Python.

Smoke tests, from the clone directory:

```sh
(cd music-catalog-toolkit && python3 -m unittest discover -s tests)
(cd royalty-waterfall && python3 -m unittest discover -s tests)
(cd music-catalog-guard && python3 -m unittest discover -s tests)
python3 music-catalog-guard/skills/music-catalog-guard/scripts/catalog_guard.py music-catalog-guard/skills/music-catalog-guard/examples/source.csv music-catalog-guard/skills/music-catalog-guard/examples/target.csv
```

The last command intentionally exits 1 because the synthetic destination lacks one occurrence. Do not interpret a successful run as proof of delivery or payment. Review source, pin a verified commit for reproducibility, and update deliberately. Compatibility with each agent UI has not been certified.

References: https://agentskills.io/ and https://developers.openai.com/api/reference/cli .
