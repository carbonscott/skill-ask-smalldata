# skill-ask-smalldata

Knowledge wrapper that helps an LLM agent explore and understand the [smalldata_tools](https://github.com/slac-lcls/smalldata_tools) codebase — LCLS's HDF5-based small-data analysis framework (DetObjectFunc, ROI, azimuthal binning, droplet/photon detection, smd_producer, SmallDataAna). The skill points the agent at curated documentation (`.agent_docs/`), a SQLite code index (`.code-index.db`) covering ~940 functions and ~144 classes, and the source tree, all of which live alongside the smalldata_tools checkout at `/sdf/group/lcls/ds/dm/apps/dev/software/smalldata_tools/` on SLAC's S3DF — this repo only contains the agent-facing SKILL.md that tells the agent how to use them.

## Layout

```
claude/skills/ask-smalldata/SKILL.md      # for Claude Code users
opencode/skills/ask-smalldata/SKILL.md    # for opencode users (identical content)
```

Deployment of the `opencode/` side to the shared LCLS install is handled by the [deploy-opencode](https://github.com/carbonscott/deploy-opencode) meta-deploy script. Claude Code users can symlink the `claude/skills/ask-smalldata/` directory into their `~/.claude/skills/` to use it locally.

## Data dependency

This skill assumes the smalldata_tools repo plus its `.agent_docs/` and `.code-index.db` exist at `/sdf/group/lcls/ds/dm/apps/dev/software/smalldata_tools/`. The skill itself does not ship or sync that content — it's maintained out-of-band by the deploy-opencode maintainer via `software/update-index.sh` (which re-pulls the smalldata_tools git repo and regenerates the code index) and direct copies of `.agent_docs/` from the source project.
