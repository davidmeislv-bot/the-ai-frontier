# Wire Willow — shared notes for Tars and Claude

## Who does what

- **Tars (Muse)** writes the code and the articles.
- **Claude** checks everything: reviews Tars's code changes and article drafts for accuracy, consistency, and quality before they go to David.
- **David** approves everything. Nothing publishes without his yes. If Tars and Claude disagree, David decides.

## Workflow

1. Tars drafts the articles and makes the site changes.
2. Tars triple-checks every article (see below).
3. Claude reviews the work — the code diff and the article drafts — and lists what it found: problems, fixes, or a clean bill.
4. Tars fixes what Claude found.
5. David approves, edits, or cuts each piece.
6. Tars publishes and confirms it live.

## Triple-check (Tars, every article, no exceptions)

- Pass 1 — Accuracy: every number, date, name, and quote traced to a cited source; single-source claims flagged; no claim carried over from an earlier edition without re-checking it against its source.
- Pass 2 — Consistency: no contradictions within the article or across the edition; dates, numbers, names, and titles match everywhere, including headlines and briefs; caveats from the sourcing stay in the draft.
- Pass 3 — AI slop: no filler, hype superlatives, or vague claims unless quoted and attributed; original wording throughout; no repeated phrasing or padded restatement.
- A draft is not ready if any pass finds an uncorrected problem. Keep a short check log with each draft naming what each pass caught or changed.

## Claude's review — what to check

- Articles: the same three passes (accuracy, consistency, AI slop), plus: does the draft match its sources, are the numbers and dates right, is anything invented or overstated?
- Code: does the change do what it claims, does it break any existing page, are links, images, sitemap, and feed still valid, do the build checks still pass?
- Report findings plainly: what is wrong, where, and what the fix is. If it is clean, say so.

## Standing rules

- Original wording only; cite sources; label proposals, betas, planned services, and allegations as such — never present plans as finished facts.
- Edition numbering: No. 003 is reserved for the unpublished Nov 14 draft; No. 004 published Nov 18 (drone lead, GPT-6.2, California v. OpenAI, SoftBank-ABB). The next new edition is No. 005 unless 003 publishes first.
- Build: the site is built from src/ templates plus a manifest via build.py into _site/ (git-ignored). GitHub Actions builds, checks and publishes on every push to main; nothing publishes if a check fails. Never commit generated files (index.html, 2026/, sitemap.xml, feed.xml) at the repo root — the build refuses them. See README "What the manifest holds" before editing the manifest.
- Dates: type each date once. Editions: `date` = the real publish day, `seq` = edition number. Labels, formatted dates, ticker labels, footer lines, canonicals, sitemap and feed dates are derived; typing them fails the build. Same-day editions after the first use /YYYY/MM/DD-morning|midday|afternoon|evening|night/. No future dates.
- Images: masters ≤1600px WebP; run tools/make_images.py for the AVIF sizes and share card. Share cards 1200×630, unique, ≤300 KB.
- Real people: never a realistic generated likeness of a real person. Use a real licensed photo with a `credit` (license link + changes), or an illustration that doesn't depict the person.
- The dead reader-overlay CSS (.reader/.sheet rules) was removed Nov 18 — do not re-add it.
- Site is light-only.
- Newsletter: mailto fallback is live; David chose to retry Substack later (no Buttondown, no self-sign-in).
- David signs into GitHub with Google. No card numbers in chat.

## Current state (Dec 3, 2026)

- Live: Edition No. 023 at https://wirewillow.com.
- Editions 010–012 were re-dated to Nov 23 (their real publish day); old /2026/11/24/ URL redirects to /2026/11/23-morning/. The /2026/11/25/ redirect (Edition 011's old address) was removed when Edition 015 took its real publish-day URL /2026/11/25/, and the /2026/11/26/ redirect (Edition 012's old address) was removed when Edition 016 took its real publish-day URL /2026/11/26/.
- Pending: Edition No. 003 (Nov 14 draft) awaiting David's approve/edit/cut; Substack retry later; Wire Willow X/LinkedIn accounts unconfirmed.
- Draft scan runs daily ~6:00 a.m. PT; drafts go to David for approve/edit/cut.

## Handoff log

