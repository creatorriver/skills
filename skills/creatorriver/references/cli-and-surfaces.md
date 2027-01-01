# CLI and MCP command reference

CLI 0.12.3 and later support all 49 operations below, output JSON by default (accepting `--json` before or after subcommands as a compatibility no-op while rejecting missing values before subsequent flags), and include `emails setup-sender` (`configure_sender`) for one-time outreach sender setup directly in chat or terminal. Run `creatorriver` directly when it is installed in `PATH`, and fall back to `npx -y creatorriver@latest` only when `creatorriver` is not installed (always include `@latest` with `npx` so an older cached package is never used). CLI 0.11.0+ include creator demographic (`--creator-genders`, `--creator-age-bands`, `--creator-ethnicities`), follower-credibility (`--min-real-follower-rate`), Amazon affiliate (`--has-amazon-affiliate`) and TikTok Shop livestream GMV (`--min-tiktok-shop-live-gmv-30d`, `--max-tiktok-shop-live-gmv-30d`) filters, empty-search `relaxation` hints, service `announcements` on `account` and `pricing`, optional `whatsapp` / `publicPhone` on contact reveals, and `emails send` suppression and pause codes. On CLI older than 0.10.1, include `--campaign-id` yourself when previewing a campaign CSV. Check the installed schema or switch to MCP if a required feature is missing.

## 1. CLI Introspection, Diagnostics & Input Mechanics

- **One-shot health check:** `creatorriver doctor` (or `npx -y creatorriver@latest doctor` when not installed) checks CLI version, credential source (`CREATORRIVER_API_KEY` vs. `~/.config/creatorriver/config.json`), API reachability/latency, and authenticated account balance/limits without stopping at the first missing piece.
- **Offline schema discovery:**
  - `creatorriver schema` — compact JSON list of installed commands, HTTP methods, kinds, and cost labels (`0` network calls).
  - `creatorriver schema --group creators` or `creatorriver schema --charged-only` — filtered command list.
  - `creatorriver schema creators search` (also accepts `creators.search` or `search_creators`) — exact CLI flags, enum choices, `--no-<flag>` boolean negations, and JSON Schema.
- **Shell-safe JSON inputs (`--input-file`):** every operation command accepts `--input-file <path>` (or `--input-file -` for `stdin`) as well as `--input-json '<json>'`. Explicit CLI flags override fields from the JSON object. **Always prefer `--input-file`** (or single-quoted `--input-json`) for multi-line outreach emails (`emails send`), campaign briefs, reply summaries or terms with quotes or dollar figures (`$450`, `$500`) so the shell never mangles quotes or expands `$` variables.
- Use `--dry-run` to preview the request and `estimatedMaxCredits` without spending or changing anything. Operations validate locally. Signed-in `emails send --dry-run` also requests a live quote for the campaign and creator. The draft stays local. A suppression, unsubscribe or pause blocks the preview.
- CLI 0.12.3 compares the live quote with any supplied `--expected-recipient`, `--recipient-version` and `--max-credits`. A mismatch returns exit 5 and `error.details.quote`. Ask before changing approved fields. Without a live quote, use the estimate only for planning.
- A request can time out after 90 seconds (exit 8). The server may still have completed the action. Check the conversation or purchase history before retrying. For an email retry, keep the same approved input, including the original idempotency key if supplied.
- **Standard JSON output & exit codes:**
  - JSON output is always the default (`--json` is accepted as a no-op in CLI 0.12.1+; if an older CLI rejects `--json`, omit `--json` and continue).
  - Success (`exit 0`, `stdout`): `{"ok":true,"data":...}`
  - Failure (`exit 1..9`, `stderr`): `{"ok":false,"error":{"code","message","details"?,"requestId"?}}`
  - Exit codes: `0` ok, `1` `internal`, `2` `invalid_input` (fix `details.issues`), `3` `unauthorized` (`auth login`), `4` `not_found`, `5` `conflict` (missing precondition such as `contacts reveal` or `emails setup-sender` with `details.reason` `sender_setup_required`, prefix conflict `sender_prefix_taken` / `sender_prefix_locked` / `reserved`, `reply_recipients_changed`, idempotency key conflict, or `details.code` `unsubscribed` / `recipient_suppressed`), `6` `insufficient_credits` (share `details.buyCreditsUrl` for plan comparison), `7` `rate_limited` (check `details.resetAt` when present, share `details.buyCreditsUrl` when a purchase lifts the cap, and note `details.supportEmail`), `8` `network_error`, `9` `login_pending` (`auth login --wait`).

