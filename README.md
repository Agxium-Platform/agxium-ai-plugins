# agxium-ai-plugins

Official Agxium plugins for AI assistants. Each one connects to the Agxium MCP server at `mcp.agxium.com`, which reads your own Agxium businesses, recent order summaries, payment status and business verification without changing business data.

## Claude

This repository is a Claude plugin marketplace named `agxium`. Install the Agxium plugin in Claude Code with:

```
/plugin install agxium --marketplace Agxium-Platform/agxium-ai-plugins
```

or add the marketplace first and then install:

```
/plugin marketplace add Agxium-Platform/agxium-ai-plugins
/plugin install agxium@agxium
```

The plugin lives in [`plugins/agxium`](plugins/agxium). Its README explains what it does, how sign-in works and which questions it answers.

## Layout

| Path | What it is |
| --- | --- |
| `.claude-plugin/marketplace.json` | Claude marketplace catalog |
| `plugins/agxium/.claude-plugin/plugin.json` | Claude plugin manifest and directory listing fields |
| `plugins/agxium/.mcp.json` | Remote MCP server: `https://mcp.agxium.com/public/mcp` |
| `plugins/agxium/skills/` | Skills generated from the Agxium MCP server's skill registry |

Other assistants (ChatGPT, Gemini CLI, the MCP Registry) will be added here as they are built.

## Updating the skills

The skills are generated, not written here. From a checkout of `Agxium.Mcp.Worker`, run:

```
npm run export:public-skills -- --out <this repo>/plugins/agxium/skills --source <this repo>/plugins/agxium/SKILLS_SOURCE.json --commit <worker commit>
```

`npm run export:public-skills -- --check <this repo>/plugins/agxium/skills` confirms the copies match what the server serves.

Then raise `version` in `plugins/agxium/.claude-plugin/plugin.json` in the same pull request. Claude Code keeps installed users on their cached copy until that version changes, so new skills reach no one without the bump.

## Validation

```
claude plugin validate --strict --profile directory plugins/agxium
claude plugin validate --strict .
```

The workflow in `.github/workflows/validate.yml` runs both on every pull request.
