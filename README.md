# 🇳🇴 Norway Job Market

Automated pipeline that scrapes **Finn.no** daily and builds a structured dataset of the Norwegian job market. Finn.no has no public API — so this uses Apify to scrape it every day.

📊 [Analysis report](https://your-report-link-here) · 📁 [Public dataset](https://docs.google.com/spreadsheets/d/1ppx-Gx_D9uy8bVu5ubs4sANyMcoQico613uQTIf-J50/edit?gid=1591881195#gid=1591881195) · 📬 mira.mirani.dev@gmail.com

---

## How it works

```
Schedule Trigger → Apify (Finn.no scraper) → HTTP Request (fetch results)
      → JavaScript (clean data) → Google Sheets (save, no duplicates)
      → AI Assessment (LLM summary + skills)
```

1. **Apify** runs the [Finn.no scraper](https://console.apify.com/actors/Vm2okhPfNgiduCVFC/input) daily with keywords: `software developer`
2. Results are fetched via Apify API and cleaned with JavaScript
3. New jobs are saved to Google Sheets — duplicates skipped automatically
4. An LLM (DeepSeek) adds AI summary, matched skills, and missing skills

> Apify's free tier ($5/month) is enough to run this scraper daily.

---

## Setup

1. Import `workflow.json` into n8n
2. Add your **Apify API token** and **Google Sheets** credentials
3. Set your search keyword and Sheet ID in the relevant nodes
4. Activate — it runs daily from that point

---

## Stack

**n8n** · **Apify** · **Google Sheets** · **DeepSeek LLM**

---

MIT License