## 2. Preview filters and campaign tasks

Check the installed CLI with `creatorriver schema creators browse`. For the live category list use `creatorriver searches filters`. A showcase matches any listed product category, including a secondary one. TikTok Shop filters require `--platforms` to be omitted or include `tiktok`, and numeric ranges require `min <= max`. Keep creator location separate from Shop market. These previews validate inputs locally.

```bash
creatorriver creators browse --has-tiktok-shop --dry-run
creatorriver creators browse --platforms tiktok --min-tiktok-shop-gmv-30d 1000 --max-tiktok-shop-gmv-30d 50000 --dry-run
creatorriver creators browse --platforms tiktok --min-tiktok-shop-live-gmv-30d 500 --max-tiktok-shop-live-gmv-30d 25000 --dry-run
creatorriver creators browse --platforms tiktok --markets uk --tiktok-shop-categories baby_maternity --dry-run
creatorriver creators browse --creator-genders female --creator-age-bands 25-34,35-44 --min-real-follower-rate 0.7 --has-amazon-affiliate --dry-run
creatorriver creators search --query "stroller reviews" --markets uk --tiktok-shop-categories baby_maternity --dry-run
creatorriver creators similar --creator-id "$CREATOR_ID" --platforms tiktok --tiktok-shop-categories baby_maternity,toys_hobbies --dry-run
creatorriver emails setup-sender --sender-name "River Studio" --sender-prefix river-studio --dry-run
creatorriver conversations record --campaign-id "$CAMPAIGN_ID" --creator-id "$CREATOR_ID" --disposition positive --summary "Moved to WhatsApp" --handled --dry-run
creatorriver conversations confirm --campaign-id "$CAMPAIGN_ID" --creator-id "$CREATOR_ID" --terms "Agreed on deliverables and timeline" --deliverables "one 60-second YouTube integration" --dry-run
```

Use IDs from the user's campaign and search. Remove `--dry-run` only for the intended operation. JSON uses `hasTikTokShop`, `tiktokShopCategories` (an array), `minTikTokShopGmv30d` / `maxTikTokShopGmv30d` and `minTikTokShopLiveGmv30d` / `maxTikTokShopLiveGmv30d` (USD), `creatorGenders`, `creatorAgeBands`, `creatorEthnicities`, `minRealFollowerRate` (fraction in `(0, 1]`), `hasAmazonAffiliate`, and `handled`. Creator demographic filters are estimates about the creator, not the audience. If the client lacks the required flag, check the latest CLI or MCP schema. Never substitute a topic search for a product filter.

Use `campaigns status` to read saved results. A refresh fetches public metrics and updates the saved snapshot. Moves, removals and tracking changes are free writes. Confirm which creator, campaign, link or post will change. Check `skippedConflictCreatorIds` after a move.

```bash
creatorriver campaigns status --campaign-id "$CAMPAIGN_ID" --stage monitoring --dry-run
creatorriver campaigns move-creators --campaign-id "$CAMPAIGN_ID" --target-campaign-id "$TARGET_ID" --creator-ids "$CREATOR_IDS" --dry-run
creatorriver campaigns remove-creators --campaign-id "$CAMPAIGN_ID" --creator-ids "$CREATOR_IDS" --dry-run
creatorriver campaigns track-link --campaign-id "$CAMPAIGN_ID" --creator-id "$CREATOR_ID" --destination-url "$LANDING_URL" --dry-run
creatorriver campaigns track-post --campaign-id "$CAMPAIGN_ID" --creator-id "$CREATOR_ID" --post-url "$POST_URL" --dry-run
creatorriver campaigns refresh-post --campaign-id "$CAMPAIGN_ID" --creator-id "$CREATOR_ID" --dry-run
```

