# Dashboard Prompt for ChatGPT — paste this AFTER the Skill gives you the text plan

ChatGPT's own dashboard looks plain and generic — it does not look like the Muse dashboard. Use this prompt to force it to copy the template.

## Paste this exact message in the same ChatGPT chat, after the 7-day plan appears:

```
Now make the dashboard. Do NOT design a new dashboard from scratch. Open the uploaded file dashboard.html and copy it EXACTLY — same side-by-side layout, same video player at the top (0:00-0:45, Play/Pause/Restart, segment tabs), same pink/cream/chocolate brand theme, same dark-mode toggle top right, same Make Storyboard button, same fonts, same rounded cards. Only replace the DATA with this run's real data (brand name, bio, follower count, format mix, Post Next top 3, 7-day plan, campaign, hooks, captions). Do NOT change the layout, colours, or structure. Do NOT make a generic Canvas page. Do NOT make a text-only page. Open the dashboard in Canvas immediately, in this same reply, so I can see it without clicking a link. All text in complete English.
```

## If it still makes a plain dashboard, paste this follow-up once:

```
You did not copy dashboard.html. Open dashboard.html again and use it as the template — keep its HTML and CSS as they are, change only the text and numbers inside it to this run's data. Show me the dashboard from that file.
```

## Why this happens
- Muse builds the dashboard from a full HTML file (dashboard.html, 9.3 MB, with video player, dark mode, images, JS). ChatGPT Canvas, left on its own, builds a new simple page and ignores the theme.
- The fix is not a better description — it is telling ChatGPT to COPY the uploaded dashboard.html file, not to design one.
- Always upload the FRESH dashboard.html (exported from the live Muse dashboard, not the 2 Dec copy). The fresh file is in this folder as `gpt-skills/content-radar/dashboard.html`.
