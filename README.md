# Creator River for AI agents

[Creator River](https://www.creatorriver.com) lets you search 10M+ YouTube, TikTok and Instagram creators in plain language, every one with a contact email, then send outreach and track replies. This repository holds the Creator River skill and Claude plugin, so your agent can run that workflow for you: describe the creators you want, review a shortlist, approve the emails, and follow the replies.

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

Without the MCP server, the skill uses the [`creatorriver`](https://www.npmjs.com/package/creatorriver) CLI (`npx -y creatorriver`), which asks you to approve it in the browser the first time.

**claude.ai**: add `https://www.creatorriver.com/api/mcp` as a custom connector.

## What it does

- Searches the creator database from a plain description: niche, content, audience, plus filters such as platform, niche, country, language, followers, views and recent viral activity. It can also find creators like ones you name by handle or profile link, fuse up to five results for lookalike search, expand saved searches without duplicating history, and reopen past searches without searching again.
- Tracks live viral videos (10x+ above each creator's baseline) and rising hashtags across YouTube, TikTok and Instagram so your agent can spot breakout creators before searching.
- Shows creator profiles with audience, recent content, engagement and an estimated price.
- Reveals emails for a selection of creators, sends the outreach you approve, and keeps follow-ups in the same email conversation.
- Keeps the campaign pipeline current: shortlists creators, records replies that came some other way, confirms collaborations, takes creators out of a campaign and updates the brief.
- Lists the biggest creators for a set of filters or ranks picks by a campaign’s taste profile, finds a creator by handle, profile link or name, keeps a saved list, and exports results as CSV. You can exclude creators you already contacted, previously exported, or added to an uploaded list.

## Data and costs

- The plugin runs no local code. The skill and the MCP server talk only to Creator River at `https://www.creatorriver.com` (`/api/mcp`, `/api/v1`).
- Signing in creates an API key on your Creator River account. You can see and revoke it at https://www.creatorriver.com/settings/apikeys.
- Searching and reading are free within daily limits. You spend credits when you open a creator, reveal an email (refunded if it bounces) or send more than the free daily emails. 100 credits cost $1, and new accounts get 30 free. The skill tells the agent to check prices first, ask before spending, and send only the emails you approve.
- [Privacy policy](https://www.creatorriver.com/privacy-policy) · [Terms of service](https://www.creatorriver.com/terms-of-service)

## Support

support@creatorriver.com

## License

[MIT](LICENSE)
