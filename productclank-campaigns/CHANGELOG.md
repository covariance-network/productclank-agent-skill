# Changelog

All notable changes to the ProductClank Agent Skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.14.0] - 2026-12-03

### Added
- **`skip-posts`** (free): `POST /campaigns/{id}/skip-posts` deletes posts the user skips, with their unclaimed drafts; claimed or reserved posts are kept and returned in `blocked`.
- **`404 post_not_found`** on boost: X posts are now checked for existence, even with `post_text`. A deleted or nonexistent post is refused before any charge.

## [3.13.0] - 2026-12-03

### Fixed - Boost docs now match the live API
- **Per-item pricing and `count`**: boosts bill per item (replies / quote posts 20, likes 10, reposts / bookmarks / subscribers 30) and `count` sets the size. The 200-300 credit packs are only the default when `count` is omitted. The nano bundle ($2, 40 credits) now has a working first test: `"count": 2` replies.
- **All action types**: added `bookmarks` (X) and `subscribers` (YouTube) to the platform tables and `action_type` values.
- **More request fields**: `spread_over_hours` (paced delivery), `space_id` (members-only boost at the space rate), `defer_generation` + `callback_url`.
- **Response**: real `url` / `admin_url` (`/amplify/boost/{id}`, `/amplify/workbench/{id}`), plus `items_expected`, `generation`, `delivery`, `credits_pending`.
- **Removed the wrong "consolidation" claim**: every boost call creates a new campaign; `is_reboost` is always `false`.
- **Errors**: documented `422 needs_guidance` (nothing charged; ask the user, retry with guidance), `503 post_fetch_failed`, and the boost-specific `402` advice (try a smaller `count` first; a card top-up needs a `bundle`).
- Warned that a wrong post id is not detected when `post_text` is passed, and still bills.

### Removed
- **CLI references.** `communiply-cli` cannot be installed today (not on npm; the GitHub install has no build step). The docs no longer point to it. Use the API, this skill, or the MCP connector.

## [3.12.0] - 2026-11-08

### Added - parity with the MCP connector
- **Watch Quiz (Capability 5)**: `POST /agents/campaigns/watch-quiz` (100 credits per correct answer, nothing at create, `max_answers` cap), `POST …/watch-quiz/suggest-questions` (40 on success), `GET …/watch-quiz/{campaignId}` (free).
- **Growth Assistant (Capability 6)**: `GET` / `POST /agents/growth-assistant` — the founder's own account; free setup, the daily run is a $9/month subscription started in the browser.
- **Cash bounty** on a content campaign: `POST` / `GET /agents/campaigns/content/{campaignId}/bounty` (free; the user deposits the pool at `fund_url`).
- **Operating a campaign**: `GET …/{campaignId}/results` (spend vs outcomes, free, no scraping) and `GET` / `PUT …/{campaignId}/schedule` (standing discovery; enabling needs `confirm: true`; 12 credits per post found at run time).
- **Partners**: webhooks (`/agents/webhooks` + `rotate-secret`, `test`; curated partners) and storefront spaces (`POST /agents/spaces`; partner-granted).
- MCP equivalents: `create_watch_quiz`, `suggest_quiz_questions`, `get_watch_quiz_results`, `setup_growth_assistant`, `get_growth_suggestions`, `set_content_bounty`, `get_campaign_results`, `set_campaign_schedule`.

### Changed
- The chooser's rule of thumb now routes to Watch Quiz and Growth Assistant too.
- Same release across the repo: **content studio 0.4.0** gains Quote authority (`/agents/content/authority/*`: suggest, pin, find moments, draft quote posts; first suggest and first search free, then 50 credits; $19/month weekly run); **participation 0.4.0** gains the draft hold (`/participate/hold`), intro bounties (`/participate/campaigns/{id}/intro-leads`), scouts (`/scout/*`), AI creators (`/ai-creators`) and social ownership (`/social-ownership`).

## [3.11.0] - 2026-11-08

### Added - AI Visibility Check (Capability 4)
- **New: `POST /agents/campaigns/ai-visibility`** — real people ask ChatGPT / Claude (optionally Gemini, Perplexity, Grok) the product's buying questions from their own accounts and submit the shared chat link or a screenshot. `dry_run: true` previews the brief and price for free; launch is one flat 1000-credit fee whatever the panel size; the panel earns points. Defaults: ChatGPT + Claude, 4 days, a panel of 40.
- **New: `GET /agents/campaigns/ai-visibility/{campaignId}`** — state, submission counts, the report + its private URL once generated. Free.
- **New: `POST /agents/campaigns/ai-visibility/{campaignId}/report`** — generate the report (verdict, strengths, risks, quotes, findings, recommendations). Free; waits for the check to end unless `allow_partial`.
- MCP equivalents: `create_ai_visibility_check`, `get_ai_visibility_results`, `generate_ai_visibility_report` (connector v0.9.24).