Use comma-separated IDs for `CREATOR_IDS` (1–100). For a known fee in USD, add `--agreed-price-usd` to `campaigns track-post`. A different post replaces the tracked target. A different landing page changes the destination of the existing shortlink.

## 3. Task-Local Search Result Reuse (Avoid Repeat Searches)

`creators search` already returns the first page of matches in `results` (do not immediately call `searches get`, which only reopens a saved search later by `--search-id` alone without `--offset` paging flags). When running `creators search`, `creators similar`, or `creators browse` in CLI mode, **save the complete stdout JSON to a task-local temporary file** before summarizing:

```bash
results="$(mktemp)"
creatorriver creators search --campaign-id "$CAMPAIGN_ID" --query "skincare routines" --markets us --platforms tiktok,youtube > "$results"
```

- Check for success, then parse that saved JSON file to render a concise shortlist for the user and to build follow-up `lists add`, `exports preview`, `exports prepare`, or `contacts reveal-batch` inputs.
- Never pipe the only copy through `head` or truncate `creatorId` strings, and **never re-run a search just to recover IDs** that were omitted from a chat table.

## 4. Paging, selection and allowances

- Keep the original filters and campaign when passing `pagination.nextCursor` to `creators browse --cursor`. For a saved search at rank 100, request the next 100 with `searches expand --search-id "$SEARCH_ID" --after-rank 100 --limit 200`. Respect the account limit. End paging when `pagination.hasMore` is false. If `pagination.limitReason` is `exclusion_budget`, keep exclusions in place and suggest narrower filters. More matches may exist beyond the accessible pages. If `creators search` or first-page filtered `creators browse` returns 0 matches with a `relaxation` object, confirm `relaxation.droppedFilters` with the user before retrying with `relaxation.suggestedFilters` replacing the previous filter flags.
- `lists add`, `exports preview`, `lists export` and `campaigns export` accept up to 1,000 selected IDs. Preview and download the same selection. A search export takes `--scope all` or `--scope added`. Never drop a requested subset to make the command succeed. New profile unlocks draw from a rolling 24-hour allowance (`account.creatorUnlock`: 1,000 on Free, credit packs and Starter; 3,000 on Growth; 5,000 on Scale, plus a separate network cap; reopening unlocked profiles uses no slot). In `exports prepare` and `contacts reveal-batch`, handle any top-level `rateLimit` (`unlock_limit`, retry after `resetAt`, offering an upgrade only when `upgradeTarget` is returned) separately from `billing` (`insufficient_credits`, retry after top-up).
- `creators find` and locked `creators get` share a 24-hour allowance. Each distinct reference or locked ID counts once. Unlocked profile reads are exempt. Check `pricing` for the account and network limits.
- Unpaid accounts share 100 successful trend calls per UTC day across both endpoints and all keys. Extra pages and repeats count. Any purchase lifts this cap.

### Campaign CSV without emails

These commands validate locally. Run the first without `--dry-run` to get the quote. **If `exports preview` reports pending unlocks and `totalCostCredits` exceeds the user's approved budget or `canAfford` is false, stop before `exports prepare` and before `campaigns export` / `lists export` / `searches export`** (downloading an unprepared CSV leaves locked handles, links and emails blank and still records every row for `excludeExported`); ask whether to approve the full quote or pass an affordable `--creator-ids` subset. If the budget covers it and `canAfford` is true, prepare only `pendingCreatorIds` in batches of up to 10. Skip preparation when none are pending (or when the user explicitly requests already-unlocked rows only). Download the original selection. Keep `--campaign-id` and `--no-include-email` on all three calls.

