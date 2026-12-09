# 📈 AI Trader Wiki

> This page is generated from `README.md and docs` in the repository. Edit it there, not here.

Paper-trading and multi-asset AI analyzer built with Next.js and Gemini, with GitHub Actions automations.

## 🗺️ Pages

### 📘 Guides
- 🚀 [[Step-by-Step: From Zero to Running GitHub Automation|Step-by-Step-From-Zero-to-Running-GitHub-Automation]]
- 💰 [[GitHub Actions: Cost and Feedback FAQ|GitHub-Actions-Cost-and-Feedback-FAQ]]
- 🎮 [[How to Use the AI Trader App|How-to-Use-the-AI-Trader-App]]

### 🏗️ App prompts
- 📈 [[Prompt #1: Create the Paper Trader AI App|Prompt-1-Create-the-Paper-Trader-AI-App]]

### ⚙️ Automation prompts
- 🛡️ [[Automation Prompt #1: Code Quality & Security Automation|Automation-Prompt-1-Code-Quality-Security-Automation]]
- 🤖 [[Automation Prompt #2: AI Pull Request Reviewer|Automation-Prompt-2-AI-Pull-Request-Reviewer]]
- 🧪 [[Automation Prompt #3: E2E UI & API Testing with Playwright|Automation-Prompt-3-E2E-UI-API-Testing-with-Playwright]]
- 📄 [[Automation Prompt #4: Wiki Sync|Automation-Prompt-4-Wiki-Sync]]
- 📄 [[Automation Prompt #5: Dependabot and Branch Ruleset|Automation-Prompt-5-Dependabot-and-Branch-Ruleset]]

---

# Paper Trader AI

Simulated multi-asset analyzer built with Next.js (App Router) and Gemini. No real trades.

## Run locally

1. `npm install`
2. Copy `.env.example` to `.env.local` and set `GEMINI_API_KEY` (get one at https://aistudio.google.com/apikey).
3. `npm run dev`, then open http://localhost:3000.

## Deploy to Vercel

1. Push this repo to GitHub.
2. Import it at https://vercel.com/new.
3. Add `GEMINI_API_KEY` under Project Settings > Environment Variables.
4. Deploy.

## Notes

- Crypto, gold and silver proxies come from CoinGecko. The S&P 500 uses Yahoo Finance through the server route `/api/quote` (Yahoo blocks direct browser calls with CORS) and shows N/A if unavailable.
- Educational simulation only, not financial advice.
