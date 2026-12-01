---
name: publish-and-domain
description: Publish a Floot app or website, update the live version, take it offline, or connect a custom domain. Use when the user wants something built with Floot to go live, be deployed, get a public link or use their own domain name, or asks whether their Floot app is published.
---

# Publish a Floot app and connect a domain

If Floot's tools are missing or ask for sign-in, use the `connect-floot` skill first.

## Publish

1. Find the project and call `get_publish_status` to see whether it's already live.
2. Run `typecheck` and fix errors first. Publish only work the user knows about.
3. Read the `publishing` guide, then call `publish_app`.
   - **First publish:** Floot may show the user a form to pick the address. Nothing is live until they press Publish there, so don't report it as published.
   - **Already live:** the call replaces the live version straight away.
4. Follow the job to its end and give the user the live link from the result.

## Custom domain

- Check `get_publish_status` first; it lists domains already connected. Custom domains need a paid Floot plan.
- Start the domain setup through `publish_app`, as the `publishing` guide describes. Floot's setup screen shows the exact DNS records. Never guess DNS values.
- A domain is connected only when its status says so. DNS changes can take time.

## Rules

- Say before publishing that the address is public, unless the app is published internally.
- Taking an app offline removes its public address. Confirm with the user first.
- If a publish fails, report the real error, read `get_logs`, and fix the cause before trying again.
- Never claim an app is live, or a domain works, without the status to show it.
