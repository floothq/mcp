---
name: connect-floot
description: Help the user connect or sign in to Floot. Use when they ask to set up or connect Floot, or when a Floot task can't start because Floot's tools are missing, switched off, signed out or returning an authorization error.
---

# Connect Floot

The plugin includes Floot's instructions, but the user connects Floot's tools themselves. Nothing can be built on Floot until they do.

## Steps

1. Check whether Floot's tools are available, such as `list_projects` or `create_project`. If they are, skip this and carry on with the task.
2. If not, tell the user in a sentence or two, using the line for where they are:
   - **Claude on the web, desktop or Cowork:** open this plugin, go to its **Connectors** tab, then add and connect Floot. If Floot is already connected, make sure it's switched on for this conversation.
   - **Claude Code:** run `/mcp`, choose Floot and sign in.
   - **Team or Enterprise:** an Owner may need to add Floot for the organization first; then each person connects it.
3. They sign in to Floot in the window that opens. A new user can create a free account there.
4. If the tools still don't appear, suggest a new conversation, then reconnecting.

## Rules

- Never ask for a password, sign-in code or API key in the chat.
- Don't pretend to have created or published anything while disconnected.
- Keep the user's request, and carry on with it once Floot is connected.
- If they'd rather not connect, say that Floot's tools are needed to build there, and help in another way if they want.

Help: https://floot.com/support
