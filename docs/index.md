# TikExporter Technical Reference

[TikExporter](https://tikexporter.com/) is a login-free public TikTok viewer and structured public comment export toolkit designed for researchers, social analysts, and creators.

## Core Capabilities

- **Public Viewing Without an Account**: Inspect public profiles, videos, nested comment replies, 24-hour Stories, LIVE streams, HD avatars, and public reposts with original author attribution—all in the browser without installing the TikTok app.
- **Native Three-Format Comment Export**: Export public TikTok comments and replies cleanly as:
  1. **Native Excel (`.xlsx`)** with 19-digit `comment_id`, `parent_id`, and `user_id` cells explicitly locked to text format (`@`) so Microsoft Excel never converts identifiers into scientific notation (`7.44E+18`) or rounds the final four digits.
  2. **UTF-8 BOM CSV (`.csv`)** for Google Sheets, pandas, R, and international Unicode/emoji fidelity.
  3. **Structured JSON (`.json`)** for nested thread analysis and NLP/LLM pipelines.

## Verified Real-World Sample Exports (`@nasa`)

Before running an export, inspect the real 50-comment public sample extracted from an official `@nasa` video:

- [Native Excel workbook (`sample-comments.xlsx`)](https://tikexporter.com/sample-comments.xlsx)
- [UTF-8 BOM CSV (`sample-comments.csv`)](https://tikexporter.com/sample-comments.csv)
- [Structured JSON (`sample-comments.json`)](https://tikexporter.com/sample-comments.json)
- [How TikExporter Works & Verification Methodology](https://tikexporter.com/how-it-works)

## Free Tier & Pricing Model

- **Free public viewing**: Unlimited public profile, video, comment, Story, LIVE, and repost viewing with zero login.
- **Free comment exports**: 50 comments per video and up to 200 comments per month at no cost via the [TikTok Comment Exporter](https://tikexporter.com/tiktok-comment-exporter).
- **Large exports**: Optional one-time credit packs with no recurring subscriptions.

## Quick Tool Index

| Tool | Purpose | Link |
|---|---|---|
| Comment Exporter | Export public comments & replies to CSV / native XLSX / JSON | [TikTok Comment Exporter](https://tikexporter.com/tiktok-comment-exporter) |
| Comment Viewer | Read nested public comment threads without login | [TikTok Comment Viewer](https://tikexporter.com/tiktok-comment-viewer) |
| Repost Viewer | View public repost tabs & original video creators | [TikTok Repost Viewer](https://tikexporter.com/tiktok-repost-viewer) |
| Story Viewer | View public 24-hour Stories anonymously | [TikTok Story Viewer](https://tikexporter.com/tiktok-story-viewer) |
| Browser Playback | Watch public TikTok videos without installing the app | [Watch TikTok Without App](https://tikexporter.com/watch-tiktok-without-app) |

*Support contact: `support@tikexporter.com`*
