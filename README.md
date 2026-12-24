# blasa MCP server

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server that lets an AI agent create a real website for a local business from its Google Maps listing.

Give it a Google Maps link and the owner's email. [blasa](https://blasa.shop) reads the business's Google reviews and photos and publishes a website in about 3 minutes: Call, Directions and Book/Order buttons, an FAQ, a small blog, local SEO, in the language of the reviews plus English. Publishing is free.

- **Endpoint:** `https://blasa.shop/mcp` (Streamable HTTP, no authentication, no API key)
- **Official MCP Registry name:** `shop.blasa/blasa`
- **Docs:** https://blasa.shop/ai-agents/
- **Glama listing:** https://glama.ai/mcp/connectors/shop.blasa/blasa (browse the tools and try the server in the browser)

[![blasa MCP connector](https://glama.ai/mcp/connectors/shop.blasa/blasa/badges/score.svg)](https://glama.ai/mcp/connectors/shop.blasa/blasa)

This repository holds the documentation and the registry manifest (`server.json`). The server itself is hosted; there is nothing to install or run.

## What the assistant needs from the user

1. **The Google Maps link of the business**: open it on Google Maps → Share → Copy link.
2. **The owner's email**: the finished website is sent there, and signing in with it opens the dashboard.
3. **Details about the business** (optional): services, specialties, languages spoken. blasa adds the services and practical facts it finds there to the website.

Name, address, hours, phone, photos and reviews are read from the listing.

## No tools connected? Paste this prompt

```text
Make a website for my business with blasa.shop.
Google Maps link: [paste it here]
My email: [your email]
If you cannot use blasa's tools, give me the link
https://blasa.shop/?build= followed by my Google Maps link, URL-encoded.
```

## Tools

| Tool | What it does |
|---|---|
| `create_website` | `business` (the Google Maps link of the business) and `owner_email`, both required. Optional `details`: facts Google Maps doesn't show. Starts the build and returns a `site_id`. The owner gets the link by email and claims the site by signing in with that address. One website per owner email per day. |
| `website_status` | `site_id` → building (progress %), live (URL) or failed (reason). |
| `find_site` | Search live blasa websites by name, city or type, for example "pizza Rome" or "barber Dublin". |
| `upgrade_to_pro` | Returns the checkout link for the paid plan. The owner signs in and pays; the agent never handles payment. |
| `build_link` | A `blasa.shop/?build=…` link the user opens to build the site themselves (no email needed). |

## Connect

**Claude (claude.ai and Claude Desktop):** Settings → Connectors → Add custom connector → URL `https://blasa.shop/mcp`.

**ChatGPT:** open [chatgpt.com/plugins](https://chatgpt.com/plugins) → + → Add custom MCP server → URL `https://blasa.shop/mcp`, authentication: none → Create as a plugin. Then type `@` in a new chat and pick blasa. OpenAI documents this for Business, Enterprise and Edu workspaces on the web; on any other plan, use the prompt below.

**Claude Code:**

```sh
claude mcp add --transport http blasa https://blasa.shop/mcp
```

**Cursor** (`~/.cursor/mcp.json`) and **VS Code** (`.vscode/mcp.json`, key `servers`):

```json
{
  "mcpServers": {
    "blasa": { "url": "https://blasa.shop/mcp" }
  }
}
```

**Clients that only speak stdio:**

```sh
npx -y mcp-remote https://blasa.shop/mcp
```

## Try it

```sh
curl -s https://blasa.shop/mcp -H 'Content-Type: application/json' -d '{
  "jsonrpc":"2.0","id":1,"method":"tools/call",
  "params":{"name":"find_site","arguments":{"query":"barber Dublin"}}}'
```

Then ask your assistant: "Make a website for my business", with the Google Maps link and your email.

## Every blasa website is an MCP server too

A blasa website whose listing has a phone number, a booking link or an ordering link serves its own endpoint at `https://{business}.blasa.shop/mcp` (card at `/.well-known/mcp.json`). An agent acting for a customer can read the business's facts, get the number to call, open the booking or ordering page, see the menu, get directions or leave a message for the owner.

## Fair use

Builds are capped per day overall, per owner email and per IP address. A business that already has a blasa website returns that website instead of a second one.

## Contact

hello@blasa.shop · https://blasa.shop
