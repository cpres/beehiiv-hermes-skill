---
name: beehiiv
description: "Manage newsletter posts, subscriber stats, and cross-posting with Beehiiv API — integrated with a Strapi blog backend."
---

# Beehiiv Newsletter Skill — Hermes Agent

Integrate **Beehiiv** (the newsletter platform) with [Hermes Agent](https://hermes-agent.nousresearch.com) using the Beehiiv REST API. Supports drafting, publishing, analytics, and cross-posting from Strapi blog posts.

**Base URL:** `https://api.beehiiv.com/v2/`
**Auth:** Bearer token via `Authorization` header

---

## Quick Install

```bash
# Install from the Hermes skills hub (once published)
hermes skills install beehiiv

# Or install from this repo directly
hermes skills install https://raw.githubusercontent.com/cpres/beehiiv-hermes-skill/main/SKILL.md
```

Then load it in any session:
```
/skill beehiiv
```

---

## Setup

### 1. Get Your API Key

1. Go to **beehiiv Dashboard → Settings → API Keys**
2. Create a new API key (or copy an existing one)
3. Save it:

```bash
cat > ~/hermes/beehiiv-config.env << 'ENVEOF'
BEEHIIV_API_KEY=bh_xxxxxxxxxxxxxxxxxxxx
BEEHIIV_PUBLICATION_ID=pub_xxxxxxxxxxxxx
ENVEOF
```

### 2. Get Your Publication ID

```bash
source ~/hermes/beehiiv-config.env
curl -s -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  "https://api.beehiiv.com/v2/publications" \
  | python3 -m json.tool
```

Find your publication ID (starts with `pub_`) and add it to `~/hermes/beehiiv-config.env`.

---

## API Reference

### Publications & Stats

```bash
source ~/hermes/beehiiv-config.env
curl -s -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  "https://api.beehiiv.com/v2/publications/$BEEHIIV_PUBLICATION_ID" \
  | python3 -m json.tool
```

Response includes:
- `subscriber_count` — total subscribers
- `active_subscriptions` — currently active
- `open_rate`, `click_rate` — engagement metrics
- `publication_name`, `publication_url`

### List Subscribers

```bash
source ~/hermes/beehiiv-config.env
curl -s -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  "https://api.beehiiv.com/v2/publications/$BEEHIIV_PUBLICATION_ID/subscriptions?limit=10" \
  | python3 -m json.tool
```

Supports pagination with `&page=N`.

### Get Subscription Stats

```bash
source ~/hermes/beehiiv-config.env
curl -s -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  "https://api.beehiiv.com/v2/publications/$BEEHIIV_PUBLICATION_ID/subscriptions/stats" \
  | python3 -m json.tool
```

### Posts — Create a Draft

```bash
source ~/hermes/beehiiv-config.env
curl -s -X POST \
  -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  -H "Content-Type: application/json" \
  "https://api.beehiiv.com/v2/publications/$BEEHIIV_PUBLICATION_ID/posts" \
  -d @- << 'JSONEOF'
{
  "title": "Your Newsletter Title",
  "subtitle": "Optional subtitle or preview text",
  "content": "<p>Your newsletter HTML content here</p>",
  "audience": "all",
  "draft": true
}
JSONEOF
```

| Field | Required | Description |
|-------|----------|-------------|
| `title` | Yes | Newsletter headline |
| `subtitle` | No | Preview text / subtitle |
| `content` | Yes | HTML body content |
| `audience` | No | `"all"`, `"free"`, or `"premium"` (default: `"all"`) |
| `draft` | No | `true` = save as draft, `false` = send now (default: `true`) |
| `tags` | No | Array of tag strings |
| `scheduled_at` | No | ISO 8601 datetime for scheduled send |

### Posts — List Drafts / Published

```bash
source ~/hermes/beehiiv-config.env
curl -s -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  "https://api.beehiiv.com/v2/publications/$BEEHIIV_PUBLICATION_ID/posts?status=draft&limit=10" \
  | python3 -m json.tool
```

Status filter: `draft`, `sent`, `scheduled`, or omit for all.

### Posts — Send a Draft

```bash
source ~/hermes/beehiiv-config.env
curl -s -X POST \
  -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  "https://api.beehiiv.com/v2/publications/$BEEHIIV_PUBLICATION_ID/posts/{post_id}/send"
```

### Posts — Get Post Stats

```bash
source ~/hermes/beehiiv-config.env
curl -s -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  "https://api.beehiiv.com/v2/publications/$BEEHIIV_PUBLICATION_ID/posts/{post_id}" \
  | python3 -m json.tool
```

Returns: `opens`, `clicks`, `unique_opens`, `unique_clicks`, `delivered`.

### Posts — Update a Draft

```bash
source ~/hermes/beehiiv-config.env
curl -s -X PATCH \
  -H "Authorization: Bearer $BEEHIIV_API_KEY" \
  -H "Content-Type: application/json" \
  "https://api.beehiiv.com/v2/publications/$BEEHIIV_PUBLICATION_ID/posts/{post_id}" \
  -d '{"title": "Updated Title", "content": "<p>Updated HTML</p>"}'
```

---

## Python Helper (for Hermes execute_code)

```python
import os, json, urllib.request

BEEHIIV_API_KEY = None
PUBLICATION_ID = None

def beehiiv_init(env_path="~/hermes/beehiiv-config.env"):
    """Load Beehiiv config from env file."""
    global BEEHIIV_API_KEY, PUBLICATION_ID
    env_path = os.path.expanduser(env_path)
    with open(env_path) as f:
        for line in f:
            line = line.strip()
            if line and not line.startswith("#") and "=" in line:
                k, v = line.split("=", 1)
                if k == "BEEHIIV_API_KEY": BEEHIIV_API_KEY = v
                elif k == "BEEHIIV_PUBLICATION_ID": PUBLICATION_ID = v

def beehiiv_api(method, path, data=None):
    """Call the Beehiiv API. path is like '/posts' or '/posts/{id}/send'."""
    full_path = f"/v2/publications/{PUBLICATION_ID}{path}"
    url = f"https://api.beehiiv.com{full_path}"
    req = urllib.request.Request(url, method=method)
    req.add_header("Authorization", f"Bearer {BEEHIIV_API_KEY}")
    if data is not None:
        req.add_header("Content-Type", "application/json")
        body = json.dumps(data).encode()
    else:
        body = None
    try:
        with urllib.request.urlopen(req, data=body, timeout=30) as resp:
            return json.loads(resp.read().decode())
    except urllib.error.HTTPError as e:
        err_body = e.read().decode() if e.fp else ""
        return {"error": f"HTTP {e.code}", "detail": err_body}

# Examples (after beehiiv_init()):
# beehiiv_api("GET", "/posts?status=draft&limit=5")
# beehiiv_api("GET", "")  # publication details
# beehiiv_api("POST", "/posts", {"title": "...", "content": "...", "draft": True})
# beehiiv_api("POST", f"/posts/{post_id}/send")
```

---

## Workflows

### 📝 Draft a Newsletter

1. Decide the topic (garden work, plant spotlight, trails update, etc.)
2. Write the newsletter content as HTML
3. Create as a draft in Beehiiv
4. Preview/edit in the Beehiiv dashboard before sending

**Suggested structure:**
- **Header** — Catchy title + subtitle
- **From the Garden** — Personal update
- **Plant Spotlight** — Feature one species per issue
- **Upcoming** — What's next
- **CTA** — Subscribe, share, visit

### 🔗 Cross-Post a Blog Entry to Newsletter

Turn a Strapi blog post into a newsletter:

1. Fetch the blog entry from Strapi
2. Convert the content into newsletter-friendly HTML
3. Create a Beehiiv draft with the adapted content
4. Add a note + link back to the blog

```bash
source ~/hermes/strapi-config.env
curl -s -H "Authorization: Bearer $STRAPI_API_TOKEN" \
  "https://steward-bank.fly.dev/api/plants?pagination[limit]=1&sort=createdAt:desc" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(json.dumps(d['data'][0]['attributes'], indent=2))"
```

### 📊 Newsletter Health Check

1. Fetch publication stats (subscriber count, open rate, click rate)
2. Fetch recent sent posts with individual stats
3. Review the metrics

### ⏰ Schedule a Newsletter

```json
{
  "title": "...",
  "content": "...",
  "draft": false,
  "scheduled_at": "2026-06-18T09:00:00Z"
}
```

---

## Pitfalls

- **`draft: true` vs `scheduled_at`** — To schedule, set `draft: false` plus `scheduled_at`. To save as draft, set `draft: true`.
- **Content must be HTML**, not markdown. Use `<p>`, `<strong>`, `<em>`, `<a>`, `<img>` tags.
- **Rate limiting** — Beehiiv has rate limits. Add `sleep(1)` between calls if you get 429 responses.
- **Publication ID** starts with `pub_`, API key starts with `bh_`.

---

## License

MIT