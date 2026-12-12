# CLI Execution & 43-Operation Surface Map

Use this reference when running Creator River via the `creatorriver` CLI (`0.8.5+`) or mapping between MCP tool names and CLI commands.

## 1. CLI Introspection, Diagnostics & Input Mechanics

- **One-shot health check:** `npx -y creatorriver doctor` checks CLI version, credential source (`CREATORRIVER_API_KEY` vs. `~/.config/creatorriver/config.json`), API reachability/latency, and authenticated account balance/limits without stopping at the first missing piece.
- **Offline schema discovery:**
  - `npx -y creatorriver schema` — compact JSON list of all 43 commands, HTTP methods, kinds, and cost labels (`0` network calls).
  - `npx -y creatorriver schema --group creators` or `npx -y creatorriver schema --charged-only` — filtered command list.
  - `npx -y creatorriver schema creators search` (also accepts `creators.search` or `search_creators`) — exact CLI flags, enum choices, `--no-<flag>` boolean negations, and JSON Schema.
- **Shell-safe JSON inputs (`--input-file`):** every operation command accepts `--input-file <path>` (or `--input-file -` for `stdin`) as well as `--input-json '<json>'`. Explicit CLI flags override fields from the JSON object. **Always prefer `--input-file`** for multi-line outreach emails (`emails send`), campaign briefs with quotes, or dollar figures (`$500`) so the shell never mangles quotes or expands `$` variables.
- **Local cost preview (`--dry-run`):** passes input validation locally and prints the target HTTP method, URL, body, structured `cost`, and `estimatedMaxCredits` without calling the API or needing a key.
- **Standard JSON output & exit codes:**
  - Success (`exit 0`, `stdout`): `{"ok":true,"data":...}`
  - Failure (`exit 1..9`, `stderr`): `{"ok":false,"error":{"code","message","details"?,"requestId"?}}`
  - Exit codes: `0` ok, `1` `internal`, `2` `invalid_input` (fix `details.issues`), `3` `unauthorized` (`auth login`), `4` `not_found`, `5` `conflict` (missing precondition, e.g. `contacts reveal` before `emails send`), `6` `insufficient_credits` (share `details.checkoutUrl` / `buyCreditsUrl`), `7` `rate_limited` (check `details.resetAt`), `8` `network_error`, `9` `login_pending` (`auth login --wait`).

## 2. TikTok Shop and replies

Check the installed CLI with `creatorriver schema creators browse`. For the live category list use `creatorriver searches filters`. A showcase matches any listed product category, including a secondary one. Keep creator location separate from Shop market. These previews validate inputs locally.

```bash
creatorriver creators browse --has-tiktok-shop --dry-run
creatorriver creators browse --platforms tiktok --markets uk --tiktok-shop-categories baby_maternity --dry-run
creatorriver creators search --query "stroller reviews" --markets uk --tiktok-shop-categories baby_maternity --dry-run
creatorriver creators similar --creator-id "$CREATOR_ID" --platforms tiktok --tiktok-shop-categories baby_maternity,toys_hobbies --dry-run
creatorriver conversations record --campaign-id "$CAMPAIGN_ID" --creator-id "$CREATOR_ID" --disposition positive --summary "Moved to WhatsApp" --handled --dry-run
```

Use IDs from the user's campaign and search. Remove `--dry-run` only for the intended operation. JSON uses `hasTikTokShop`, `tiktokShopCategories` (an array) and `handled`. If the client lacks the required flag, check the latest CLI or MCP schema. Never substitute a topic search for a product filter.

## 3. Task-Local Search Result Reuse (Avoid Repeat Searches)

When running `creators search`, `creators similar`, or `creators browse` in CLI mode, **save the complete stdout JSON to a task-local temporary file** before summarizing:

```bash
results="$(mktemp)"
npx -y creatorriver creators search --campaign-id "$CAMPAIGN_ID" --query "skincare routines" --markets us --platforms tiktok,youtube > "$results"
```

