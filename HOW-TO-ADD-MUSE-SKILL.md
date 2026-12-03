# Same Skill with Muse — YES, it works here too

Yes — the SAME Content Radar Skill works in Muse. Muse is NOT Claude — Muse is this assistant, the one you are talking to right now. Claude is a different AI. This Skill was built for Muse, and it works wherever Muse works: web, app, and WhatsApp.

**No install needed for WhatsApp — you already have Muse on WhatsApp (linked). Just message Muse there.**

## Option 1 — WhatsApp (easiest, what you asked for)
1. Open WhatsApp on your phone.
2. Open your chat with Muse (the same Muse as this chat).
3. Send this exact message (paste any Instagram link):
   > "Check my Instagram page: https://www.instagram.com/miyodessertbar/ — what should I post this week?"
4. Muse will reply in WhatsApp with the same run: page audit + 7-day plan + campaign plan + dashboard link + storyboard video plan + auto image. Dashboard opens from the link, dark mode + Make Storyboard button inside it.
5. For any other brand, send its Instagram link the same way. No Skill file to upload, no terminal, no Claude Code.

That is it. The Skill lives in Muse, not in WhatsApp — WhatsApp is just where you talk to Muse.

## What is already built for Muse
- Main Skill file: `bdt-content-radar/SKILL.md` — this is the Muse / Claude version (full audit, competitors, YouTube live, Reddit corpus, Hinglish pack, campaigns, 7-day plan, dashboard + auto video + storyboard + dark mode + language detection)
- GPT version: `gpt-skills/content-radar/SKILL.md` — same Skill, worded for ChatGPT Skills (Canvas, Sora video, search-first public-page method)
- Both have the same Steps 0a–10. Keep them in sync: if you change one, change the other.

## How to add it in Muse (2 min)

### Option 1 — Claude Code (terminal, recommended for BDT demo)
1. Copy the whole folder:
   ```
   cp -r ~/workspace/bdt-content-radar ~/.claude/skills/content-radar/
   ```
   Or, if you only want the Skill file:
   ```
   mkdir -p ~/.claude/skills/content-radar
   cp ~/workspace/bdt-content-radar/SKILL.md ~/.claude/skills/content-radar/SKILL.md
   cp ~/workspace/bdt-content-radar/templates/*.md ~/.claude/skills/content-radar/
   ```
2. Restart Claude Code / open a new session.
3. Test with:
   > "Check my Instagram page: https://www.instagram.com/miyodessertbar/ — what should I post this week?"
   Muse will run the full audit + 7-day plan + dashboard + video storyboard, in Hinglish if the audience is Hinglish (it checks past reels first).

### Option 2 — Claude.ai (web, no terminal)
1. Open claude.ai → New Project (or a new chat).
2. Upload as Project Knowledge: `SKILL.md`, `templates/content-plan-template.md`, `templates/campaign-template.md`, `examples/test-run-miyodessertbar.md`.
3. In the Project instructions, paste one line:
   > "Follow the Content Radar Skill in SKILL.md for every Instagram profile I give you."
4. Test with the MiYO link above.

### Option 3 — Just use this chat (Muse, already working)
You are already using it here — I am Muse, and this chat IS the Skill running. Give me any Instagram link and I will run the same audit, dashboard, storyboard video plan, auto image, and dark-mode dashboard. No install needed for a one-off run.

## Muse vs GPT — what is different?
| | Muse (Claude) | GPT (ChatGPT Skills) |
|---|---|---|
| Skill file | `SKILL.md` (main) | `gpt-skills/content-radar/SKILL.md` |
| Dashboard | Web artifact, opens automatically | Canvas / HTML, opens automatically |
| Video | Storyboard + shoot pack (video generation not available in this region) | Sora / video tool, storyboard as fallback |
| Images | Generates infographic + storyboard photos | Same |
| Language | Checks past reels + comments, then decides Hinglish / English / Hindi | Same |
| Dark mode | Dashboard toggle, top right | Same |

## For your BDT demo
Show BOTH if you want extra marks: "Skill works in Muse AND in ChatGPT — same SKILL.md, same output." Demo the Muse run here (MiYO audit + dashboard), then show the GPT Skill screen with the same MiYO link. One Skill, two platforms.
