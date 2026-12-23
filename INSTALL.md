# Install NeuroKai Agent Skills

Review all source files before installing. These commands use Git and a local shell, with Python 3.9+ for product skills. Choose a new working directory; do not overwrite existing skill folders.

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
cp -R NeuroKai/skills/neurokai-music-business ~/.agents/skills/
```

Start a new session and ask to use the installed skill. Verify the actual platform's skill support and permissions; do not assume a chat-only client can run Python.

Smoke tests, from the clone directory:

```sh
(cd music-catalog-toolkit && python3 -m unittest discover -s tests)
(cd royalty-waterfall && python3 -m unittest discover -s tests)
python3 music-catalog-guard/skills/music-catalog-guard/scripts/catalog_guard.py music-catalog-guard/skills/music-catalog-guard/examples/source.csv music-catalog-guard/skills/music-catalog-guard/examples/target.csv
```

The last command intentionally exits 1 because the synthetic destination lacks one occurrence. Do not interpret a successful run as proof of delivery or payment. Review source, pin a verified commit for reproducibility, and update deliberately. Compatibility with each agent UI has not been certified.

References: https://agentskills.io/ and https://developers.openai.com/api/reference/cli .
