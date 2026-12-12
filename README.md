# Creator River for AI agents

[![Creator River MCP connector](https://glama.ai/mcp/connectors/com.creatorriver/creatorriver/badges/score.svg)](https://glama.ai/mcp/connectors/com.creatorriver/creatorriver)

[Creator River](https://www.creatorriver.com) lets you search 10M+ YouTube, TikTok, Instagram and X creators in plain language, find business contacts, send outreach and track replies. This repository holds the Creator River skill and Claude plugin, so your agent can run that workflow for you: describe the creators you want, organize free shortlists, preview exact credit costs, export CSVs, approve emails, and follow replies.

## Install

**Claude Code**

```
/plugin marketplace add creatorriver/skills
/plugin install creatorriver@creatorriver
```

The plugin adds the skill and connects the Creator River MCP server. The first time you use it, sign in from `/mcp` and approve access in the browser.

**Gemini CLI**

```
gemini extensions install https://github.com/creatorriver/skills
```

The extension adds the skill and the Creator River MCP server; Gemini CLI asks you to sign in the first time a tool runs.

**Codex, Cursor, OpenCode and other agents**

```
npx skills add creatorriver/skills
```

Without the MCP server, the skill uses the [`creatorriver`](https://www.npmjs.com/package/creatorriver) CLI. Use `npx -y creatorriver auth login` to approve access in your browser. TikTok Shop filters and marking email replies handled require CLI 0.8.5 or later.

**claude.ai**: add `https://www.creatorriver.com/api/mcp` as a custom connector.

## What it does

- Searches the creator database from a plain description: niche, content, audience, plus filters such as platform, niche, country, language, followers, views and recent viral activity. It can also find creators like ones you name by handle or profile link, fuse up to five results for lookalike search, expand saved searches without duplicating history, and reopen past searches without searching again.
- Tracks live viral videos (10x+ above each creator's baseline) and rising hashtags across YouTube, TikTok and Instagram so your agent can spot breakout creators before searching.
- Filters TikTok Shop affiliates by product category. For a request like “Find UK creators promoting baby products”, the agent checks all listed categories and looks for evidence of shoppable videos. A showcase alone cannot establish sales.
- Checks top audience country, cadence and recent post metrics for free. Unlocks reveal handles, profile and video links, video titles, audience breakdowns and estimated prices where available.
- Organizes prospects for free in custom creator lists (`list_lists`, `create_list`, `add_to_list`), previews exact unlock and email costs (`preview_export`), unlocks/reveals in batches (`prepare_export`), and exports searches, lists or campaigns as CSV.
- Exposes a full structured pricing catalog (`get_pricing`), recent credit spend and bounce refund history (`get_credit_history`), per-call `credits` billing receipts on every paid operation, and CLI `doctor`, offline `schema` introspection, `--input-file` shell-safe JSON inputs, and `--dry-run` local cost previews.
- Reveals emails for a selection of creators, sends the outreach you approve, and keeps follow-ups in the same email conversation.
- Finds unanswered replies, shows available attachments and records external conversations or marks a reply handled when requested. It can also update the campaign brief, confirm agreed terms and mark creators as a poor fit.
- Lists the biggest creators for a set of filters or ranks picks by a campaign's taste profile, finds a creator by handle, profile link or name, and lets you exclude creators you already contacted, previously exported, or added to an uploaded list.

## Data and costs

- The plugin runs no local code. The skill and the MCP server talk only to Creator River at `https://www.creatorriver.com` (`/api/mcp`, `/api/v1`).
- Signing in creates an API key on your Creator River account. You can see and revoke it at https://www.creatorriver.com/settings/apikeys.
- Searching, browsing, viewing locked profiles, managing lists and downloading CSVs cost no credits. New searches, filtered lists and similar creator searches share a daily allowance. Named lookups have a separate allowance.
- A profile unlock costs 0.5 credits once. Revealing an email costs another 0.2 credits, refunded for bounces and drops. Eligible new accounts get 30 credits. Check the actual balance with `get_account`.
- The first 100 outreach emails per day are free. Active Pro subscriptions and 3-month or 1-year prepaid plans allow up to 200 per day, with emails 101–200 at 0.1 credits each. Check `get_pricing` for each plan's checkout link and payment methods.
- The agent checks your budget before spending and sends only the emails you approve.
- [Privacy policy](https://www.creatorriver.com/privacy-policy) · [Terms of service](https://www.creatorriver.com/terms-of-service)

## Support

support@creatorriver.com

## License

[MIT](LICENSE)