- Check for success, then parse that saved JSON file to render a concise shortlist for the user and to build follow-up `lists add`, `exports preview`, `exports prepare`, or `contacts reveal-batch` inputs.
- Never pipe the only copy through `head` or truncate `creatorId` strings, and **never re-run a search just to recover IDs** that were omitted from a chat table.

## 4. Complete 43-Operation MCP ↔ CLI Mapping

| MCP tool | CLI command | Kind & Cost Summary |
| :--- | :--- | :--- |
| `get_account` | `creatorriver account` | `read` · Free |
| `get_pricing` | `creatorriver pricing` | `read` · Free |
| `get_credit_history` | `creatorriver credits` | `read` · Free |
| `search_creators` | `creatorriver creators search` | `read` · Free (daily search quota) |
| `browse_creators` | `creatorriver creators browse` | `read` · Free (filtered lists use daily search quota) |
| `find_creator` | `creatorriver creators find` | `read` · Free (separate daily lookup quota) |
| `find_similar_creators` | `creatorriver creators similar` | `read` · Free (daily search quota) |
| `list_trending_videos` | `creatorriver trends videos` | `read` · Free |
| `list_trending_hashtags` | `creatorriver trends hashtags` | `read` · Free |
| `list_searches` | `creatorriver searches list` | `read` · Free |
| `get_search` | `creatorriver searches get` | `read` · Free |
| `expand_search` | `creatorriver searches expand` | `write` · Free (same-day expand uses no extra quota) |
| `get_search_filters` | `creatorriver searches filters` | `read` · Free |
| `update_search` | `creatorriver searches update` | `write` · Free |
| `export_search` | `creatorriver searches export` | `write` · Free (records exported creators) |
| `get_creator` | `creatorriver creators get` | `read` · Free |
| `unlock_creator` | `creatorriver creators unlock` | `spend` · `0.5` credits first time |
| `save_creator` | `creatorriver creators save` | `write` · Free |
| `unsave_creator` | `creatorriver creators unsave` | `write` · Free |
| `list_saved_creators` | `creatorriver creators saved` | `read` · Free |
| `list_lists` | `creatorriver lists list` | `read` · Free |
| `create_list` | `creatorriver lists create` | `write` · Free |
| `update_list` | `creatorriver lists update` | `write` · Free |
| `delete_list` | `creatorriver lists delete` | `write` · Free |
| `get_list` | `creatorriver lists get` | `read` · Free |
| `add_to_list` | `creatorriver lists add` | `write` · Free (up to 100 creators/call) |
| `remove_from_list` | `creatorriver lists remove` | `write` · Free |
| `export_list` | `creatorriver lists export` | `write` · Free (records exported creators) |
| `preview_export` | `creatorriver exports preview` | `read` · Free exact unlock/email quote |
| `prepare_export` | `creatorriver exports prepare` | `spend` · Up to `0.7` credits/creator (`0.5` without email; max 10/call) |
| `list_campaigns` | `creatorriver campaigns list` | `read` · Free |
| `create_campaign` | `creatorriver campaigns create` | `write` · Free |
| `update_campaign` | `creatorriver campaigns update` | `write` · Free |
| `get_campaign_status` | `creatorriver campaigns status` | `read` · Free |
| `add_creator` | `creatorriver campaigns add` | `spend` · `0.5` credits first unlock |
| `export_campaign` | `creatorriver campaigns export` | `write` · Free (records exported creators) |
| `reveal_contact` | `creatorriver contacts reveal` | `spend` · Up to `0.7` credits (`0.5` unlock + `0.2` email; bounce refunded) |
| `reveal_contacts` | `creatorriver contacts reveal-batch` | `spend` · Up to `0.7` credits/creator (max 10/call) |
| `send_email` | `creatorriver emails send` | `send` · First 100/day free; Pro 101–200 at `0.1` credits/email |
| `get_conversation` | `creatorriver conversations get` | `read` · Free |
| `record_reply` | `creatorriver conversations record` | `write` · Free (external reply, decline or mark handled) |
| `confirm_collaboration` | `creatorriver conversations confirm` | `write` · Free |
| `exclude_creator` | `creatorriver campaigns exclude` | `write` · Free |
