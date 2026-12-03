# Content Radar

**Give your Instagram page. Get what to post.**

A GPT Skill + Muse Skill for small businesses and creators with Instagram + YouTube, no team, no budget. It checks your full page, researches topics across Reddit / Instagram / YouTube, and gives you a 7-day what-to-post plan, a campaign plan, and a one-click reel builder — plus a dashboard, a video, and an image, all in complete English.

![Content Radar cover](assets/cover.png)

## What it does

1. **Full page audit** — bio (exact text), highlights, followers, format mix, cadence, hashtags, captions, repeating topics, gaps. Never invents numbers — if a number is not visible, it says "not visible — verify".
2. **Competitors** — 3 competitors, 10 posts each, with URL + date. Top formats, top topics, 1 gap each.
3. **Topic market research** — Reddit (max 30 threads) + Instagram (views where visible) + YouTube (views + top comments). A topic is POST NEXT only if it appears in 2+ sources.
4. **Language** — checks your past reels + comments to see what language your audience uses, then writes everything in complete English.
5. **Campaigns** — current campaigns, competitor campaigns, next 30 days seasonal calendar, one campaign plan with RUN / SKIP / PAUSE.
6. **7-day plan** — Day 1–7: topic, format, hook, caption idea, best time + STOP list + KEEP list + hashtag pack.
7. **Dashboard** — side-by-side, brand-matched theme, auto-open, proper video player (0:00–0:45), dark mode, Make Storyboard button, images in HTML.
8. **Video** — one 30–45 sec video, Post Next top 3 ideas (10–15 sec each), storyboard + auto-playing player in the dashboard.
9. **Image** — one infographic with everything, auto brand theme.

**No auto-post. No auto-like. No auto-comment. No guessed views.**

## Live test — MiYO Dessert Bar, Bandra West, Mumbai

See `examples/test-run-miyodessertbar.md` for the full worked run.

- Bio: "FREESTYLE DESSERT BAR, Bandra West" — 7,280 followers
- Format mix, last 15 posts: 10 Reels, 4 Carousels, 1 Photo
- Gap found: no Christmas post in its own last 15 posts, even though the shop is decorated
- Post Next top 3: 1. Weigh-and-pay explainer, 2. Best-list carousel, 3. First-sip reactions
- Campaign: RUN — "Christmas at MiYO — Make Your Own Hot Chocolate", 3–25 Dec 2026

## Files in this repo

```
content-radar/
  SKILL.md                    — the Skill (ChatGPT + Muse, same workflow)
  dashboard.html              — lean dashboard template (88 KB, ChatGPT can copy it)
  agents/openai.yaml          — ChatGPT Skill metadata (name, description, icon)
  assets/icon.svg             — logo (SVG)
  assets/logo.png             — logo (PNG)
  assets/cover.png            — cover image (PNG)
  templates/content-plan-template.md
  templates/campaign-template.md
  examples/test-run-miyodessertbar.md
  demo/video-prompt-sora.md   — prompt to generate the 45-sec video in Sora
  demo/storyboard-video-miyo.md
  COPY-PASTE-FOR-CHATGPT.md   — Name + Description + Instructions to paste
  DASHBOARD-PROMPT-FOR-CHATGPT.md
  HOW-TO-ADD-MUSE-SKILL.md   — same Skill in Muse, incl. WhatsApp
  LICENSE                     — MIT
```

**Do NOT upload the 9.3 MB dashboard export** — it has inlined images and ChatGPT cannot copy it. Use `dashboard.html` (lean, 88 KB) in this repo.

## How to use

### ChatGPT Skills (2 min)
1. Open ChatGPT → Skills → Create Skill.
2. Name: `content-radar`
3. Description (247 chars): "Give your Instagram page — it checks everything (bio, highlights, posts, formats, campaigns) plus Reddit/Instagram/YouTube trend research, and tells you what to post next. One click gives a reel idea, caption, things needed, and where your brand can comment."
4. Upload: `SKILL.md`, `dashboard.html`, `templates/content-plan-template.md`, `templates/campaign-template.md`.
5. Paste the instructions from `COPY-PASTE-FOR-CHATGPT.md`, section 4.
6. Click Create. Test with:
   > "Check my Instagram page: https://www.instagram.com/miyodessertbar/ — what should I post this week?"
7. If ChatGPT opens instagram.com directly, paste: "Do NOT open instagram.com — use web search ONLY." (Step 0 in SKILL.md — Instagram redirects AI browsers to login.)

Full steps: `COPY-PASTE-FOR-CHATGPT.md` + `DASHBOARD-PROMPT-FOR-CHATGPT.md`

### Muse (WhatsApp, no install)
Message Muse on WhatsApp with any Instagram link:
> "Check my Instagram page: https://www.instagram.com/miyodessertbar/ — what should I post this week?"
Same Skill, same output. See `HOW-TO-ADD-MUSE-SKILL.md`.

## How to publish this on GitHub (this repo)

See `GITHUB-PUBLISH-GUIDE.md` in the parent folder, or:
1. Create a new repo on github.com (e.g. `content-radar`), Public, no README (this repo has one).
2. Upload the files in this folder (drag-and-drop, or `git push`).
3. Done — share the repo link. Anyone can download the zip and upload the 4 files to ChatGPT Skills.

## Limits (honest)

- Instagram redirects AI browsers to login — the Skill uses web search ONLY, never opens instagram.com. Search snippets are the source.
- Reddit is a corpus leg (max 30 threads), not live API. YouTube is a live leg (quota-capped).
- Instagram sentiment is never used as market sentiment.
- Video generation depends on the account/region — if Sora/video is not available, the Skill gives a storyboard + auto-playing dashboard player instead, and you shoot it on your phone in ~30 min.

## Author

Nishant Singhal — NMIMS MBA (Business Analytics), Building Digital Transformation, Prof. Sumant Devasthali. Built as a BDT Individual Assignment (30 marks, 2–3 min demo video).

License: MIT — free to use, modify, and share.
