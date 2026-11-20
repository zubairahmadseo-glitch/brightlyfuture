# BrightlyFuture.co.uk — Complete Content Handoff & Operating Manual

**Purpose:** Give this file to any AI assistant so it can take over content work for BrightlyFuture.co.uk with zero prior context. It contains the site rules, the voice, the research process, the technical build pipeline, the content roadmap, and exactly what is done and what remains. Read the whole file before writing anything.

**Last updated:** 20 November 2026
**Owner:** Haroon (writes briefs in Roman Urdu; wants replies in Roman Urdu)

---

## 0. The 10 rules you must never break

1. **BrightlyFuture is an informational blog, NOT an agency.** Never pitch or link a content-marketing *service*. Say "contributor", never "guest post".
2. **UK English always** (optimise, colour, organise, analyse, centre). Audience is global; spelling is UK.
3. **Every claim must be verified against a real source.** No fabricated studies, stats, experience or examples. If it can't be verified, remove it or label it clearly as an illustration.
4. **The "77 → 164 → 970 clicks" figure is NOT BrightlyFuture's. Never use it.** (It still appears in the old skill file `site-info.md` — ignore it there.) See §2 for the only real result you may cite.
5. **No AI wording and no AI voice.** Scan every paragraph against the kill list in §4. Never use a word the article itself tells readers to avoid.
6. **No em dashes (—).** Use commas, colons, full stops or brackets.
7. **FAQs must be unique.** No FAQ answer may repeat anything already answered in the body.
8. **No overlap between articles.** Each article owns its topic; related topics get a link, not a repeat. Keep an ownership map.
9. **Structure follows user intent.** Question-style H2s, and the first sentence under each H2 directly answers that question. No throat-clearing.
10. **Internal link URLs use the post slug only, NOT `/blog/`.** Example: `https://brightlyfuture.co.uk/how-to-write-youtube-titles/`. The permalink has no `/blog/` segment. (Older cluster-1 articles in the repo still use `/blog/`; the user fixes those himself. All NEW work omits `/blog/`.)

---

## 1. Site facts

- **Domain:** brightlyfuture.co.uk
- **Niche:** digital marketing + tech — AI writing, SEO, content marketing, blogging, and now social media marketing.
- **Model:** hub-and-spoke clusters. A pillar page links to all its spoke articles; each spoke links back to the pillar and laterally to siblings where it helps the reader.
- **Delivery format:** a Word `.docx` per article (built from the Markdown), plus 3 WebP images, committed to git and sent to the user.
- **Tools on the site** (link naturally, one per article max, only where it helps): AI Caption Generator, Hashtag Generator, Instagram Bio Generator, Headline Analyzer, Readability Checker, AI Blog Generator, plus others. Only link a tool page that actually exists and returns HTTP 200.

---

## 2. Experience & proof you may cite (E-E-A-T)

The ONLY first-hand result you may reference is a **separate health/fitness site**, written with Claude drafts plus the owner's own research and editing:

- **5,690 clicks, 1.14M impressions, average position 7.7, over 6 months (29 Mar – 28 Sep 2026).**

Rules for using it:
- Frame it as "what we've seen running AI-assisted content on another site," not as BrightlyFuture's own traffic.
- Never inflate it, never attach fake numbers, never reuse the 77→970 figure.
- When you have no first-hand data for a topic (e.g. YouTube), do NOT invent experience. Use your own gathered data instead (see §5, the "own data" tactic) and label it honestly.

---

## 3. Voice & tone

- Write like a practitioner explaining to a smart colleague: conversational but authoritative.
- First person when sharing data or tests ("When I pulled the top 60 titles…"). Take positions ("Edit manually. Every time.") instead of hedging.
- Vary sentence rhythm: mix a 5-word punch with a longer explanation. AI writing is monotone; human writing has burstiness.
- Short paragraphs (2–4 sentences). Active voice dominant (passive under ~10%).
- Grade 7–9 reading level. Explain any jargon on first use.
- Specific beats generic: real numbers, dates, named tools, named sources.
- Never write "as an expert" or "I am an expert." Show expertise through depth and data.

---

## 4. AI word kill list (delete or rewrite on sight)

