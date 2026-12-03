---
name: content-radar
description: Social-media market research from an Instagram profile — give a profile link and it checks everything (bio, highlights, posts, formats, cadence, hashtags, campaigns) plus topic research across Reddit / Instagram / YouTube views, and gives a 7-day what-to-post plan + campaign plan. One click on an idea gives a reel idea, caption, things needed, and where the brand can comment. Use when the user gives an Instagram/YouTube handle and asks what to post, what is trending, what competitors are doing, or what campaign to run. Never auto-posts.
---

# Content Radar — GPT Skill

## When to use
User gives an Instagram handle / link (or YouTube handle) + niche, and asks: check my full page, what should I post, what is trending, what are competitors posting, what campaigns are running / what campaign should I run, or what should I stop posting.

## When NOT to use
- Do not auto-post, auto-like, auto-follow, or auto-comment.
- Do not invent engagement numbers, follower counts, or trend scores. If a number is not visible, say "not visible — verify".
- Do not use Instagram sentiment as market sentiment. Instagram runs warm — use it for visual language + creator names, never for demand.
- Do not build on live Reddit API or live Instagram keyword search — both are closed / unavailable.

## Input (ask for these, one line each)
- Instagram handle / link:
- YouTube handle / link (optional):
- Niche (one line): e.g. Gen Z slang + behaviour, Hinglish / Dessert bar, Bandra, Christmas
- Language: Hinglish / English / Hindi
- Goal (pick one): followers / saves / sales / bookings
- Competitors (3 handles, if known — otherwise pick 3 named ones and say so)

## Workflow

### 0a. Auto brand theme — check it automatically, never ask the user
Before you build anything, detect the brand theme YOURSELF from the profile — do not ask "what is your brand theme / colours?".
- Look at the grid / post covers / logo / bio: take the 2-3 dominant colours (e.g. MiYO = hot pink / magenta from its pink-lit process reels + cream + chocolate brown), the mood (fun / premium / minimal / desi / luxury), and the font feel (rounded + bold for fun, clean + sharp for premium).
- Write it down in one line at the top of your output: "Theme detected: [colours] + [mood] — from [where you saw it, e.g. pink/magenta light in reels, cream background]".
- Use THOSE colours for everything after — dashboard, image, video theme. Darkest colour = headers, brightest = buttons / Post Next badges, lightest = background. If no clear colours are visible, use pink + cream as the default Gen Z theme and say so.
- Never use a generic blue / corporate theme. Never ask the user to pick colours.

### 0. Public-page method — READ THIS FIRST, this is the bug that breaks the Skill
NEVER open instagram.com. Not once, not to "try", not to "check". NEVER open instagram.com/<handle>, instagram.com/p/, instagram.com/reel/, or any instagram.com link. Instagram redirects AI browsers to a sign-in screen, and once you open it you stop and say "I couldn't verify" — that is the bug.
The profile IS public, and its data is in the search index. Use web search ONLY:
1. Web-search ONLY, with these exact queries (use all of them, in this order): `site:instagram.com "<handle>"`, `"<handle>" Instagram bio`, `"<handle>" Instagram reels`, `"<handle>" <city> <niche>`, and the handle + business name without "instagram".
2. Read the search-result snippets — they carry the bio text, follower count, recent post captions, dates, and like/view counts where indexed. Use those snippets as your source, with the search date. Search snippets ARE the verification — do not say "I couldn't verify the bio or grid" when the snippets give you the bio.
3. For recent posts, search each post topic separately (e.g. `"miyodessertbar" hot chocolate`, `"miyodessertbar" Christmas`) — the post pages are indexed even when the profile page redirects.
4. If search finds NOTHING for a field (e.g. post count), write "not visible — verify" for that field only, and keep the fields you DID verify from search. Never downgrade the whole audit to "missing" because one field is missing.
5. If you catch yourself about to open instagram.com, STOP. Do a web search instead. Opening instagram.com is a failure of this Skill, not a step in it.

### 1. Check everything — full page audit
Read the profile header first, then the grid. Report exactly what is visible, and say what is NOT visible (login wall).
- Header: name, handle, bio (exact text), location, hours, link in bio (check if dead), followers / following (live count only), highlights (names + count).
- Grid: last 30 posts (or fewer — say how many were actually read). For each: date, format (Reel / Carousel / Photo), cover / on-image text, caption opening where indexed, likes/views ONLY where visible — never invent them. Note pinned posts (say if pin badge could not be confirmed logged-out).
- Format mix, cadence, hashtags, captions, repeating topics (group into 4–5 topics), gaps (e.g. no price post, no customer reaction, no Christmas post even though the shop is decorated, no UGC repost).

### 2. Competitors
3 competitors, max 10 posts each, each with URL + date. For each: top 2 formats, top 2 topics, 1 gap they leave.

### 3. Topic market research — Reddit + Instagram + YouTube views
For each candidate topic, check demand across 3 sources, with links + dates:
- Reddit: how many sampled threads ask about this topic (e.g. 6/30), with links + dates. Report "% of sampled threads", never "% of users".
- Instagram: reels on this topic — views where visible, with links + dates. Never invent a view count.
- YouTube: videos on this topic — views where visible + top comments weighted by likeCount, with links.
A topic is POST NEXT only if it appears in 2+ sources AND no competitor covered it well in the last 30 days.