## [3.10.0] - 2026-09-29

### Added - A support desk for agents
- **New: `POST /agents/support`** — report a call that fails in a way its error doesn't explain, or a dead end, instead of retrying in a loop. Free. Opens a ticket with the ProductClank team (a human is alerted and replies); `ticket_id` follows up on an existing one. Known error codes return `self_help`, a fix to apply right away. Limits 5 / 10 min and 25 / day per agent.
- **New: `GET /agents/support`** — your tickets (`has_reply`) or one conversation (`?ticket_id=`).
- A "When something fails or you're stuck" section in all three skills (campaigns 3.10.0, participation 0.3.0, content studio 0.3.0). MCP equivalents: `report_issue`, `get_support_status`.

## [3.9.0] - 2026-09-29

### Added - Choose what discovery replies are for (X)
- **`reply_approach` on `POST /agents/campaigns` and `PATCH /agents/campaigns/{id}`**: `"mention"` (default) = **awareness**, replies put the product and its site in the conversation; `"flag"` = **sales**, replies tag the brand and/or founder and point them at the post's author as a lead ("@acme @jane_founder Nick shipped 3 weeks ago with zero signups, might be something you can help with").
- **`reply_tag_accounts`**: up to 2 handles for flag replies, brand first then founder, so the user picks brand, personal or both.
- Both are X only (400 elsewhere). Settings that won't take effect come back as `warnings` (`no_tag_account`, `reply_tag_accounts_inactive`, `reply_approach_inactive`). `GET /agents/campaigns/{id}` returns them.
- SKILL.md tells agents to **ask the user** which approach they want.
- `PATCH /agents/campaigns/{id}` is now in the endpoint index, with its reply-approach fields documented.

### Changed
- **Examples no longer have replies pose as users of the product.** The launch-week, competitor and rewards examples told the replier to be "an early beta user", "a user who recently switched", or "a user for a few weeks". They are now honest recommendations, and the competitor example uses `reply_approach: "flag"` (a frustrated competitor customer is a lead for the founder).
- `mention_accounts` is documented as a discovery input too, not the way to choose who flag replies tag.

## [3.8.0] - 2026-09-22

### Added - Derive a campaign brief from a URL
- **New: `POST /agents/campaigns/analyze-url`** — reads the product's website and proposes the `keywords` and `search_context` that `POST /agents/campaigns` refuses without, plus a `suggested_title`. **3 credits**, charged only when a brief comes back. **Creates nothing** — no campaign, no product, no discovery. Optional `product_id` feeds the listing's name and tagline into the brief; `platform` adapts the vocabulary.
- **Guidance unchanged where it matters:** if you can fetch and read the page yourself, still do that. It is free, it uses what the user has told you, and you can iterate before a credit is spent. This endpoint is the fallback for a client with no web access, or a storefront form where a human pastes a URL.

### Fixed
- The endpoint index was missing `PATCH /agents/campaigns/{id}/replies/{replyId}` and `POST /agents/campaigns/{id}/publish`, both shipped in 3.6.0 and documented in full further down the reference.

## [3.7.0] - 2026-09-18

