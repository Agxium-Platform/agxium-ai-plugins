# Agxium plugin for Claude

The Agxium plugin connects Claude to your Agxium account through the Agxium MCP server at `https://mcp.agxium.com/public/mcp`. It lets Claude answer questions about your own Agxium data without changing it.

## What it does

With the plugin enabled, Claude can:

- list the Agxium businesses you are allowed to access,
- show minimized summaries of recent orders,
- report the current payment status of an existing order, as Agxium records it,
- show whether a business is verified.

Every tool is read-only. The plugin cannot create or submit orders, move money, approve anything, or change business records. Each call is recorded in Agxium's internal access log.

## Setup

1. Add Agxium from Claude's plugin directory, or in Claude Code add this marketplace and install the plugin:

   ```
   /plugin marketplace add Agxium-Platform/agxium-ai-plugins
   /plugin install agxium@agxium
   ```

2. Sign in: Claude Code shows the `agxium` server as needing authentication. Run `/mcp`, select `agxium`, and sign in to Agxium in your browser to approve access. Agxium uses OAuth, so Claude never sees your password.
3. You need an Agxium account with access to at least one business.

## Example questions

- "Which Agxium businesses can I access?"
- "Show my recent Agxium orders and the payment status of the most recent one."
- "Is my Agxium business verified?"

## Skills

The `skills/` folder holds the same guidance the Agxium MCP server publishes as `skill://agxium/<name>/SKILL.md`: reporting Agxium state truthfully, reading payment status without treating a redirect or partial payment as success, and helping you report a platform problem through the Agxium feedback form. These files are generated from the server's skill registry (see `SKILLS_SOURCE.json`); do not edit them by hand.

## Network access

The plugin connects to one server, `mcp.agxium.com`, for its four read-only tools. The problem-reporting skill also uses the Agxium feedback service at `feedback.agxium.com`: only after you agree to a report draft, it either sends that draft there to get a submission link for you, or gives you the feedback form link to submit it yourself. Reports are published to the public Agxium issue hub once you submit them. The plugin sends nothing anywhere else.

## Support and policies

- Documentation: https://www.agxium.com/support#connect-claude
- Support: https://agxium.com/support
- Privacy policy: https://agxium.com/privacy
- Terms of service: https://agxium.com/terms
