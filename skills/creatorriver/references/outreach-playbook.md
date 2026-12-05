# Outreach & Follow-Up Playbook

Use this reference when drafting creator outreach, personalizing variables, sending approved emails via `send_email`, or managing replies and collaborations.

## 1. Pre-Draft Requirements

1. **Reveal email first:** `send_email` requires a revealed email in the target campaign (`reveal_contact` for one creator, or `reveal_contacts` for up to 10). Creators without a revealable email are skipped before charging (`0` credits).
2. **Read the unlocked profile:** once `reveal_contact` (or `unlock_creator`) has unlocked the creator, call `get_creator` so you have the creator's `@handle`, language, audience context, and **exact recent video titles** (`latestContentSamples[].title`). Never write fake praise when real titles are available.
3. **Verify template variables:** `subject` and `body` support `{name}`, `{handle}`, `{platform}`, `{followers}`, and `{country}`. Misspelled placeholders or placeholders whose value is missing for that creator cause `send_email` to fail safely before sending—check the creator's fields or write plain text directly.

## 2. Five-Part Plain-Text Pitch Structure

Creators ignore generic templates and AI-sounding fluff. Write **one tailored email per creator** (never send identical bulk copy):

- **Subject:** short, concrete, and specific to the creator—name the brand and collaboration angle (e.g., `Paid collab: Acme x your minimalist desk setups`). No all-caps, emojis, or clickbait.
- **1. Specific opener (1 sentence):** cite one real recent video title or recurring series from their unlocked `get_creator` profile and why it caught your eye.
- **2. Brand & product (1 sentence):** state who you are and what the product does in plain words.
- **3. Concrete offer (1–2 sentences):** name the proposed deliverable (e.g., one 60–90s YouTube integration, one dedicated TikTok, one X thread) and the compensation structure (fixed fee, gifted product, or affiliate). **Never invent a dollar rate or usage rights**—if the user has not set a rate, ask for the creator's standard rate card.
- **4. Single low-friction ask (1 sentence):** end with one easy reply action (e.g., *"Open to sharing your rate and March availability?"*).
- **Format rules:** 80–150 words, plain text only, in the creator's primary content language, at most one link, zero attachments, signed with the user's real name and company/brand.

## 3. Approval & Sending Discipline

- **Mandatory human approval:** emails go to real people and cannot be unsent. Always show the recipient name, revealed email, `subject`, and `body` for each draft and wait for explicit approval before calling `send_email`.
- **CLI shell safety:** when calling `creatorriver emails send`, write `{ campaignId, creatorId, subject, body }` to a temporary JSON file and pass `--input-file <path>` rather than inline shell strings—double-quoted shell strings expand `$500` into `$00` and break on apostrophes or newlines.
- **Idempotent retries:** `send_email` automatically deduplicates identical `(campaignId, creatorId, subject, body)` sends (or an explicit `idempotencyKey`), so retrying after a network hiccup will not double-send.
- **Daily limits & bounce protection:** the first `100` outreach emails/day are free (`100/day` cap on free and one-time credit-pack accounts; active Pro subscriptions and 1-year prepaid plans allow `101–200/day` at `0.1` credits each). Failed, dropped, or bounced sends automatically refund daily email quota and the `0.2`-credit contact reveal charge.

## 4. Follow-Ups, Replies & Collaboration State

- **Follow up at most once:** wait 4–5 days with no human reply, keep the follow-up to 2–4 polite lines, and **omit `subject`** on `send_email` so Creator River replies inside the existing thread (`Re: <subject>`) and automatically CCs whoever last replied on the creator's behalf (such as a talent manager). Stop immediately if a creator declines or does not answer the single follow-up.
- **Reading threads (`get_conversation`):** returns every message and event oldest-first, current stage, and who the thread is waiting on. Out-of-office or automated responder messages appear as `auto_reply` events and leave the thread waiting on the creator—do not treat an `auto_reply` as human interest.
- **Substantive human replies:** treat any human reply quoting rates, deliverables, exclusivity, or timelines as new commercial evidence. Summarize the creator's terms, check fit against the user's brief, draft a tailored reply, and **get user approval before committing to any rate, deliverable, schedule, or usage right**.
- **Pipeline updates (`0` credits, never emails the creator):**
  - `record_reply`: only for replies received **outside** Creator River (Instagram DM, call, external inbox). Never call `record_reply` for emails already visible in `get_conversation`.
  - `confirm_collaboration`: call only after the creator has clearly agreed to specific terms (`terms`, optional `deliverables`, `price`, `liveWindow`).
  - `exclude_creator`: marks a creator Not Fit for that campaign (and optional `searchId`) so future searches and similar-creator runs skip them.
