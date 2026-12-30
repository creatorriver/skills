# Creator River for AI agents

[![Creator River MCP connector](https://glama.ai/mcp/connectors/com.creatorriver/creatorriver/badges/score.svg)](https://glama.ai/mcp/connectors/com.creatorriver/creatorriver)

[Creator River](https://www.creatorriver.com) lets you search 10M+ YouTube, TikTok, Instagram and X creators in plain language, find business contacts, send outreach and track replies. The [Skill](https://www.creatorriver.com/skills) and plugins guide your agent from a free shortlist to approved outreach, campaign management and post tracking.

## Install

**Claude Code**

```
/plugin marketplace add creatorriver/skills
/plugin install creatorriver@creatorriver
```

The plugin adds the skill and connects the [Creator River MCP server](https://www.creatorriver.com/mcp). The first time you use it, sign in from `/mcp` and approve access in the browser.

**Gemini CLI**

```
gemini extensions install https://github.com/creatorriver/skills
```

The extension adds the skill and the Creator River MCP server; Gemini CLI asks you to sign in the first time a tool runs.

**Codex, Cursor, OpenCode and other agents**

```
npx skills add creatorriver/skills
```

Without the MCP server, the skill uses the [`creatorriver`](https://www.npmjs.com/package/creatorriver) CLI (`creatorriver` when installed in `PATH`, or `npx -y creatorriver@latest` without a global install). Run `creatorriver auth login` (or `npx -y creatorriver@latest auth login`) to approve access in your browser. CLI 0.12.2 and later output JSON by default (accepting `--json` as a compatibility no-op while rejecting missing values before subsequent flags) and support in-chat first-time outreach sender setup (`emails setup-sender`), creator demographic, follower-credibility, Amazon affiliate and TikTok Shop livestream GMV filters, deep paging, selections of up to 1,000 creators for lists and exports, branded sender names and light Markdown. Check installed commands with `creatorriver schema`. If a command or filter is missing, use the corresponding MCP tool or check `npx -y creatorriver@latest schema`.

**claude.ai**: add `https://www.creatorriver.com/api/mcp` as a custom connector.

## What it does

- Searches the creator database from a plain description: niche, content, audience, plus filters such as platform, niche, country, language, followers, views, recent viral activity, estimated creator demographics, real-follower rate and Amazon affiliate presence. It can also find creators like ones you name by handle or profile link, fuse up to five results for lookalike search, expand saved searches without duplicating history, and reopen past searches without searching again.
- Tracks live viral videos (10x+ above each creator's baseline) and rising hashtags across YouTube, TikTok and Instagram so your agent can spot breakout creators before searching.
- Filters TikTok Shop affiliates by product category and reported 30-day video or livestream GMV in USD. For a request like “Find UK creators promoting baby products”, the agent checks all listed categories and looks for evidence of shoppable videos. A showcase alone cannot establish sales.
- Checks top audience country, cadence, recent post metrics, creator profile estimates, commerce presence and per-field unlock availability (`identityAccess.available`) for free. Unlocks reveal handles, profile and video links, video titles, audience breakdowns (`audienceCredibility`) and estimated prices (including YouTube format prices) where available.
- Organizes prospects for free in custom creator lists (`list_lists`, `create_list`, `add_to_list`), previews exact unlock and email costs (`preview_export`), unlocks/reveals in batches (`prepare_export`), and exports searches, lists or campaigns as CSV.
- Exposes a full structured pricing catalog (`get_pricing`), recent credit spend and bounce refund history (`get_credit_history`), per-call `credits` billing receipts on every paid operation, and CLI `doctor`, offline `schema` introspection, `--input-file` shell-safe JSON inputs, and `--dry-run` local cost previews.
- Sets up your account’s outreach sender name and permanent address prefix once after your confirmation (`configure_sender`), reveals emails (plus optional platform WhatsApp and public phone numbers when available), previews exact recipients and live send quotes (`get_conversation` with `quoteOnly: true`), sends the outreach you approve, and keeps follow-ups in the same email conversation.
- Finds unanswered replies, shows available attachments and records external conversations or marks a reply handled when requested. It can also update the campaign brief, confirm agreed terms and mark creators as a poor fit.
- Moves or removes up to 100 creators per campaign request, preserves outreach history and reports move conflicts.
- Creates a shortlink for each campaign creator and tracks a published YouTube, TikTok or Instagram post. Read saved results or request updated metrics. Replacing a shortlink destination affects copies already shared.
- Lists the biggest creators for a set of filters or ranks picks by a campaign's taste profile, finds a creator by handle, profile link or name, and lets you exclude creators you already contacted, previously exported, or added to an uploaded list.

To check a creator while browsing YouTube, TikTok or Instagram, use the [Chrome extension](https://www.creatorriver.com/chrome-extension).

## Data and costs

- The plugin runs no local code. The skill and the MCP server talk only to Creator River at `https://www.creatorriver.com` (`/api/mcp`, `/api/v1`). For HTTP requests, see the [REST API reference](https://www.creatorriver.com/api-docs).
- Signing in creates an API key on your Creator River account. You can see and revoke it at https://www.creatorriver.com/settings/apikeys.
- Searching, browsing, viewing locked profiles, managing lists and downloading CSVs cost no credits. New searches, filtered lists and similar creator searches share a daily allowance. Named lookups and locked profile reads share a separate 24-hour allowance. Unlocked profiles are exempt. Unpaid accounts share 100 daily trend calls across videos and hashtags. Each page and repeat counts. The cap resets at midnight UTC and ends after any purchase.
- A profile unlock costs 0.5 credits once (within a rolling 24-hour new-unlock allowance of 1,000 on Free, credit packs and Starter; 3,000 on Growth; and 5,000 on Scale, plus a separate network cap; reopening unlocked profiles uses no slot). Revealing an email costs another 0.2 credits, refunded for primary paid-reveal bounces and drops. Eligible new accounts get 30 credits. Check the actual balance and limits with `get_account`.
- Before 2027-01-01 00:00 UTC, the first 100 initial outreach emails per day and in-thread follow-ups are free (paid subscriptions and prepaid plans allow 101–200/day at 0.1 credits each). From 2027-01-01 00:00 UTC, each outreach email costs 0.3 credits until a verified human email reply arrives in that conversation, after which messages in that thread cost 0 credits (check `get_conversation` with `quoteOnly: true` for the exact current price and allowance). To attach files to a reply, use the web conversation.
- Use the pricing page to compare plans. Check `get_pricing` for credit expiry, cancellation, refunds and each plan’s available payment methods and checkout link. Both `get_account` and `get_pricing` include active service `announcements` when present.
- The agent checks your budget before spending and sends only the emails you approve.
- [Privacy policy](https://www.creatorriver.com/privacy-policy) · [Terms of service](https://www.creatorriver.com/terms-of-service)

## Support

support@creatorriver.com

## License

[MIT](LICENSE)
