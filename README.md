# agent-skills

A collection of [agent skills](https://agentskills.io) for AI coding assistants.

## Skills

| Skill | Purpose |
|---|---|
| [`running-on-alliance-hpc`](skills/running-on-alliance-hpc) | Running Slurm jobs, job arrays, Python wheelhouse environments, and GPU/vLLM workloads on Digital Research Alliance of Canada HPC clusters (Fir, Narval, Nibi, Rorqual, Trillium, PAICE). |
| [`choosing-an-alliance-cluster`](skills/choosing-an-alliance-cluster) | Choosing an Alliance cluster for a workload or RAC request by access/allocation, GPU/MIG/FP8 specs, interconnect, job limits, internet access, and data locality. |
| [`choosing-a-model-by-measurement`](skills/choosing-a-model-by-measurement) | Selecting an LLM for a repeated task via task-specific evaluation, independent ground truth, structural bucketing, and cheap re-selection on new releases. |

The Alliance skills query volatile cluster facts (quotas, RGU bundles, MIG specifiers, module versions) via the public [**Alliance Docs MCP**](https://github.com/carte-uoft/alliance-docs-mcp), since `docs.alliancecan.ca` blocks automated web fetches. Connect your MCP client to the no-auth streamable-HTTP endpoint:

```
https://alliance-docs-mcp.fly.dev/mcp/
```

## Install

Using the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
# Install all skills
npx skills add UofT-Carte/agent-skills

# Or install individual skills
npx skills add https://github.com/UofT-Carte/agent-skills/tree/main/skills/running-on-alliance-hpc
npx skills add https://github.com/UofT-Carte/agent-skills/tree/main/skills/choosing-an-alliance-cluster
npx skills add https://github.com/UofT-Carte/agent-skills/tree/main/skills/choosing-a-model-by-measurement
```

Or copy a skill directory into your assistant's skills folder (e.g. `~/.agents/skills/`):

```bash
git clone https://github.com/UofT-Carte/agent-skills
cp -R agent-skills/skills/running-on-alliance-hpc ~/.agents/skills/
```

## License

[MIT](LICENSE)
