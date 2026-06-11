# 🐝 Beehiiv Hermes Skill

A [Hermes Agent](https://hermes-agent.nousresearch.com) skill for managing newsletters on **Beehiiv** — draft, publish, schedule, and track analytics, all through natural language.

## Features

- ✍️ **Draft newsletters** — Write and save as drafts in Beehiiv
- 📨 **Publish & schedule** — Send immediately or schedule for later
- 📊 **Subscriber stats** — Check subscriber counts, open rates, click rates
- 📑 **Post analytics** — Per-newsletter performance metrics
- 🔗 **Cross-post from Strapi** — Turn blog posts into newsletter content (or adapt for your own CMS)

## Quick Start

```bash
# Hermes users:
hermes skills install https://raw.githubusercontent.com/cpres/beehiiv-hermes-skill/main/SKILL.md

# Then in any session:
/skill beehiiv
```

## Setup

1. Get your Beehiiv API key from **Settings → API Keys** in your Beehiiv dashboard
2. Find your publication ID using the API (instructions in [`SKILL.md`](SKILL.md))
3. Save both to `~/hermes/beehiiv-config.env`

## API Coverage

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/publications/{id}` | GET | Publication info + subscriber count |
| `/publications/{id}/subscriptions` | GET | List subscribers |
| `/publications/{id}/subscriptions/stats` | GET | Subscription stats |
| `/publications/{id}/posts` | POST | Create draft or send newsletter |
| `/publications/{id}/posts` | GET | List posts (filter by status) |
| `/publications/{id}/posts/{id}` | GET | Post details + stats |
| `/publications/{id}/posts/{id}/send` | POST | Send a draft |
| `/publications/{id}/posts/{id}` | PATCH | Update a draft |

## License

MIT

---

Built for [Hermes Agent](https://hermes-agent.nousresearch.com) — an open-source AI agent framework by Nous Research.