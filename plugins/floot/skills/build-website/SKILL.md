---
name: build-website
description: Build a website with Floot and put it online. Use when the user wants a website made and hosted, such as a landing page, portfolio, blog, restaurant, small business, event or marketing site, or asks for an AI website builder. Not for a mock-up or a single HTML file, or for a site they already host somewhere else and want to keep there.
---

# Build a website with Floot

Goal: a finished site the user has seen in the preview, ready to publish.

If Floot's tools are missing or ask for sign-in, use the `connect-floot` skill first.

## Before you build

- Ask at most one short question, and only if you can't tell what the site is for. Otherwise make sensible choices and say what you chose.
- Use the user's real facts: name, services, prices, hours, contact details. Never invent reviews, customer names, awards or statistics. Where a fact is missing, use clearly marked placeholder text and list it at the end.

## Steps

1. Read Floot's `floot-overview` guide for how projects are structured.
2. Create the project with `create_project` and give the user its preview link exactly as returned, so they can watch.
3. Read the `design` guide, then settle the look (colors, type, spacing) before writing pages. Match the business; avoid a generic template look.
4. Build the pages with the user's content. Read the `primitives` guide before the first page or endpoint for file conventions.
5. A contact or sign-up form must really work: save what visitors send, or email it, and tell the user where it goes.
6. If search engines matter (most public sites), read the `ssr` guide so pages arrive as complete HTML with their own titles and descriptions.
7. Run `typecheck`, look at the site with `screenshot_preview` if available, and check a phone width.

## Done means

- Every link and form works, and it looks right on a phone.
- The user has the preview link and a list of placeholders to replace.
- Offer to publish. Don't publish until the user asks; then use the `publish-and-domain` skill.
