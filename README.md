# StyleTwin MCP Server (`app.styletwin/styletwin`)

[![StyleTwin MCP connector](https://glama.ai/mcp/connectors/app.styletwin/styletwin/badges/score.svg)](https://glama.ai/mcp/connectors/app.styletwin/styletwin)

Official hosted remote **Model Context Protocol (MCP)** server for **[StyleTwin: Outfit Planner](https://styletwin.app/)** (formerly Wearbird) — an AI stylist, digital wardrobe, and outfit planner for iPhone, iPad, and Android.

Connect your real closet to **Claude**, **ChatGPT**, **Cursor**, or any Streamable HTTP MCP client to build weather-aware outfits strictly from clothes you already own.

- **Remote MCP Endpoint (Streamable HTTP):** `https://api.styletwin.app/mcp`
- **Official MCP Registry ID:** `app.styletwin/styletwin`
- **Documentation & Setup Guide:** [https://styletwin.app/ai-chats](https://styletwin.app/ai-chats)
- **Website & Free Web Tools:** [https://styletwin.app](https://styletwin.app) · [Weekly Outfit Planner](https://styletwin.app/outfit-planner) · [AI Outfit Generator](https://styletwin.app/ai-outfit-generator) · [Trip Outfit Planner](https://styletwin.app/trip-outfit-planner) · [Weather Outfit Checker](https://styletwin.app/weather-outfits)
- **Privacy Policy:** [https://styletwin.app/privacy#ai-chats](https://styletwin.app/privacy#ai-chats)
- **Support:** [https://styletwin.app/support](https://styletwin.app/support) (`support@styletwin.app`)

---

## Quick Connect

| Client | How to Connect |
|---|---|
| **Claude (Web / Desktop / Mobile)** | Settings → Connectors → Add custom connector → paste `https://api.styletwin.app/mcp` |
| **ChatGPT** | Apps & Connectors → Add MCP Server → paste `https://api.styletwin.app/mcp` |
| **Cursor / MCP Clients** | Add a `streamable-http` remote server pointing to `https://api.styletwin.app/mcp` |

### Authentication & Privacy

- **Zero-account tools:** Weather outfit lookup and app help work immediately without sign-in.
- **OAuth 2.1 + PKCE (DCR / CIMD):** Closet tools return `401` with `WWW-Authenticate` metadata pointing to `https://api.styletwin.app/.well-known/oauth-protected-resource/mcp`. Pair your StyleTwin app (`v2.3+`) under **You → AI chats** with one code.
- **Granular controls:** Toggle **Allow changes** and **Share closet pictures** independently per chat, inspect action history, or revoke access anytime. Your personal try-on photo never leaves your phone.

---

## Capabilities (22+ MCP Tools, 4 Prompts, MCP Apps Card)

- **Daily & Weather Outfits:** Suggest outfits from your real wardrobe matched to local weather, temperature swings, rain, or specific occasions.
- **Interactive Outfit Cards (MCP Apps):** Display outfits with your real garment cutouts, swap individual pieces, save looks, or assign them to calendar days.
- **Weekly & Trip Planning:** Plan work weeks or multi-day carry-on trip capsules and log what you wore (with wear-count & cost-per-wear tracking).
- **Wardrobe Management:** Browse your digital closet, find unworn pieces, organize capsules/collections, and send new pieces from photos or shop links into your app inbox.

### Example Prompts

- *"What should I wear tomorrow in Porto? Use my closet."*
- *"Plan my office outfits for next week around the weather."*
- *"Pack carry-on outfits for 4 days in Rome from my wardrobe."*
- *"Which pieces in my closet haven't I worn this month?"*

---

## Mobile App & Free Web Tools

- **iOS & iPadOS:** [StyleTwin on the App Store](https://apps.apple.com/app/styletwin-outfit-planner/id6816617163)
- **Android:** [StyleTwin on Google Play](https://play.google.com/store/apps/details?id=app.wearbird)
- **Free zero-signup web tools:** [styletwin.app/outfit-planner](https://styletwin.app/outfit-planner) · [styletwin.app/cost-per-wear-calculator](https://styletwin.app/cost-per-wear-calculator) · [styletwin.app/how-many-outfits-to-pack](https://styletwin.app/how-many-outfits-to-pack)
