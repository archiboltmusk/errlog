# ErrLog — Fast SM-2 Mistake Revision

A zero-build, single-file static web app for rapid post-review mistake revision using SM-2 spaced repetition.

## Features
- **Keyboard-first SM-2 revision:** `Space` to reveal trigger & trap, `1–4` to rate (`Again` / `Hard` / `Good` / `Easy`), `E` to edit, `S` to shuffle.
- **Quick-Add Capture:** Log the concept cue, one-line trigger, trap/confuser, subject (19 NEET-PG subjects), topic, and optional source reference.
- **Bulk CSV / TSV Import:** Paste rows from Google Sheets / Excel or upload a `.csv`/`.tsv` file with header auto-detection and preview.
- **JSON Backup & Restore:** Export/import full decks including SM-2 intervals (merge or replace).
- **Searchable Library & Chart:** Filter by subject, mistake type, or keyword, with a live breakdown chart.
- **Privacy:** All cards stay locally in your browser (`localStorage`). Zero backend required.

## Deployment
- **GitHub Pages (public repo):** Settings → Pages → Deploy from branch `main` / `/ (root)`.
- **Private hosting:** Connect this repo to Vercel, Netlify, or Cloudflare Pages as a static site (no build command).