**Delete:** delve, tapestry, landscape (as metaphor), utilize, "it's important to note", "in today's digital age", "at its core", game-changer, transformative, pivotal, plethora, myriad, realm, navigate, robust, empower, paradigm, unleash, harness, foster, comprehensive, overarching, streamline, elevate, seamless, cutting-edge, multifaceted, intricate, nuanced (as filler), underpinning, spearhead, bolster, synergy.

**Replace with something specific:** leverage → use/apply/test; crucial/critical → say why it matters; enhance → say what improves and how; facilitate → say what enables what; innovative → name what's new; optimal → say what gets better and by how much.

**Transition kill list:** moreover, furthermore, additionally, in conclusion, "it is worth noting", "as we have seen", "needless to say", "having said that".

**Opener kill list:** "In today's…", "In the ever-evolving…", "When it comes to…", "In the world of…", "As we all know…".

**Formulaic kill list:** "Here's what…", "Here's how…", "Here's the thing…", "The practical takeaway:", "Let's dive in", "Let's explore".

**Self-contradiction rule:** if the article tells readers to avoid a word, that word must not appear in the article's own prose.

**Also:** no em dashes anywhere.

---

## 5. The content process (follow in order for every article)

### Phase 1 — Research
1. **Competitor research (minimum 10).** Search the primary keyword. For each top result note: title, URL, word count, H2 structure, unique angles, data cited, and gaps. Fetch the full page where possible (many return 403 — then use `site:` searches or cross-reference). Read competitors in full, don't skim; the user insists on "fetch, verify, don't assume."
2. **Keyword research.** Identify the primary keyword, 5–8 secondary/LSI/NLP terms, and classify intent (informational / commercial / transactional / navigational). Pull People Also Ask questions. When the user supplies an Ahrefs/Google export (CSV), read it and fold in any new terms and query clusters, with evidence of where each keyword appears.
3. **Entities (for GEO).** List the specific tools, brands, organisations, studies and concepts to mention by name so AI engines can cite the page.
4. **User intent in one sentence.** "The reader's problem is ___ and they need ___." This sentence drives every structural choice.
5. **Gaps.** What do all 10 competitors miss? What original angle or data can we own? These become the competitive advantage.
6. **Verify every fact against a primary source** (the platform's own help pages first, then reputable reporting). Record what's verified, what's only secondary, and what couldn't be verified (and is therefore excluded or flagged).
7. **Save the research** as `blog-content/reports/{slug}-research.md`, commit, and show the user the keyword list, entities, gaps and a proposed structure for approval BEFORE writing.

**Own-data tactic (big differentiator):** where competitors only say "studies show", gather your own small dataset and present it honestly with a caveat. Example already used: pulled the top 10 YouTube search results for 6 business queries (60 titles) and analysed length, keyword position, brackets, etc. Label it as one sample, one day, one country — "shows what ranks, not why."

### Phase 2 — Structure (get it approved first)
```
H1: primary keyword + year if evergreen
Quick Answer box: 45–50 words, entity-rich, answers the query in sentence 1, 1–2 data points (AEO/GEO)
Intro: hook + what the reader gets. NO generic opener.
H2 (a user question) → first sentence answers it → evidence/examples → H3s if needed
… each H2 one topic, new information only …
H2 Frequently Asked Questions → 5–6 H3 questions whose answers are NOT in the body
Closing: a short action step
```
Confirm the structure is user-intent-first, covers all keyword clusters, all entities, and the competitor gaps, before writing.

### Phase 3 — Writing
- Apply §3 and §4. Primary keyword in H1, first paragraph, 2–3 H2s, meta description and Quick Answer.
- Secondary keywords distributed naturally. Mention entities by name (GEO).
- Include at least one before/after or illustration per article, labelled as illustration if not real.
- Every section earns its place; cut anything that doesn't help the searcher. Quality over word count — stop when the topic is covered (typical finished length 1,400–2,700 words depending on topic).

### Phase 4 — Links
- **External:** minimum 3, to original sources (platform help pages, real reporting), each verified to return 200 and to actually say what you claim. All clickable in the docx.
- **Internal:** link published siblings and the pillar naturally, slug-only URLs (no `/blog/`), one tool link max. Never force a link.

### Phase 5 — Images (3 per article)
See §6 for the exact pipeline. Featured image is **dark** (gradient `#1a1a2e → #3b1a78`, white title, a short tag chip, 2–3 stat cards). Body images use the light scheme. 1200×800, WebP q82, "BrightlyFuture.co.uk" watermark bottom-right.

### Phase 6 — Delivery
- Build the `.docx` (meta block at top, clickable links, images placed). Send `.docx` + the 3 images via the file-send tool. Commit and push to the branch. Give the user: 3 title-tag + 3 meta-description options, the keyword list, entities, verification notes, screenshot placeholders (if any), and anything from his brief you couldn't do.

### Phase 7 — Expert audit (run on EVERY article before "done")
Check, don't assume: citation verification (open each URL), factual data verification, AI-wording & voice scan, FAQ-redundancy check, phrase-repetition audit (no non-primary phrase more than ~3×), competitor-gap check, readability pass. Then answer honestly: no AI wording? no AI tone? no irrelevant info? citations accurate? no needless repetition? genuinely useful? FAQs unique? Quick Answer 45–50 words? Fix any "no" before delivering. The user re-asks this audit after nearly every article — run it proactively.

**Screenshots:** when a step genuinely needs a real product screenshot (e.g. a YouTube Studio panel), leave a clearly marked `[SCREENSHOT PLACEHOLDER: …]` in the article and tell the user which screenshot to add. He adds them manually.

---

## 6. Technical build pipeline

Scratchpad holds reusable helper scripts (`buildv.js` is the docx builder template; `g.py` greps page text; `ex.py` extracts docx text; `h3.py` prints competitor headings + word count). Working directory: `/home/user/brightlyfuture`.

### Images
- `puppeteer-core` + Chromium at `/opt/pw-browsers/chromium-1194/chrome-linux/chrome` render an inline-CSS HTML template to PNG; then `cwebp -q 82 in.png -o out.webp`.
- Palette: Purple `#7C3AED`, Lavender `#F0ECFF`, Dark `#1A1A2E`, white cards. Featured image dark; body images light.
- Output: `blog-content/images/{slug}/01-{slug}-featured.webp`, `02-…`, `03-…`. The `[IMG filename | alt text]` marker in the Markdown is where the docx builder inserts each image (it reads the matching PNG from scratchpad).

### Word doc
- Built with the `docx` npm package. Copy the builder, change the input Markdown path, the output `.docx` name, and the meta block text.
- **Meta block** (small italic grey, top of doc): `BLOG POST | Category | URL: /{slug}/ | Title Tag | Meta Description | Focus Keyword | Secondary | Schema: Article, HowTo/FAQ`.
- **Quote gotcha:** JS strings use straight quotes only; escape apostrophes. Curly quotes cause SyntaxErrors. When the meta text contains `#`, edit with a Python replace, not `sed` (sed breaks on `#`).
- Verify links after building: unzip the docx and count `Target="http…"` in `word/_rels/document.xml.rels`.

### Proxy / fetch notes
- Outbound HTTPS goes through a proxy. Some sites 403 the fetch (ftc.gov, Scribbr, QuillBot, Backlinko, Search Engine Land often block). YouTube rate-limits scraping (429) — don't rely on bulk-scraping video tags.
- Never disable TLS or unset the proxy.

### Git
- Stage specific files (not `git add .`). Clear commit messages. Push with retry/backoff (push occasionally fails with "fatal error in commit_refs" — retry 2s/4s/8s).
- **Branch:** `claude/charming-goldberg-0hmc7x`. Never push elsewhere without permission. Do NOT open a PR unless asked.
- Commit message footer currently requested by the session (confirm the exact model line with the user, it changes):
  ```
  Co-Authored-By: Claude <noreply@anthropic.com>
  Claude-Session: <the active session URL>
  ```

---

## 7. The content roadmap

### Cluster 1 — AI content writing (hub: AI Content Writing Guide) — DONE
Pillar + these spokes are written: how-to-write-blog-post-using-ai, best-ai-blog-writing-tools, ai-blog-writer-vs-human-writer, how-to-humanize-ai-content, blog-post-word-count, how-to-improve-blog-readability-score, how-to-write-blog-headlines, ai-paraphrasing-vs-rewriting, can-google-detect-ai-content, ai-content-writing-for-small-business.
- **Cluster-1 cleanup still owed:** (a) remove the "77 → 970" line from the pillar `ai-content-writing-guide.md`; (b) re-audit "Best AI Blog Writing Tools". Older cluster-1 internal links still use `/blog/` — user handles those.

### Cluster 2 — Social media marketing (1 pillar + 10 articles)
Plan file: `blog-content/reports/cluster-2-social-media-plan.md`. Status:

| # | Article | Primary keyword | Status |
|---|---|---|---|
| 1 | Social Media Marketing Guide 2026 (PILLAR) | social media marketing guide for beginners | ✅ Done |
| 2 | How to Write Instagram Captions for Business | how to write instagram captions for business | ✅ Done |
| 3 | Instagram Hashtag Strategy for Business (5-tag) | instagram hashtag strategy for business | ✅ Done |
| 4 | Instagram Bio Ideas for Business | instagram bio ideas for business | ✅ Done |
| 5 | Social Media Character Limits 2026 | social media character limits | ✅ Done |
| 6 | How to Write YouTube Titles That Get More Views | how to write youtube titles | ✅ Done |
| 7 | YouTube Tags: What Still Matters | youtube tags | ✅ Done |
| 8 | LinkedIn Post Ideas for Business (Templates) | linkedin post ideas for business | ⏳ NEXT |
| 9 | TikTok Hashtag Strategy | tiktok hashtag strategy | ⏳ To do |
| 10 | Social Media Content Calendar (Free Template) | social media content calendar template | ⏳ To do |
| 11 | AI Tools for Social Media Marketing | ai tools for social media marketing | ⏳ To do |

**Cluster-2 overlap guards (already agreed):**
- Hashtags: #3 owns Instagram's 5-tag rule; #9 owns TikTok search/FYP. No repeated "what is a hashtag" section.
- Captions (#2) owns caption writing; character limits (#5) only lists numbers and links out; bio (#4) owns bio.
- YouTube titles (#6) owns title writing; YouTube tags (#7) owns tags and says tags are minor; link between them, don't repeat.
- AI tools (#11) covers scheduling/captions/visuals/analytics tools only, not blog writers (that's cluster 1).
- Content calendar (#10): the pillar mentions planning in one paragraph and links to #10.
- Every article links the pillar + one relevant tool; pillar links all 10.

**When cluster 2 is finished:** add the live published links into the pillar.

---

## 8. Keyword ownership map

Keep `blog-content/reports/keyword-ownership-map.md` updated so two articles never target the same query. Before writing, check it; after publishing, record which keywords the new article now owns.

---

## 9. How the user works with you (important for a smooth handoff)

- He writes briefs in **Roman Urdu**; reply in Roman Urdu. Keep answers concrete.
- He will often paste an **Ahrefs or Google keyword CSV** mid-task — read it, extract new terms/clusters, fold them into the research and the structure, and tell him which keywords you used and that you verified them.
- He asks, almost every article, for a **deep audit** ("competitors se comparison, koi info miss to nahi, citations verified, FAQs unique, no AI wording/voice…"). Run the Phase 7 audit proactively and report it point by point.
- He wants the **structure approved before writing**, and wants it genuinely user-intent-first.
- He wants **downloadable files every time**: the `.docx` AND the images, not just a mention.
- He corrects scope when needed (e.g. "sirf 10 sub-topics finalised the"). Trust the plan files over memory.

---

## 10. Quick-start checklist for the next article (currently #8 LinkedIn)

1. Read this file, `cluster-2-social-media-plan.md`, and `keyword-ownership-map.md`.
2. Research `linkedin post ideas for business`: 10+ competitors, keywords (short/mid/long-tail + PAA + entities), verify LinkedIn's own help/newsroom facts, find gaps. Save the research report, commit, and present keywords + entities + gaps + a user-intent structure for approval.
3. On approval: write (UK English, no AI words, no em dashes, question H2s answered in sentence 1, unique FAQs), slug-only internal links, 3+ verified external links.
4. Build 3 images (dark featured) + the docx with meta block.
5. Run the Phase 7 audit; fix anything.
6. Commit + push to `claude/charming-goldberg-0hmc7x`; send the docx + images; give 3 title/meta options and the audit summary in Roman Urdu.
```
```
