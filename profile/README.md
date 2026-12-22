<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pros-ly/.github/main/assets/banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/pros-ly/.github/main/assets/banner-light.png" />
  <img width="100%" alt="Pros.ly — Share what you know, in your own name." src="https://raw.githubusercontent.com/pros-ly/.github/main/assets/banner-light.png" />
</picture>

# Pros.ly

**Share what you know, in your own name. Guides, structured courses, communities, and OAuth 2.1 MCP — unified in one platform.**

Operated by **WellSpun LLC**, [Pros.ly](https://www.pros.ly) is an AI-native publishing, structured course, and community platform built for independent creators, practitioners, and multi-organization teams across disciplines.

[![Website](https://img.shields.io/badge/www.pros.ly-Platform-113D32?style=flat)](https://www.pros.ly)
[![Developer Docs](https://img.shields.io/badge/Docs-MCP%20%26%20OAuth%202.1-08784F?style=flat)](https://www.pros.ly/docs)
[![Courses](https://img.shields.io/badge/Courses-Classroom-113D32?style=flat)](https://www.pros.ly/courses)
[![Communities](https://img.shields.io/badge/Communities-Portals-08784F?style=flat)](https://www.pros.ly/communities)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pros.ly-141413?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/pros-ly)
[![X](https://img.shields.io/badge/X-@pros__ly-141413?style=flat&logo=x&logoColor=white)](https://x.com/pros_ly)
[![License: MIT](https://img.shields.io/badge/License-MIT-94F4B9?style=flat&labelColor=113D32)](#license)

</div>

---

## Who we are

Pros.ly brings together what practitioners usually stitch across separate publishing tools, course hosts, community apps, and AI workflows. On Pros.ly, a guide can stand on its own under your byline, become a lesson inside a structured course, or live alongside live events and discussions inside an organization's community portal.

Free guides are openly readable on the web, via `.md` endpoints, RSS (`/feed.xml`), and `/llms.txt`. Paid guides, courses, and communities are enforced at the database layer with direct payouts through Stripe Connect.

This GitHub organization hosts public documentation, community defaults, and ecosystem resources for the [Pros.ly platform](https://www.pros.ly).

---

## What you can build on Pros.ly

<table>
<tr>
<td width="50%" valign="top">

### Guides and open distribution

Author free or paid guides in Markdown or Creator Studio with bylines, cover artwork, long-form video, threaded discussions, reactions, reading-depth analytics, revision history, and optional AI-assisted disclosure labels. Free guides publish directly to `.md`, `/feed.xml`, `/llms.txt`, and `/llms-full.txt`.

</td>
<td width="50%" valign="top">

### Structured courses

Organize curricula as `Course → Section → Guide` with free preview lessons and paid lessons. Includes video playback with timestamped notes, hands-on exercises, learner progress tracking, and an in-classroom AI Course Tutor.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Multi-organization communities

Create and belong to multiple organizations with role-based permissions (`owner`, `admin`, `editor`, `instructor`, `moderator`, `member`). Each organization gets a free or paid community portal with discussion spaces, pinned announcements, events with RSVPs, member directory, XP leaderboard, classroom access, and an ambient Community AI Assistant.

</td>
<td width="50%" valign="top">

### AI and MCP native

Connect compatible AI assistants and coding tools to Pros.ly's remote Streamable HTTP MCP server (`https://www.pros.ly/api/mcp`) with OAuth 2.1 + PKCE (`S256`) and granular scopes — keeping private drafts, revisions, media uploads, curricula, communities, and analytics under explicit user consent.

</td>
</tr>
</table>

---

## Platform architecture

```
┌───────────────────────────────────────────────────────────────────┐
│  AI Assistants & MCP Clients                                      │
│  Downloadable plugin bundles · Custom OAuth 2.1 + PKCE clients    │
├───────────────────────────────────────────────────────────────────┤
│  MCP Server (/api/mcp)                                            │
│  Streamable HTTP · OAuth 2.1 + S256 PKCE · CIMD · Granular scopes │
├───────────────────────────────────────────────────────────────────┤
│  Publishing, Classroom & Community Surfaces                       │
│  Creator Studio · Course Classroom · Organization Portals · .md   │
├───────────────────────────────────────────────────────────────────┤
│  Discovery & Open Indexes                                         │
│  Web reader · Markdown API · /feed.xml · /llms.txt · JSON-LD      │
├───────────────────────────────────────────────────────────────────┤
│  Entitlements & Direct Payouts                                    │
│  Postgres row/column guards · Stripe Connect Express destination  │
└───────────────────────────────────────────────────────────────────┘
```

---

## Connect an AI assistant via MCP

Pros.ly exposes a remote Streamable HTTP Model Context Protocol server with OAuth 2.1 + PKCE (`S256`) and Client ID Metadata Document (CIMD) support.

| Endpoint | URL |
| --- | --- |
| **MCP Server** | `https://www.pros.ly/api/mcp` |
| **Protected Resource Metadata** | `https://www.pros.ly/.well-known/oauth-protected-resource/api/mcp` |
| **Authorization Server Metadata** | `https://www.pros.ly/.well-known/oauth-authorization-server` |
| **Setup Guide** | [www.pros.ly/docs/connect](https://www.pros.ly/docs/connect) |
| **Tool Reference** | [www.pros.ly/docs/tools](https://www.pros.ly/docs/tools) |

### First-party downloadable plugin bundles

Public marketplace directory listings are currently in review. In the meantime, you can install preconfigured Pros.ly bundles or connect any compatible MCP client directly via [Custom MCP connectors](https://www.pros.ly/docs/connect):

- **Codex CLI** — [`prosly-codex-cli.zip`](https://www.pros.ly/account/mcp/downloads/prosly-codex-cli.zip) · [setup docs](https://www.pros.ly/docs/connect#codex-cli)
- **Cursor** — [`prosly-cursor.zip`](https://www.pros.ly/account/mcp/downloads/prosly-cursor.zip) · [setup docs](https://www.pros.ly/docs/connect#cursor)
- **Gemini CLI** — [`prosly-gemini-cli.zip`](https://www.pros.ly/account/mcp/downloads/prosly-gemini-cli.zip) · [setup docs](https://www.pros.ly/docs/connect#gemini-cli)
- **Google Antigravity** — [`prosly-antigravity.zip`](https://www.pros.ly/account/mcp/downloads/prosly-antigravity.zip) · [setup docs](https://www.pros.ly/docs/connect#google-antigravity)
- **ChatGPT Workspaces** — [`prosly-chatgpt.zip`](https://www.pros.ly/account/mcp/downloads/prosly-chatgpt.zip) · [setup docs](https://www.pros.ly/docs/connect#chatgpt)

Browse the full plugin guide at [www.pros.ly/docs/plugins](https://www.pros.ly/docs/plugins).

---

## Plans and monetization

| Tier | Price | Highlights |
| --- | --- | --- |
| **Free** | `$0` | Unlimited free guides with open `.md`, RSS, and `/llms.txt`; free courses and communities; full MCP connection access |
| **Creator** | `$49/mo` or `$490/yr` | Full Pros.ly AI tools, Brand Voice Kit, paid guides, paid courses, paid communities, 50 GB video and 10 GB lab `.zip` hosting, direct bank payouts via Stripe Connect |
| **Enterprise** | `$199/mo` or `$1,990/yr` | Everything in Creator plus the Pros.ly Revenue Growth AI Engine, featured platform placement, unlimited organizations, and priority support |

See current plan details and side-by-side comparison at [www.pros.ly/pricing](https://www.pros.ly/pricing).

---

## Editorial and engineering principles

- **Credit the author.** Every guide carries an explicit byline, profile link, and canonical URL across web, Markdown, RSS, and structured data.
- **Private until reviewed.** Drafts and revisions stay private until explicitly published in Creator Studio or through an authorized MCP client.
- **Disclose AI assistance.** Authors can display an **AI-assisted** label near their byline whenever AI contributes to drafting or revision.
- **Explicit OAuth consent.** Connected AI assistants only receive the scopes a creator grants, and access can be revoked anytime from account settings.
- **Open formats for free work.** Public free guides stay readable as clean HTML, raw Markdown (`.md`), RSS, and `/llms.txt` without lock-in.

---

## Stack we build on

| Layer | Technologies |
| --- | --- |
| **Web & UI** | Next.js 16, React 19, TypeScript, Tailwind CSS v4, Plate.js |
| **Data & Entitlements** | PostgreSQL (Supabase), row/column-level access guards, private revision concurrency |
| **AI & Agent Protocol** | Model Context Protocol (`@modelcontextprotocol/server`), Streamable HTTP, OAuth 2.1 + PKCE |
| **Payments & Payouts** | Stripe Connect Express (destination charges and subscriptions) |
| **Media & Storage** | Vercel Blob for private guide, course video, and downloadable lab assets |
| **Observability & Quality** | PostHog analytics, Vitest, CodSpeed benchmarks |

---

## Contributing

We welcome bug reports, documentation feedback, and pull requests across public repositories in this organization. See [CONTRIBUTING.md](https://github.com/pros-ly/.github/blob/main/CONTRIBUTING.md) for branch, PR, and issue guidelines.

- **Bugs:** include reproduction steps, expected vs. actual behavior, and environment details.
- **Features:** describe the workflow or reader problem first, then the proposed interface.
- **Security:** please **do not** open public issues for security vulnerabilities. Review [SECURITY.md](https://github.com/pros-ly/.github/blob/main/SECURITY.md) and email [support@pros.ly](mailto:support@pros.ly).

---

## Elsewhere on the web

- **Platform:** [www.pros.ly](https://www.pros.ly)
- **About & Editorial Standards:** [www.pros.ly/about](https://www.pros.ly/about)
- **Courses:** [www.pros.ly/courses](https://www.pros.ly/courses)
- **Communities:** [www.pros.ly/communities](https://www.pros.ly/communities)
- **Organizations:** [www.pros.ly/orgs](https://www.pros.ly/orgs)
- **Developer Docs:** [www.pros.ly/docs](https://www.pros.ly/docs)
- **Support Center:** [www.pros.ly/support](https://www.pros.ly/support) · [support@pros.ly](mailto:support@pros.ly)
- **Privacy Policy:** [www.pros.ly/privacy](https://www.pros.ly/privacy) · [privacy@pros.ly](mailto:privacy@pros.ly)
- **Terms of Service:** [www.pros.ly/terms](https://www.pros.ly/terms)
- **LinkedIn:** [linkedin.com/company/pros-ly](https://www.linkedin.com/company/pros-ly)
- **X:** [@pros_ly](https://x.com/pros_ly)

---

## License

Unless a repository specifies otherwise, public open-source work published in this organization is released under the [MIT License](https://github.com/pros-ly/.github/blob/main/LICENSE). Check each repository's `LICENSE` file for specifics.

---

<div align="center">

**Pros.ly** · Operated by WellSpun LLC · Phoenix, Arizona.

<sub>Guides, courses, and communities — share what you know, in your own name.</sub>

</div>