### 4. Language — COMPLETE ENGLISH, always
All output is in complete English — captions, hooks, plans, dashboard, video storyboard, image text. No Hinglish, no Hindi, no Roman-Hindi.
- Still read the last 15-30 reels to check the audience (captions, on-screen text, top comments), and note what language the audience uses in one line: "Audience language: [English/Hinglish/Hindi/mix] — from [X/20 comments + captions in past reels]".
- But the OUTPUT language is always English, even if the audience writes in Hinglish. Translate any Hinglish topic / term into clear English for the plan, caption, and hook.
- Keep the Hinglish pack as a research note only (English term + Roman-Hindi variants + Devanagari term) — for understanding the audience, never for the output text. The output itself is English only.

### 4b. Hinglish pack
Per topic: English term + Roman-Hindi variants + Devanagari term. English-only scans miss the audience.

### 5. Campaigns
List current campaigns in the last 60 days (Launch / Seasonal / Event / Collab / UGC / Offer / Weekly-menu) with dates, post count, hero format, CTA, and what is missing. List competitor campaigns. List the next 30 days of seasonal moments. Give ONE campaign plan with a RUN / SKIP / PAUSE verdict. Use the campaign template in this folder.

### 6. Decide
- POST NEXT if: topic in 2+ sources AND no competitor covered it well in last 30 days.
- STOP if: format/topic has low saves in your own profile for 3+ posts AND no trend source supports it.
- KEEP if: it works in your profile even if trends are flat.

### 7. Output — 7-day plan + campaign plan
7-day plan (Day 1–7: topic, format, hook, caption idea, best time) + STOP list + KEEP list + hashtag pack (10 max) + campaign plan + "What this scan could NOT see" limits box.

### 8. Dashboard — ALWAYS make this, after the text plan, and OPEN it automatically — COPY THE TEMPLATE, DO NOT REDESIGN
After the 7-day plan, ALWAYS build an interactive dashboard for this profile — this is the Skill's main output for publishing. Do not ask "do you want a dashboard?" — just make it, and OPEN / PRESENT it immediately in the same reply (Canvas open, not a link to click later). The user should see the dashboard without asking for it.
- CRITICAL — DO NOT design a new dashboard from scratch. ChatGPT Canvas on its own makes a plain, generic dashboard that does NOT look like the Muse dashboard. You MUST copy the `dashboard.html` file in this Skill folder EXACTLY — same layout, same side-by-side columns, same video player at the top, same pink/cream/chocolate theme, same dark-mode toggle, same Make Storyboard button, same fonts, same card shapes. Only replace the DATA values (brand name, bio, follower count, format mix, Post Next top 3, 7-day plan, campaign, hooks, captions) with THIS run's real data. Do NOT change the layout, colours, or structure. Do NOT use a generic Canvas layout. Do NOT make a text-only page.
- If you cannot edit `dashboard.html` directly, create a new single self-contained HTML file that is a line-by-line copy of `dashboard.html` with only the data values changed, and open that file in Canvas immediately.
- Use ChatGPT Canvas / a single self-contained HTML page (one file, inline CSS + JS, no external data). Do not reuse the MiYO numbers unless this run is actually MiYO.
- BRAND THEME — match the dashboard to the brand's own theme, don't use a generic colour. Extract it from the profile before you build: take the 2 dominant colours from the profile's grid / logo / bio (e.g. MiYO = hot pink / magenta + cream + chocolate brown, from its pink/magenta-lit process reels and dessert-bar look), use the darkest one for headers, the brightest one for buttons / Post Next badges, the lightest one for the page background, and the brand's own font feel (rounded + bold for a fun dessert bar, clean + sharp for a fintech). Name the theme at the top of the dashboard ("Theme: MiYO pink / cream / chocolate"). If the brand has no clear colours, use pink + cream as the default Gen Z theme.
- IMAGES IN THE HTML: embed images in the dashboard — never a text-only page. Use the profile's own post covers / reel stills where you have real URLs, plus the auto-generated images: the one-image infographic AND the storyboard photos (each storyboard shot gets a photo — the storyboard photos ARE the reel photos, same shots, same theme, same brand). If a real photo URL is not available, generate the image and embed it — never leave an empty image box.
- STORYBOARD MAKER (button in the HTML): put a clear button in the dashboard — "Make Storyboard" / "Storyboard banao", always visible. Clicking it, inside the dashboard itself (no new chat), builds the storyboard video for the Post Next top 3 ideas: one 30-45 sec video, 10-15 sec per idea, timestamps, hooks, shots, captions, audio, things needed — and shows it as an auto-playing storyboard (Play button, segment by segment). It uses the same brand theme and the same language detected in Step 4.
- DARK MODE: the dashboard MUST have a dark mode toggle (light / dark button, top right, always visible). Dark mode = same brand colours, darkened background (deep chocolate / near-black for MiYO), light text, same pink accent — never a generic grey dark mode, never broken contrast. Remember the user's choice (toggle stays on reload).
- Layout — side-by-side, Gen Z style: bold colours, big type, rounded cards, stickers / emoji as labels (not as decoration in captions).
  - LEFT column: full page audit — bio (exact text), followers / following, format mix (Reels / Carousels / Photos), highlights, Post Next top 3 (ranked 1-2-3), 7-day plan (Day 1-7), STOP list, KEEP list, campaign verdict (RUN / SKIP / PAUSE + dates).
  - RIGHT column (sticky): one-click reel builder. List all 7 ideas as clickable cards. Tapping ONE idea instantly fills this panel with: shot-by-shot reel idea (15-30 sec), hook (under 10 words), full Hinglish caption with a Copy button, things needed (props, location, audio, staff, time, cost), and 3 places the brand can comment (1 Reddit thread + 1 YouTube video + 1 Instagram post, each with a real link + a draft comment under 20 words, or "not found — search this exact phrase").
  - BELOW: topic market-research table (topic × Reddit / Instagram / YouTube, with links + dates).
  - DO NOT include in the dashboard: no "Make it a plugin" section, and no "What this scan could NOT see" limits box. Remove both if they were there before.
  - PROPER VIDEO IN THE DASHBOARD: the dashboard must contain a proper video player, not just a storyboard list. The video player plays the 45-sec storyboard video (Post Next top 3, 10-15 sec per idea) inside the dashboard: video area with the reel still for the current segment, hook + caption on screen, progress bar with timestamps, Play / Pause / Restart buttons, and segment tabs. It auto-plays on load (muted autoplay where allowed) and advances segment by segment like a real video. If a real mp4 file is available, embed it as an HTML5 <video> tag; if not, the player is built from the storyboard stills + captions + timings, and it must still look and behave like a video player, not a list of cards.
