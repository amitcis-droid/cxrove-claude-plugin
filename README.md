# CXRove Plugin for Claude

Manage AI voice and omnichannel support agents, audit call quality, and keep customer support knowledge bases accurate directly from Claude.

## What This Plugin Does

This plugin pairs the official remote CXRove MCP connector (`https://app.cxrove.com/api/mcp`) with structured operational skills and slash commands for customer support teams. It helps Claude inspect configured voice and chat agents, review recent call logs and transcripts, pinpoint knowledge base gaps, and draft safe configuration updates with explicit human confirmation before any write action runs.

## How to Use It

1. Install the plugin and connect your CXRove workspace under **Connectors** using OAuth 2.1 sign-in.
2. Ask Claude to review recent calls, diagnose escalations, check agent instructions, or search your CXRove knowledge bases.
3. Run `/cxrove:audit-calls` to generate a call quality and deflection summary, or `/cxrove:kb-gap-check` to find unanswered customer questions and draft knowledge base updates.

## Data and Privacy

When you connect the bundled CXRove connector and invoke its tools, Claude sends your requested queries and approved workspace updates to your CXRove account at `https://app.cxrove.com/api/mcp` over HTTPS using OAuth 2.1 authorization. This plugin contains only Markdown instructions and connector metadata; it stores no user data locally and sends no data to any third-party service outside your connected CXRove workspace. For details, see the [CXRove Privacy Policy](https://www.cxrove.com/privacy) and [MCP Guide](https://www.cxrove.com/mcp-guide).