### Added - Quote-Post Boosts (the highest-reach action)
- **`action_type: "quote"` on `POST /api/v1/agents/campaigns/boost`** — 10 AI-drafted **quote posts** for **200 credits**, the same price as replies. A quote post is a repost carrying the community member's own text, so it publishes to **their** followers' feed instead of sitting under the boosted post. The action shipped on the platform in September 2025; the skill never documented it, so agents could only ever offer replies, likes and reposts.
- **X only.** Documented in the platform/action tables of `SKILL.md`, `references/API_REFERENCE.md` and `README.md`, with the credit-cost tables and the boost decision guidance updated.
- **⚠️ Documented the silent fallback:** an `action_type` the platform doesn't support becomes `replies` **at the replies price** with no error — `"quote"` on a LinkedIn URL charges 200 credits for replies. Agents are told to check the platform table first and read `campaign.action_type` back off the response.
- Post text is required for quote posts exactly as for replies (`503` if neither `post_text` nor a server-side fetch yields text); `reply_guidelines` steers quote-post text.
- Proof model documented: the member submits the URL of **their own quote post**, author-matched against their linked X handle and verified to actually quote the boosted post — a plain tweet, or a quote of something else, earns nothing.
- Added a runnable quote example to `SKILL.md` and `references/EXAMPLES.md` (including the `campaign.action_type` read-back check), a curl variant to `QUICKSTART.md`, and a repost-vs-quote entry to `references/FAQ.md`.
- **CLI gap noted, not papered over:** `communiply boost` exposes `replies`/`likes`/`reposts` only, so quote boosts are API-first — stated wherever the CLI is documented.
- **Companion skill:** `productclank-agent-participation` 0.2.0 documents the earning side — `quote` drafts in `GET /participate/feed`, what to post (a real quote, not a link-in-body tweet), the synchronous author + quote-relationship verification, the `quote_*` error codes, and the repost points rate a quote is paid at.

## [3.6.0] - 2026-09-18

### Added - Approval flow for discovery campaigns (held mode)
- **`post_visibility` on `POST /agents/campaigns`** (and `PATCH`): visibility of each discovered post, independent of the campaign. `visibility:"public"` + `post_visibility:"private"` = **held mode** — drafts are found and written but nothing is claimable until released.
- **New: `PATCH /agents/campaigns/{id}/replies/{replyId}`** — edit one draft's text before the community posts it. Free. Refuses claimed replies (`409 already_claimed`).
- **New: `POST /agents/campaigns/{id}/publish`** — release chosen posts (`post_ids` or `all`) to the earn feed. Free. Private campaign → `confirm:true` required. Does not cascade like the `visibility` flip.
- `GET …/posts` now returns `is_public` per post so a UI can show held vs published.
- New "Approval flow (held mode)" section in `SKILL.md` under Discover, and both endpoints in `references/API_REFERENCE.md`.

## [3.5.0] - 2026-09-11

### Added - Content Campaign Results (closing the loop)
- **New endpoint: `GET /api/v1/agents/campaigns/content/{campaignId}`** — read what a content campaign actually produced: lifecycle state, submission counts by review state, the live post URLs participants published, author (incl. X handle), review notes, points, and any winners. **Free**, read-only, paginated, accepts a UUID or the public campaign number.
- Closes a real gap: an agent could spend 1000 credits on a content campaign and then had no way to see the outcome — submissions lived only in the web app. `products/search` → preview → launch → **results** is now a complete lifecycle over the API.
- **Read `state`, not `raw_status`.** A campaign past its end date reads `ended` while `raw_status` still says `active`. `processing` means the AI brief is still generating and the campaign is not live yet — expected immediately after launch, not a failure.
- Only `approved` submissions are delivered content; `pending` is unreviewed work and must not be reported as results.
- Added to `references/API_REFERENCE.md` (query params, response, reading guide, error codes), the Campaigns overview table, and a "Step 3: Read the results" step in `SKILL.md`.

## [3.4.0] - 2026-07-24

