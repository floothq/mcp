# Floot: AI app builder and website builder

Build and host websites, web apps, mobile apps and desktop apps from a conversation with Claude. Describe what you want. Claude writes the code in a Floot project, you watch it in a live preview, and you publish it when it looks right.

Claude does the building with your own Claude subscription, so you don't buy AI credits from Floot to build.

## What you can build

- **Websites:** landing pages, portfolios, blogs, small business sites
- **Web apps:** SaaS products, dashboards, customer portals, booking systems, CRMs, internal tools
- **Mobile apps:** iOS and Android apps, built and submitted to the App Store and Google Play without a Mac
- **Desktop apps:** Windows and Mac

Projects can use a Postgres database, user sign-up and login, file storage, email, push notifications and scheduled jobs. Floot hosts them, so there are no servers to set up.

## Get started

1. Add this plugin.
2. Open the plugin's **Connectors** tab, connect Floot and sign in. You can create a free Floot account there.
3. Tell Claude what to build, for example:
   - "Build a website for my bakery with a menu and a contact form."
   - "Build a booking app for my coaching practice where clients pick a free slot."
   - "Build a client portal where customers sign in and see their invoices."
   - "Turn my Floot app into an iPhone and Android app."

## What's in the plugin

| Skill | What it does |
| - | - |
| `build-website` | Builds a website and puts it online |
| `build-web-app` | Builds a web app with a database and login |
| `build-mobile-or-desktop-app` | Makes an iOS, Android, Windows or Mac app |
| `continue-project` | Changes, fixes or debugs an app already on Floot |
| `publish-and-domain` | Publishes an app and connects a custom domain |
| `connect-floot` | Helps when Floot isn't connected or signed in |

It also points to one connector, the Floot MCP server at `https://mcp.floot.com/mcp`. The plugin runs no programs, scripts or hooks on your computer.

## What it can access

- You sign in to Floot with OAuth. Once connected, Claude can read and change the projects in your Floot account.
- Your prompts stay with Claude. Floot receives what Claude sends when it calls a Floot tool, such as the code and files for your project.
- API keys and other credentials are entered in Floot's own secure forms, never in the chat.
- Publishing puts an app on a public address unless you publish it internally. Claude publishes when you ask it to.

## Cost

Adding the plugin is free. Free Floot accounts have a daily limit on build actions, and some features, such as custom domains and live payments, need a paid plan. Hosting is metered. Current plans are at [floot.com/pricing](https://floot.com/pricing).

## Help

[Documentation](https://floot.com/integrations/mcp) · [Support](https://floot.com/support) · [Privacy policy](https://floot.com/privacy)