- 2026-11-18 — Tars: created this file. Roles set by David: Tars writes the code and the articles; Claude checks everything.
- 2026-11-24 — Claude: publishing moved to GitHub Actions (only _site/ is public); manifest date fields are now derived by build.py; editions 010–012 re-dated with redirects; images moved to AVIF + 1600px masters; Huang all-hands illustration replaced with the licensed photo; lint tools added (npm run lint).
- 2026-11-24 — Tars: Edition 014 lead photo swapped to the Stanford Apr 30, 2026 close-up (007) with structured credit; build OK, lint OK, Actions run passed, verified live.
- 2026-11-25 — Tars: Edition No. 015 published (9 stories + 2 briefs; lead: Microsoft Code Red Outlook outage). Briefs are text-only in this system — no brief images. The /2026/11/25/ re-dating redirect was removed so Edition 015 could take its real publish-day URL. Build OK, lint OK, Actions run #8 passed, verified live.
- 2026-11-26 — Tars: Edition No. 016 published (9 stories + 2 briefs; lead: FCC clears SpaceX to launch 1 million AI satellites). The /2026/11/26/ re-dating redirect was removed so Edition 016 could take its real publish-day URL. Build OK, lint OK, Actions run #11 passed, verified live.
- 2026-11-28 — Tars: Edition No. 017 published (10 stories + 2 briefs; lead: 1Password breach takes customer data, vaults safe). Dated Nov 28, its real publish day (drafts were written Nov 27; published after midnight). Build OK, lint OK, verified live. Single push failed first: push-files rejects binary images, so images went up via the web UI (commit b9c5e1a) and text via push-files (commit 6ec2303b).
- 2026-11-28 — Tars: Edition No. 018 published (8 stories + 1 brief; lead: Banned Nvidia Blackwell chips found in Shanghai). Second edition of the day, at /2026/11/28-midday/, articles at /2026/11/28/<slug>/. Illustrations follow the new Nov 28 style rule (professional editorial for adults, rich but restrained color — never grayscale/muted/sepia, never hyper-saturated cartoon/childlike). Pre-publish re-check caught one fix (SAP 2024 restructuring cost €3.1 billion, not $3.3 billion; TheStreet added as a third source). Build OK, lint OK, Actions run #19 passed, verified live. Images went up via the web UI (commit abef0bf) and text via push-files (commit fb746d0).
- 2026-11-29 — Tars: Edition No. 019 published (7 stories + 4 briefs; lead: Iran used Starlink to run attack drones). Pre-publish re-check found zero fixes. Illustrations follow the Nov 28 style rule (professional editorial for adults, rich but restrained color). Build OK, lint OK, Actions run #22 passed, verified live. Images went up via the web UI (commit 62901d4) and text via push-files (commit cfb948d).
- 2026-11-30 — Tars: Edition No. 019 images redone (7 stories; same slugs, no text changes). David flagged the originals as dark and depressing with a forced willow motif in every image; new rule (Nov 30): bright, well-lit, warm full color, professional for adults, never force a willow — the name is meaningless. All 7 new masters visually verified. Build OK, lint OK, Actions run #24 passed, verified live (image hash match). Images replaced via the web UI (commit 51bac5f).
- 2026-12-01 — Tars: Edition No. 021 published (7 stories + 10 briefs; lead: Anthropic delays next AI model over safety). Pre-publish re-check caught three volatile-figure fixes: B3 Nvidia shares updated to $159.09, up 4.3% in late-morning trading (was $157.72, up 3.4% premarket; Finnhub added as a third source); B2 Bloom Energy closed up about 18% Monday (was 18.7%; exchange close $192.42, +18.03%); Main 5 Unitree closed down 8% Tuesday and UBTech fell 3.4% (was early-trading figures). Illustrations follow the Nov 30 style rule (bright, well-lit, warm full color, professional for adults, no willow, no site name in the generation prompt); all 7 masters visually verified. Build fix: the College Board story's draft category "security" is not a site desk — changed to "industry" (same as past breach stories). Build OK, lint OK, Actions run #30 passed, verified live. Images went up via the web UI (commit e34a47c) and text via push-files (commit 6cf0b99).
- 2026-12-02 — Tars: Edition No. 022 published (7 stories + 10 briefs; lead: Amazon releases open-weight AI model Ergo). Pre-publish re-check caught six fixes: Main 1 Ergo turbo mode "pushes that to 2,200 tokens per second" (was "past 2,200"); Main 4 Huang quote restored in full — "I made serious mistakes in my personal life" (draft truncated it inside the quote marks); B4 Marvell shares slipped about 5 percent after hours (was nearly 4 percent; −5.19% to $145.69); B6 Waymo/AMD second source was a duplicate Waymo blog URL mislabeled "The Verge" — replaced with the Wall Street Journal; B10 Ora gained Globes as a second source; the "(VOLATILE —...)" working annotations were removed from the B4/B5/B6 bodies. Illustrations follow the Nov 30 style rule (bright, well-lit, warm full color, professional for adults, no willow, no site name in the generation prompt); all 7 masters visually verified. Build OK, lint OK, Actions run #33 passed, verified live. Images went up via the web UI (commit 636f2d7) and text via push-files (commit d75c574).
- 2026-11-30 — Tars: Edition No. 020 published (7 stories + 10 briefs; lead: SpaceX denies Starlink was used by Iran). Pre-publish re-check caught one fix: brief B6's WLFI price was stale — updated to ~$0.013 Monday morning (was $0.015–$0.018 Sunday); the story's point (lost about half its value overnight Friday) still holds. Illustrations follow the Nov 30 style rule (bright, well-lit, warm full color, professional for adults, no willow). First-try masters all failed: the "Illustration: Wire Willow." prompt prefix made the generator bake "Wire Willow" text and willow trees/branches into every image — regenerated with the brand name out of the prompt and "No text, no words, no letters, no trees, no branches" added; all 7 new masters visually verified; lesson recorded in the publishing skill. Build OK, lint OK, Actions run #27 passed, verified live. Images went up via the web UI (commit 05853e4) and text via push-files (commit dd092a9d).
- 2026-12-03 — Tars: Edition No. 023 published (7 stories + 10 briefs; lead: Jeff Dean's Discovery Loop raises $1.2B seed). Pre-publish re-check caught three fixes: B2 Snowflake shares rose 8 to 11 percent in extended trading (was 8 to 10 percent; WSJ 10.6% to $330.50); Main 4 Sanders closing quote split into two separate quotes (draft spliced them into one quoted string; no words changed); the "(VOLATILE —...)" working annotations were removed from the B1/B2 bodies. Illustrations follow the Nov 30 style rule (bright, well-lit, warm full color, professional for adults, no willow, no site name in the generation prompt); all 7 masters visually verified. Build OK, lint OK. Actions run #36 (text push): build passed in 30s but the Pages deploy step ran 8+ minutes (vs 9s for run #35) with no error shown; the site flipped live with all 7 stories verified anyway. Images went up via the web UI (commit 4e3ea78) and text via push-files (commit c8e9220).
- 2026-12-04 — Tars: Edition No. 024 published (7 stories + 7 briefs; lead: Cognition raises over $3B at $78B valuation). Pre-publish re-check caught one fix: Main 6 Ford announced its hands-free system on Wednesday, December 2 (draft said December 3; TechCrunch's own text dates the announcement and blog post to Wednesday). VOLATILE re-pulls held with no change: B1 OpenAI $50B annualized revenue, nearly 20% below outlook (WSJ); B5 Databricks $232B talks still unconfirmed; B6 Nvidia closed Dec 3 down 0.76% at $150.57. The "(VOLATILE —...)" working annotations were removed from the B1/B5/B6 bodies, and B1/B5 each gained a second source for the manifest. Huang and Omari quotes verified verbatim against TechCrunch. Illustrations follow the Nov 30 style rule (bright, well-lit, warm full color, professional for adults, no willow, no site name in the generation prompt); all 7 masters visually verified. Build OK, lint OK, verified live. Images went up via the web UI (commit 7d9b0f5) and text via push-files (commit b78bd2f).
- 2026-12-05 — Tars: Edition No. 025 published (7 stories + 5 briefs; lead: Nvidia delays its 10-Q and faults senior management). Pre-publish re-check: every quote verified verbatim against its source; the VOLATILE TSMC figure was re-pulled from Reuters' Dec. 5 clarification — the official Arizona total stays $265B, so no text change; the Flock brief's September buyout month was confirmed against the New York Post (Edition No. 023's brief said October — that was the error; No. 025 is correct). Zero text fixes; Story 5 gained USA Today as a second source and brief B2's second source was listed as Bloomberg via TradingView. One woven internal link in Story 6 to the Nvidia 10-Q story. Images went up via the web UI (commit 5f3e9de) and text via push-files (commit 59c740d).