```bash
creatorriver exports preview --campaign-id "$CAMPAIGN_ID" --creator-ids "$CREATOR_IDS" --no-include-email --dry-run
creatorriver exports prepare --campaign-id "$CAMPAIGN_ID" --creator-ids "$PENDING_IDS" --no-include-email --dry-run
creatorriver campaigns export --campaign-id "$CAMPAIGN_ID" --creator-ids "$CREATOR_IDS" --no-include-email --dry-run
```

Use `contacts reveal-batch` only for approved campaign contact lookups. It can add members and reveal emails. Preview with `exports preview --creator-ids "$CREATOR_IDS"` alone so the estimate includes prospective members. The actual cost can be lower when emails are unavailable.

## 5. MCP tools and CLI commands

| MCP tool | CLI command | Kind, Cost & Key Flags |
| :--- | :--- | :--- |
| `get_account` | `creatorriver account` | `read` · Free |
| `get_pricing` | `creatorriver pricing` | `read` · Free (`--charged-only`, `--group`) |
| `get_credit_history` | `creatorriver credits` | `read` · Free (`--days`, `--limit`, `--offset`) |
| `search_creators` | `creatorriver creators search` | `read` · Free (daily search quota; `--query` req, `--platforms`, `--markets`, `--creator-age-bands`, `--min-real-follower-rate`, `--has-amazon-affiliate`, `--limit`) |
| `browse_creators` | `creatorriver creators browse` | `read` · Free (filtered lists use daily search quota; `--platforms`, `--markets`, `--campaign-id`, `--cursor`, `--limit`) |
| `find_creator` | `creatorriver creators find` | `read` · Free (shared 24-hour lookup allowance; `--reference` req) |
| `find_similar_creators` | `creatorriver creators similar` | `read` · Free (daily search quota; `--creator-id` req, `--additional-creator-ids`, `--platforms`) |
| `list_trending_videos` | `creatorriver trends videos` | `read` · Free (shared daily trend allowance for unpaid accounts; `--platform`, `--window`, `--country`) |
| `list_trending_hashtags` | `creatorriver trends hashtags` | `read` · Free (shared daily trend allowance for unpaid accounts; `--platform`, `--window`, `--sort`) |
| `list_searches` | `creatorriver searches list` | `read` · Free (`--campaign-id`, `--page`, `--limit`) |
| `get_search` | `creatorriver searches get` | `read` · Free (`--search-id` req; reopens a past search, no `--offset`) |
| `expand_search` | `creatorriver searches expand` | `write` · Free (same-day expand uses no extra quota; `--search-id` req, `--limit` req, `--after-rank`) |
| `get_search_filters` | `creatorriver searches filters` | `read` · Free |
| `update_search` | `creatorriver searches update` | `write` · Free (`--search-id` req, `--name`, `--archived`) |
| `export_search` | `creatorriver searches export` | `write` · Free (records exported creators; `--search-id` req, `--scope`, `--no-include-email`) |
| `get_creator` | `creatorriver creators get` | `read` · Free (locked profiles share the lookup allowance; `--creator-id` req, `--campaign-id`) |
| `unlock_creator` | `creatorriver creators unlock` | `spend` · `0.5` credits first time (`--creator-id` req) |
| `save_creator` | `creatorriver creators save` | `write` · Free (`--creator-id` req, `--list-id`, `--search-id`) |
| `unsave_creator` | `creatorriver creators unsave` | `write` · Free (`--creator-id` req) |
| `list_saved_creators` | `creatorriver creators saved` | `read` · Free (`--page`, `--limit`) |
| `list_lists` | `creatorriver lists list` | `read` · Free |
| `create_list` | `creatorriver lists create` | `write` · Free (`--name` req) |
| `update_list` | `creatorriver lists update` | `write` · Free (`--list-id` req, `--name` req) |
| `delete_list` | `creatorriver lists delete` | `write` · Free (`--list-id` req) |
| `get_list` | `creatorriver lists get` | `read` · Free (`--list-id` req, `--platform`, `--page`, `--limit`) |
| `add_to_list` | `creatorriver lists add` | `write` · Free (up to 1,000 creators/call; `--list-id` req, `--creator-ids` req, `--search-id`) |
| `remove_from_list` | `creatorriver lists remove` | `write` · Free (`--list-id` req, `--creator-id` req) |
| `export_list` | `creatorriver lists export` | `write` · Free (records exported creators; `--list-id` req, `--creator-ids`, `--platform`, `--no-include-email`) |
| `preview_export` | `creatorriver exports preview` | `read` · Free CSV quote (`--list-id` / `--campaign-id` / `--search-id` / `--creator-ids`, `--no-include-email`) |
| `prepare_export` | `creatorriver exports prepare` | `spend` · Up to `0.7` credits/creator (`0.5` without email; max 10/call; `--creator-ids` req, `--campaign-id`, `--no-include-email`) |
| `list_campaigns` | `creatorriver campaigns list` | `read` · Free (`--status`, `--page`, `--limit`) |
| `create_campaign` | `creatorriver campaigns create` | `write` · Free (`--brief` req, `--name`, `--status`) |
| `update_campaign` | `creatorriver campaigns update` | `write` · Free (`--campaign-id` req, `--name`, `--brief`, `--status`, `--archived`) |
| `get_campaign_status` | `creatorriver campaigns status` | `read` · Free (`--campaign-id` req, `--stage`, `--page`, `--limit`) |
| `add_creator` | `creatorriver campaigns add` | `spend` · `0.5` credits first unlock (`--campaign-id` req, `--creator-id` req, `--search-id`) |
| `remove_campaign_creators` | `creatorriver campaigns remove-creators` | `write` · Free (1–100 creators; `--campaign-id` req, `--creator-ids` req) |
| `move_campaign_creators` | `creatorriver campaigns move-creators` | `write` · Free (1–100 creators; `--campaign-id` req, `--target-campaign-id` req, `--creator-ids` req) |
| `export_campaign` | `creatorriver campaigns export` | `write` · Free (records exported creators; `--campaign-id` req, `--creator-ids`, `--no-include-email`) |
| `reveal_contact` | `creatorriver contacts reveal` | `spend` · Up to `0.7` credits (`0.5` unlock + `0.2` email, optional `whatsapp`/`publicPhone`; `--campaign-id` req, `--creator-id` req) |
| `reveal_contacts` | `creatorriver contacts reveal-batch` | `spend` · Up to `0.7` credits/creator (max 10/call; `--campaign-id` req, `--creator-ids` req, `--search-id`) |
| `configure_sender` | `creatorriver emails setup-sender` | `write` · Free (one-time permanent account sender setup; `--sender-name` req, `--sender-prefix` req) |
| `send_email` | `creatorriver emails send` | `send` · Prefer `--input-file` (`--campaign-id` req, `--creator-id` req, `--body` req, `--subject`, `--body-format`, `--sender-name`, `--expected-recipient`, `--recipient-version`, `--max-credits`, `--idempotency-key`) |
| `get_conversation` | `creatorriver conversations get` | `read` · Free (`--campaign-id` req, `--creator-id` req, `--quote-only`) |
| `record_reply` | `creatorriver conversations record` | `write` · Free (`--campaign-id` req, `--creator-id` req, `--disposition` req, `--summary` req, `--handled`, `--price`, `--live-window`) |
| `confirm_collaboration` | `creatorriver conversations confirm` | `write` · Free (`--campaign-id` req, `--creator-id` req, `--terms` req, `--deliverables`, `--price`, `--live-window`) |
| `create_tracking_link` | `creatorriver campaigns track-link` | `write` · Free (`--campaign-id` req, `--creator-id` req, `--destination-url` req) |
| `track_campaign_post` | `creatorriver campaigns track-post` | `write` · Free (`--campaign-id` req, `--creator-id` req, `--post-url` req, `--agreed-price-usd`) |
| `refresh_campaign_post` | `creatorriver campaigns refresh-post` | `write` · Free (`--campaign-id` req, `--creator-id` req) |
| `exclude_creator` | `creatorriver campaigns exclude` | `write` · Free (`--campaign-id` req, `--creator-id` req, `--search-id`) |