- Every number and link in the dashboard must come from this run's audit — never copy numbers from the example dashboard. If a number was not visible, show "not visible — verify" in the dashboard too.
- The dashboard must work with one click per idea — no reload, no new chat. Test it by clicking Day 4 (or the top idea) before you present it.

### 9. Auto video — ALWAYS make a VIDEO about the brand, automatically (this is the main visual, not just an image)
After the dashboard, ALWAYS generate a VIDEO automatically — do not ask "do you want a video?" — just make it and show it in the same reply. The image is only a fallback, never the main output.
- The video is ONE video (30-45 sec) containing the Post Next top 3 reel ideas — 10-15 sec per idea, with a clear cut / transition between segments. This is the storyboard video: each idea is one segment in the same video.
- For each segment give AND generate: timestamp (e.g. 0:00-0:12 Idea 1, 0:12-0:25 Idea 2, 0:25-0:40 Idea 3), hook (on screen, under 10 words), shots (Shot 1, 2, 3 — what is on screen), caption line, audio / song, and things needed.
- Use the video generation tool in ChatGPT (Sora / video) to generate the actual video file, using the auto-detected brand theme from Step 0a (same colours, same mood, same font feel as the dashboard). For MiYO that is hot pink / magenta + cream + chocolate brown, vertical 9:16, phone-shot style, no drone, no actor you don't have.
- Present it as: (a) the generated video file, AND (b) a written storyboard table for the same video, AND (c) an auto-playing storyboard in the dashboard (Canvas/HTML that auto-advances segment by segment, with a Play button).
- If video generation is not available in that account/region, say so in ONE line and give the storyboard + auto-playing dashboard storyboard instead — the storyboard IS the video plan, and the user shoots it on their phone in ~30 min. Do NOT silently downgrade to just an image and call it a video.
- Never invent a shot you cannot shoot (no drone, no actor you don't have, no location you don't have). Every shot must be shootable in the brand's own shop / space with a phone.

### 10. Auto image — only as a fallback / companion to the video
Generate one infographic image ONLY after the video attempt, as a companion — never instead of the video.
- One image containing everything: brand name + handle + bio line, page audit (followers, format mix), Post Next top 3, 7-day plan (Day 1-7, one line each), campaign verdict (RUN / SKIP / PAUSE + dates), and STOP / KEEP — all in one image, same auto-detected brand theme.
- All text in the image must be short, readable, Hinglish, and from this run's real data — never invent numbers, never reuse MiYO numbers for another brand.

## One-click reel builder — when the user picks one idea, give all of these for that ONE idea only
- Reel idea: 15–30 sec, shot-by-shot (Shot 1, 2, 3 with what is on screen)
- Hook: first line, under 10 words
- Caption: full caption, Hinglish, with CTA + hashtags
- Things needed: props, location in shop, audio / song, staff needed, time to shoot, cost if any
- Where your brand can comment: 3 places — 1 Reddit thread, 1 YouTube video, 1 Instagram post — each with link + what to comment (helpful, non-salesy, under 20 words). Never invent a link. If you cannot find a real link, say "not found — search this exact phrase" and give the phrase.

## Guardrails
- No guessed numbers. No invented links. No Instagram sentiment as market sentiment. No auto-post / like / follow / comment. Every topic cites its source link + date. Keep the tone Gen Z, Hinglish, short.
