# Creator Vetting & Four-Tier Verdict Guide

Use this reference when evaluating search candidates, comparing creators for a shortlist, or interpreting `get_creator` profiles across YouTube, TikTok, Instagram, and X.

## 1. What Each Stage Exposes (Locked vs. Unlocked Semantics)

Creator River protects external channel links until an account unlocks a creator (`0.5` credits once per creator). Distinguish **locked fields** from **unavailable platform data**:

| Stage | Credit Cost | Visible Evidence | Expected `null` / Hidden Fields |
| :--- | :--- | :--- | :--- |
| **Search / Browse / Similar / Trends** | `0` credits (search allowance) | `creatorId`, display `name`, `platform`, `followers`, view/engagement summary, `hasEmail`, `identityUnlocked`, `emailUnlocked`, `isSaved`, `campaignMemberships`. | `handle`, `profileUrl`, video titles and video URLs are omitted until unlocked. |
| **Locked `get_creator`** | `0` credits | Everything above **plus** engaged audience breakdown (top countries, age, gender), estimated collaboration price, posting cadence, and `latestContentSamples` metrics (`views`, `likes`, `comments`, `shares`, `publishedAt`, `durationSeconds`, `format`, `sponsored`, `brands`). | `handle`, `profileUrl`, and `latestContentSamples[].title` / `url` are `null` (`identityAccess.unlocked === false`). Never report these `null` values as missing data. |
| **Unlocked `get_creator` / `unlock_creator`** | `0.5` credits (first time; `0` thereafter) | Full external identity: `@handle`, `profileUrl`, and `latestContentSamples[].id`, `title`, and `url`. | Any remaining `null` metric means that platform or profile does not expose that dimension. |

## 2. Two-Pass Screening Method

1. **Pass 1 — Coarse Triage (List Level):**
   - Filter on hard constraints (`platforms`, `markets`, `languages`, follower band, `lastPostWithinDays`, `hasRecentViral`).
   - Treat search cards as **candidate hypotheses**, not final recommendations. Check `campaignMemberships`, `identityUnlocked`, and `emailUnlocked` on each row so you do not re-pitch active campaign creators or overestimate unlock cost.
   - Park the top matches in a free list (`create_list` + `add_to_list`) before deeper inspection.
2. **Pass 2 — Evidence Check (`get_creator`, Free):**
   - **Reach floor vs. outliers:** compare **median views** against **average views** across `latestContentSamples`. A high average paired with a low median means one viral outlier carried the average; anchor ROI expectations on the median.
   - **Format separation:** check `latestContentSamples[].format` and `durationSeconds`. Do not mix YouTube Shorts reach with long-form integrations, or Instagram static image posts with Reels views.
   - **Engaged audience fit:** check engaged audience top countries, age, and gender against the user's target market. Creator registration country and audience country often differ (e.g., a UK or Canadian creator with 55% US viewers).
   - **Cadence & sponsorship load:** check `publishedAt` gaps and `sponsored` / `brands` entries. Recent brand integrations prove commercial readiness; back-to-back competing sponsors are a saturation risk.
   - **Null discipline:** if an audience or pricing field is `null` (for example on X or a creator with limited demographic samples), state that the dimension is unavailable rather than calling it `0%` or negative.

## 3. Four-Tier Scoped Verdict Rubric

Lead every recommendation summary with a scoped verdict tied strictly to the evidence checked:

| Verdict | When to Assign | Recommended Next Step |
| :--- | :--- | :--- |
| **Strong match** | Audience market, recent median views, format, and posting cadence all align with the brief with no major red flags. | Ready for `reveal_contact` (or `unlock_creator` visual check) and personalized outreach. |
| **Workable with caveats** | Core topic and audience fit, but one named risk needs attention (e.g., wide view variance, slower cadence, or borderline market share). | Keep in shortlist (`add_to_list`); surface the caveat and let the user decide whether to unlock. |
| **Needs channel check** | Metrics look promising, or demographic breakdown is partial (`null`), so visual content tone or exact recent topics decide fit. | Suggest unlocking (`0.5` credits) to inspect `@handle`, `profileUrl`, and exact recent video titles/URLs before committing outreach. |
| **Pass** | Material mismatch on target market, format, inactivity, or off-brief content. | Skip (or call `exclude_creator` if the user rules them out for the campaign). |

## 4. Presenting a Shortlist

Keep shortlist summaries scannable and decision-oriented:
- Group shared search assumptions once at the top instead of repeating them per creator.
- For each candidate, show: **Name & Platform**, **Followers & Typical Views (median / recent range)**, **Top Engaged Market**, **Verdict + 1-line Evidence**, and **Access State** (e.g., free to inspect vs. already unlocked).
- Retain exact `creatorId` values in your working state (or local JSON file in CLI mode) so the user can approve selections by name or number without handling raw IDs.
