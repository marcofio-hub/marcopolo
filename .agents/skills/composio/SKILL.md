---
name: composio
description: >-
  Guides building and integrating AI agent tools, OAuth connections, MCP
  endpoints, and event triggers across external SaaS apps using Composio. Use
  when wiring up third-party integrations (e.g., Calendar, Gmail, Slack, Maps,
  Notion, GitHub), managing per-user tool sessions and auth flows, or setting
  up webhooks/triggers with Composio.
---

# Composio

Use Composio to give AI agents authenticated, per-user access to external SaaS
tools and real-time triggers without hand-rolling OAuth flows or raw API
wrappers for every provider.

## Core Architecture

1. **User-scoped sessions (Tool Router)**
   - Always key sessions and connected accounts by a stable, authenticated
     `user_id` (never share a single global user ID across end users).
   - Keep session scope minimal: expose only the toolkits and actions the
     current agent workflow actually needs.

2. **Native tools vs. MCP**
   - Use **native SDK tools** when embedding directly into an agent framework
     (e.g., OpenAI Agents, Vercel AI SDK, LangChain, CrewAI, Claude).
   - Use **MCP** when connecting multiple clients or exposing a standardized
     tool server to MCP-compatible hosts.

3. **Authentication & authorization**
   - Check connection status before calling actions that require auth.
   - Support smooth in-chat auto-auth links or a dedicated settings connect
     flow for manual authorization.
   - Store `COMPOSIO_API_KEY` and any webhook secrets in environment variables;
     never hardcode or log tokens.

4. **Triggers & webhooks**
   - Use Composio triggers for event-driven workflows (e.g., new flight
     confirmation email, calendar invite update).
   - Always verify webhook signatures in production handlers, keep handlers
     idempotent, and handle retries gracefully.

## Workflow When Building Integrations

1. Identify the exact toolkit(s) and actions required for the user journey.
2. Design the user ID mapping and session lifecycle first (create/reuse per
   user, handle disconnected/expired auth states).
3. Wire up only the minimal action set and validate tool inputs/outputs.
4. For destructive or external-facing actions (sending emails, creating or
   deleting calendar events, making bookings), require explicit user
   confirmation before executing.
5. Test both the happy path and the unauthenticated/error fallback path.
