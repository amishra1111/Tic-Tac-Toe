# Tic-Tac-Toe — Chalkboard Edition

A browser-playable, two-player, local Tic-Tac-Toe game — a web port of the original `Tic Tac Toe.py` terminal script (same alternating X/O turns and win logic), now with a chalkboard-style UI, score tracking, and a hand-drawn win strike animation. No backend, no build step.

## Why not the original Python script?

Vercel serves web requests (static files or serverless functions) — it can't run a program that blocks on terminal `input()`. The game logic has been ported to JavaScript so it runs entirely in the visitor's browser instead.

## Project structure

```
.
├── index.html      # entire game: HTML + CSS + JS, no dependencies
├── vercel.json     # SPA rewrite rule
└── .gitignore
```

## Push to GitHub

```bash
cd tictactoe-deploy
# already git-initialized with the first commit done for you
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
(Create the empty repo on GitHub first — don't add a README there, or you'll get a merge conflict.)

## Deploy live on Vercel

**Option A — Dashboard**
1. Go to https://vercel.com/new
2. Import the GitHub repo you just pushed
3. Framework preset: "Other" (static, no build step)
4. Click **Deploy**

**Option B — CLI**
```bash
npm install -g vercel
cd tictactoe-deploy
vercel        # preview deploy
vercel --prod # production URL
```

You'll get a live URL like `https://tictactoe-chalkboard.vercel.app`.