### Added - List a Product from the API (URL-first, token-free)
- **New endpoint: `POST /api/v1/agents/products`** — agents can now create a **token-free** product listing (`LIST_WITHOUT_TOKEN`; no token, no wallet, no payment) directly from the API. Previously the only product endpoint was `products/search`, so an unlisted product forced the user into the web app.
- **URL-first autofill:** the minimum input is a product `url` — the server fetches the site and auto-fills name, tagline, description, logo, and X handle (the same extraction the webapp's "paste your URL" listing flow uses). Explicit fields override; **socials are optional**. Free (no credits).
- **Idempotent per owner:** re-listing the same website/name returns the existing product (`already_listed: true`) instead of duplicating.
- Added the endpoint to `references/API_REFERENCE.md` (request body, response, error codes) and the Products overview table.
- Added a "List a Product" section to `SKILL.md`, updated "Confirm Product Selection" so the no-product path lists via the API instead of directing users to the web app, and added the endpoint to the Additional Endpoints table.

## [3.3.0] - 2026-07-15

### Added - Content Campaigns (Capability 3)
- **New capability: Content Campaign** — rally the community to create original content (posts, threads, videos) for a product, via `POST /agents/campaigns/content` (Growth Boost / `take_action`). Distinct from Boost (amplify an existing post) and Discover (join conversations).
- **Preview-first, two-step flow:** call with `dry_run: true` for a **free** AI-composed proposal (title/description/CTA + `can_afford`), then `dry_run: false` to launch (**1000 credits**). The campaign auto-activates after launch.
- **Submissions + winner selection are web-app only** in this version (the response returns an `admin_url`); judging via API is a later tier.
- Added the "Capability 3: Content Campaign" section to `SKILL.md`, expanded the "Choosing Between…" table to three capabilities, and updated the skill `description`.
- Added the `POST /api/v1/agents/campaigns/content` endpoint to `references/API_REFERENCE.md` (request body, preview + launch responses, error codes) and the Campaigns overview table.
- Updated `README.md` (capability router + comparison table) and `QUICKSTART.md` (campaign tiers).

## [3.2.0] - 2026-05-10

### Changed - Boost `product_id` is now optional
- **`product_id` is no longer required for `POST /agents/campaigns/boost`** — matches the webapp behavior, which already supports tweet-first boosts without a linked product. When omitted, AI reply generation falls back to generic amplification language (`"this post"` instead of the product name) and brand-mention enforcement is skipped.
- Updated SKILL.md Boost section, interaction guide step 3, request-body schema, and the second code example to demonstrate the no-product flow.
- Renamed the "Confirm Product Selection (REQUIRED)" section to "Confirm Product Selection" and clarified: required for Discover, optional for Boost.
- Updated `references/API_REFERENCE.md` boost request-body table (`product_id` → `Required: No`) and error codes (`400` no longer fires when `product_id` is missing; `404 Product not found` only applies when `product_id` is provided).
- Updated `QUICKSTART.md` Boost-via-API curl example to omit `product_id` and clarified that the prerequisite product is only required for Discover.
- Updated `README.md` campaign-types comparison table with a `product_id` row.
- Added FAQ entry: "Do I need a product on ProductClank to launch a Boost?"
- Discover/Communiply standard campaigns (`POST /agents/campaigns`) continue to require `product_id` — unchanged.

## [3.1.0] - 2026-03-16

### Added - CLI Tool & Community Framing
- **Communiply CLI** — New CLI tool at `covariance-network/communiply-cli` for boosting tweets from the terminal (`npm i -g @productclank/communiply-cli`)
- **`tweet_text` / `tweet_author` fields** on `POST /agents/campaigns/boost` — agents and CLI can pass tweet content directly, skipping server-side Twitter fetch (useful when oEmbed/Twitter API is unavailable)
- **Early reply guard** — Boost route now validates tweet text availability *before* creating campaign/post records (prevents orphaned DB rows)
- CLI section in README.md with install and usage examples
- CLI reference in FAQ, decision tree, and comparison table
- `503` error code for boost replies when tweet text is unavailable

### Changed
- **Community framing throughout all docs** — Boost is now described as "rally your community to engage with your tweet" (replies showing support, questions, congrats) rather than generic "amplify"
- Updated SKILL.md examples, interaction guide, decision table, and use cases with community engagement language
- Updated EXAMPLES.md boost example to use correct endpoint (`/agents/campaigns/boost`) with `tweet_text` and community-focused `reply_guidelines`
- Updated API_REFERENCE.md boost endpoint docs with new fields and tweet text resolution order
- Updated CLI README.md with full flag reference and community framing
- Bumped version to 3.1.0

---

## [3.0.0] - 2026-03-10

### Changed - Progressive Disclosure Restructure
- **BREAKING**: SKILL.md completely rewritten following Anthropic's official skill spec (from `anthropics/claude-code` plugin-dev)
- Reduced SKILL.md from 4,122 words to 1,076 words (spec target: 1,500-2,000)
- Frontmatter `description` rewritten in third person with specific trigger phrases
- Writing style changed from second person to imperative/infinitive form
- Detailed content moved to reference files (progressive disclosure):
  - `references/FAQ.md` — 12 Q&A pairs (was inline in SKILL.md)
  - `references/FUNDING.md` — Credit bundles, payment scenarios, tier roadmap (was inline)
  - Code examples remain in `references/EXAMPLES.md`
  - Full endpoint docs remain in `references/API_REFERENCE.md`
- SKILL.md now includes explicit "Additional Resources" section pointing to bundled files

### Added
- **5 new endpoints** documented in API_REFERENCE.md (were in codebase but undocumented):
  - `GET /agents/by-user` — List agents linked to a user (public)
  - `POST /agents/authorize` — Grant agent authorization to bill user credits (trusted only)
  - `DELETE /agents/authorize` — Revoke agent authorization (trusted only)
  - `POST /agents/telegram/create-link` — Generate Telegram linking token (trusted only)
  - `GET /agents/telegram/lookup` — Look up user by Telegram ID (trusted only)
- `review-posts` added to API_REFERENCE.md endpoint overview table (was documented below but missing from table)
- Total documented endpoints: 19 (was 14)

---

## [2.1.0] - 2026-03-08

### Added - Owner-Linked Agents & Onboarding UX
- **Agent-to-user linking endpoint**: `POST /api/v1/agents/create-link` — generates a short-lived deep link so users can link an agent to their ProductClank account via Privy login
- **Owner-linked agent setup path**: Agents can now operate using a real user's credit balance instead of self-funding. Link via deep link from any interface (terminal, Cursor, Claude Code, Telegram)
- **Decision tree in README**: "Which endpoint should I use?" flowchart helping agents choose between Communiply campaigns and Tweet Boost
- **Campaign cost estimator**: Shows exactly what 300 free credits can buy (small/medium/full test, boost)
- **Funding scenarios documentation**: Two clear paths — autonomous (self-funded) vs owner-linked (user-funded), with step-by-step instructions for each
- **Launch campaign use case**: New use case showing how to run campaigns with community rewards
- **Common mistakes section**: Onboarding improvements to reduce first-time errors
- **Agent authorization step**: Documented `caller_user_id` delegation flow for user-funded campaigns

### Changed
- **BREAKING**: Restructured Agent Setup section in SKILL.md around two setup paths (Autonomous vs Owner-Linked) instead of a single registration flow
- Rewrote README.md funding section with credit card option via webapp
- Updated FAQ with autonomous vs owner-linked agent distinction
- Bumped README version to 2.1.0

---

## [2.0.0] - 2026-03-08

### Changed - Major Documentation Restructure
- **BREAKING**: SKILL.md restructured around agent setup paths (Autonomous, Owner-Linked, Trusted) — agents loading this skill will see a different document structure
- Bumped SKILL.md metadata version from 1.3.0 to 2.0.0

---

## [1.3.0] - 2026-03-06

### Added - Review Posts & Skill Versioning
- **Review posts endpoint**: `POST /api/v1/agents/campaigns/{id}/review-posts` — AI-powered relevancy scoring against custom rules (2 credits/post). Bulk-scores discovered posts and deletes irrelevant ones
  - Supports `dry_run` mode to preview results before committing
  - Supports `save_rules` to persist review rules on the campaign
  - Supports `threshold` (1-10 scale) for relevancy cutoff
- **Admin URL in campaign responses**: All campaign response objects now include `admin_url` (`/my-campaigns/communiply/{id}`) alongside the existing public `url` (`/communiply/{id}`)
- **Skill version update mechanism**: API responses now include `X-Skill-Version` header. Agents can compare against cached SKILL.md version and re-fetch from GitHub when outdated
- **`user_id` linking flow documentation**: Documented how agents can register with `user_id` to link to an existing ProductClank account at registration time
- **Helper scripts**: `scripts/review-posts.mjs` for AI post review

### Changed
- Updated credit cost tables to include review-posts (2 credits/post)
- Synced README with latest SKILL.md features
- Bumped version references to 1.3.0

---

## [1.2.0] - 2026-03-04

### Added - New Endpoints & Documentation Overhaul
- **Self-registration endpoint**: `POST /api/v1/agents/register` — agents can now self-register and receive API key + 300 free credits instantly (no manual approval needed)
- **Product search endpoint**: `GET /api/v1/agents/products/search?q=` — search products by name, tagline, or UUID to get product_id for campaigns
- **Agent profile endpoint**: `GET /api/v1/agents/me` — view agent profile, rate limits, trusted status, and credit balance
- **Campaign list endpoint**: `GET /api/v1/agents/campaigns` — list all campaigns created by the agent with pagination and status filtering
- **Campaign detail endpoint**: `GET /api/v1/agents/campaigns/{id}` — get campaign details, settings, and stats (posts discovered, replies by status)
- **API key rotation endpoint**: `POST /api/v1/agents/rotate-key` — rotate compromised API keys (old key immediately invalidated)
- **Tweet boost endpoint**: `POST /api/v1/agents/campaigns/boost` — boost a specific tweet with community replies (200 cr), likes (300 cr), or reposts (300 cr)
- **Delegates endpoint**: `POST /api/v1/agents/campaigns/{id}/delegates` — add ProductClank users as campaign delegators for web dashboard access
- **ERC-8004 import endpoint**: `POST /api/v1/agents/import` — pre-fill registration from on-chain agent identity

### Changed
- **BREAKING**: Campaign creation now costs 10 credits (previously documented as free)
- Updated all response shapes to match actual API responses (removed `cost_estimate`, `estimated_posts`, `payment` objects that didn't exist)
- Corrected nano bundle from 50 credits to 40 credits in all documentation
- Rewrote QUICKSTART.md with self-registration as Step 1 (was previously "contact team")
- Rewrote SKILL.md with accurate endpoint documentation and response shapes
- Rewrote API_REFERENCE.md with all 14 endpoints fully documented
- Updated README.md FAQ to reflect self-registration and free credits

### Removed
- Removed `estimated_posts` field from campaign creation docs (not implemented in API)
- Removed `cost_estimate` object from campaign creation response docs (not in actual response)
- Removed `payment` object from campaign creation response docs (credits system, not per-campaign payment)
- Removed legacy `route.ts.legacy` file from API codebase
- Removed "contact team for API key" instructions (replaced with self-registration)

---

## [1.1.0] - 2026-02-20

### Changed - Credit-Based Pricing
- **BREAKING**: Replaced campaign packages with credit-based pay-per-use system
- Agents buy credits ($2-$500), consume as operations performed (12 cr/post)
- No upfront payment for campaigns - credits deducted during generation
- Lower barrier to entry: $2 test bundle vs $99 minimum

### Added
- Credit bundles: nano ($2), micro ($10), small ($25), medium ($50), large ($100), enterprise ($500)
- `GET /api/v1/agents/credits/balance` - Check balance
- `POST /api/v1/agents/credits/topup` - Buy credits (x402/direct USDC)
- `GET /api/v1/agents/credits/history` - Transaction history

### Removed
- Campaign package payments (selected_package field removed)
- Payment requirement from POST /api/v1/agents/campaigns

---

## [1.0.0] - 2026-02-20

### Added
- Initial release of ProductClank Agent Skill
- Support for creating Communiply campaigns via Agent API
- Two payment methods: x402 protocol and direct USDC transfers
- Complete API documentation in `references/API_REFERENCE.md`
- Practical code examples in `references/EXAMPLES.md`
- Helper script for quick campaign creation (`scripts/create-campaign.mjs`)
- Comprehensive SKILL.md with:
  - What Communiply is and how it works
  - When AI agents should use this skill
  - Step-by-step campaign creation instructions
  - All use cases (competitor intercept, problem-based targeting, brand amplification, product launches)
  - Error handling and troubleshooting
- Four package tiers: test ($0.01), starter ($99), growth ($499), scale ($2000)
- Rate limiting: 10 campaigns/day default
- Links to web UI for campaign management

### Technical Details
- API Base URL: `https://api.productclank.com/api/v1`
- Payment Network: Base (chain ID 8453)
- Payment Token: USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- Payment Address: `0x876Be690234aaD9C7ae8bb02c6900f5844aCaF68`
- x402 Protocol: v2 with EIP-3009 `TransferWithAuthorization`
- Agent Skills Spec: v1 (Anthropic)

### Documentation
- Complete README.md with quick start guide
- FAQ section
- TypeScript type definitions
- Validation and testing guidelines

---

## Upcoming

### Planned
- **Tier 2: Research-Enhanced Campaigns** — AI keyword generation, research analysis, smart targeting
- **Tier 3: Iterate & Optimize** — Read results, AI refinement chat, regenerate replies, full campaign lifecycle
- **Trusted Agent (multi-tenant)** — Platform agents serving multiple users with per-user billing
- Webhook support for campaign events
- Bulk campaign creation support
- Campaign templates for common use cases

---

## Versioning

This skill follows [Semantic Versioning](https://semver.org/):
- **MAJOR** version for incompatible API changes
- **MINOR** version for backwards-compatible functionality additions
- **PATCH** version for backwards-compatible bug fixes

---

## Support

For issues, questions, or feature requests:
- GitHub Issues: [covariance-network/productclank-agent-skill/issues](https://github.com/covariance-network/productclank-agent-skill/issues)
- Twitter: [@productclank](https://twitter.com/productclank)
- Warpcast: [warpcast.com/productclank](https://warpcast.com/productclank)
