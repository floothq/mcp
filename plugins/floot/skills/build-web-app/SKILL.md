---
name: build-web-app
description: Build a web app with Floot, with a database, login and hosting. Use when the user wants a working app made and hosted, such as a SaaS product, dashboard, customer portal, booking system, CRM, marketplace, tracker or internal tool, or asks for an AI app builder. Also for turning a spreadsheet or manual process into an app. Not for a mock-up, a one-off script, or a codebase they already host somewhere else and want to keep there.
---

# Build a web app with Floot

Goal: a working first version the user has tried in the preview.

If Floot's tools are missing or ask for sign-in, use the `connect-floot` skill first.

## Agree on a small first version

- State in a few lines who uses the app, the main thing they do, and what you'll leave for later. Then start; don't wait unless something important is unclear.
- Ask first when a wrong guess would be costly, such as who may see whose data.

## Steps

1. Read Floot's `floot-overview` guide, then create the project with `create_project`. Give the user the preview link exactly as returned, so they can watch.
2. Read the `design` guide and settle the look before building screens.
3. Build the main screens first with sample data. Read the `primitives` guide before the first page or endpoint.
4. Add the database and login if the app needs them (see the `resources` guide), and replace the sample data with real data.
5. For each other feature (payments, email, file uploads, push, scheduled jobs, AI, realtime), check the guide list from `get_guides` and read that feature's guide before building it.
6. Run `typecheck` and try the main flow. When something fails, read `get_logs` before guessing.

## Rules

- Check permissions on the server, not only in the interface: each user sees only what they should.
- Never ask for API keys or passwords in the chat. Use Floot's credential request, which the user fills in on Floot's own form.
- If importing the user's data, show what will be imported and confirm first.

## Done means

- The main flow works from start to finish with real data.
- You've said what's built, what's left out, and anything the user must set up.
- Offer to publish. Don't publish until the user asks; then use the `publish-and-domain` skill.
