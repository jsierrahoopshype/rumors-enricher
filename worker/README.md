# HoopsHype Rumors Monitor — Cloudflare Worker

Polls hoopshype.com/rumors/ every minute, detects new rumor posts with proper headlines, and sends Slack notifications with pre-loaded Enricher links.

> **Don't publish this folder over the live worker yet.** Checked in Cloudflare on December 30, 2026: the live worker has a storage binding, `RUMORS_KV` (namespace `HOOPSHYPE_RUMORS`), that isn't in `wrangler.toml` or the code here. The live code may therefore differ from this repo, and `wrangler deploy` would replace the live code and bindings. Compare the live code with `src/index.js` first, and bring over anything missing.

## Setup

### 1. Install Wrangler

```bash
npm install -g wrangler
wrangler login
```

### 2. Create KV Namespace

```bash
wrangler kv:namespace create SEEN_RUMORS
```

Copy the output `id` into `wrangler.toml` under `[[kv_namespaces]]`.

### 3. Set Slack Webhook Secret

```bash
wrangler secret put SLACK_WEBHOOK_URL
```

Paste your Slack incoming webhook URL when prompted.

### 4. Deploy

Read the warning at the top first.

```bash
cd worker
wrangler deploy
```

The worker has no public web address (`workers_dev` and `preview_urls` are off in `wrangler.toml`). It only runs on its schedule.

## How It Works

1. Cron trigger fires every minute
2. Fetches the HoopsHype rumors page
3. Parses HTML to find rumor articles with `<h2>` headlines and `/story/sports/nba/` URLs
4. Checks each rumor's asset ID against KV storage
5. New rumors get stored in KV (7-day TTL) and trigger a Slack notification
6. Slack message includes links to the Enricher tool and Presto Copy URL
