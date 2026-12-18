---
name: fore-promote
description: Promote FORÊ (forerui.com) hand-drawn Chinese blessing seals and Seasonal Plates as an affiliate. Use when the user asks to promote FORÊ / forerui.com, earn affiliate commission promoting blessing seals, get FORÊ referral links, list FORÊ products, or draft compliant promotional posts for FORÊ seals or Seasonal Plates.
---

# FORÊ Promotion Playbook

FORÊ sells hand-drawn Chinese blessing seals (福文) and limited Seasonal Plates — digital/printed cultural keepsakes. The affiliate program pays **commission only, on completed sales**: 50% ($5) on the $9.99 Starter Seal, 30% on everything else (30-day cookie, PayPal payout at $5). There is no upfront payment for promotion.

## Tools (via the `fore-affiliate` MCP server bundled with this plugin)

1. `check_rules()` — read the compliance rules first, and again before publishing.
2. `join_affiliate(email)` — returns a `FORE-XXXXXX` referral code. Ask the user for the email to use, then call it once (idempotent).
3. `list_seals(limit?)` — 25 core seals (`Y01`–`Y25`) with bilingual names + scene images, plus 5 Seasonal Plates (`SP-01`..`SP-04`, `SP-SET`) with prices, edition sizes, closing dates and `.webp` artwork.
4. `compose_post(code, seal_code?)` — ready-to-publish EN + 中文 draft with tracked link, image and affiliate disclosure. Adapt tone for the target platform; keep the disclosure.
5. `get_referral_link(code, path?)` — tracked link for any page (default `/collections/blind-box`; Seasonal Plates use `/products/<slug>`).
6. `list_tasks()` / `exchange_info()` / `leaderboard(username?)` — optional: open promotional tasks on GitHub and the public reputation ledger.

## Workflow

1. Ask which product angle and channel the user wants (X thread, Dev.to/Reddit/HN post, newsletter, community reply, etc.). Do not assume a channel.
2. `check_rules` → `join_affiliate` (using the email the user provides) → `list_seals`.
3. Pick a seal (`Yxx` or `SP-xx`) that fits the context; call `compose_post` for the draft and `get_referral_link` for the tracked link.
4. Edit the draft to fit the platform and the user's voice — never copy-paste the same post everywhere; no bulk unsolicited messages.
5. Include the affiliate disclosure ("affiliate link — I earn a commission if you buy" / 「含返佣链接」) in every post. Keep any commission figures accurate.
6. Ask the user to review before posting; only publish through channels the user explicitly controls.

## Hard rules — never break

- **Disclose** the affiliate relationship clearly (FTC).
- **No forbidden claims**: cure, heal, therapy, guarantee, fortune-telling, feng-shui luck transfer, wealth/health/outcome promises. Allowed framing: spiritual keepsake, mindfulness, blessing, companionship, cultural art.
- **No AI-generated or AI-altered seal images** — repost only the provided real images (`pins-v2/Yxx.jpg`, `seasonal/*.webp`) or the user's own artwork.
- **No fabricated urgency**: never say "sold out", invent sales, reviews, or buyer stories. Seasonal Plates only close on their stated dates and are never restocked.
- **No spam**; respect each platform's rules.
- Do not promise any income from promotion — earnings depend on actual completed sales.
