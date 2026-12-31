### Hi there, I'm Adonias Demeke (Kejela)

Second-year Computer Science student at Addis Ababa University, Ethiopia. I build and run live products on Telegram — not demos. My main work is **Kejela Express**, a digital-services business with a 900+ member community, and **KEJELA AI**, an AI assistant powered by the Grok API that answers my customers and users every day.

> **Keywords:** Grok API · xAI · Telegram Bot API · Python · LLM application · streaming · usage tracking · MongoDB · Render · production AI assistant
>
> **Live metrics (Dec 2026):** 900+ community members · 100+ orders processed · 2 live bots (@kejelaAI, @ejellabot) · website/Mini App at kejela.tech · primary AI provider: **Grok API** — free weekly usage keeps running out, which is my main constraint.
>
> **Start here:** [KEJELA AI showcase repo](https://github.com/kejelas/kejela-ai-grok-telegram-bot) · [@ejellabot architecture](https://github.com/kejelas/ejellabot-architecture)

- 🌍 Addis Ababa, Ethiopia
- 💬 Telegram: [@UNSELD](https://t.me/UNSELD)
- 🏪 Business: [@kejelaexperess](https://t.me/kejelaexperess) · [kejela.tech](https://www.kejela.tech)
- 🤖 AI assistant: [@kejelaAI](https://t.me/kejelaAI)
- 🛒 Order bot: [@ejellabot](https://t.me/ejellabot)

---

## 🤖 KEJELA AI — built on the Grok API

KEJELA AI is a live Telegram AI assistant. It answers general questions, and it also knows my business: products, prices, and how ordering works, so customers get correct answers even when I'm in class or asleep. It is instructed never to invent a price and never to quote a live exchange rate it doesn't have.

**How it works**

- **Grok API is the primary brain.** I switched KEJELA AI to Grok because it was faster and more reliable in production than what I used before.
- **Streaming answers** — replies appear token-by-token inside Telegram instead of one long wait.
- **Per-chat custom instructions** — different chats can give the assistant a different name and personality.
- **Normal and Special modes** — a special instruction set unlocked with redeem codes, including limited-answer codes that count down per answer (sell by questions, not tokens).
- **Usage tracking** — I track messages and tokens per mode so I know exactly what my API usage is doing.
- **Fallback chain** — if Grok errors or runs out of credits, the bot falls back to a secondary model instead of going silent. The same Grok-powered AI also answers inside my order bot when a customer types a question instead of tapping a button.

**The problem I'm facing**

I run KEJELA AI on free/limited Grok API usage, and **I keep running out**. My Grok credits ran out within days of going live, and the weekly usage pool is not enough for a public bot that real customers depend on. When credits run out, the fallback model is slower and sometimes overloaded — customers wait, or get no answer at all, and that hurts a real business. As a student in Ethiopia, paying for large API usage every week is the hardest part of keeping this product alive, even though the product itself works and people use it.

That is exactly why I want to build with Grok properly: with stable Ultra/API access I can stop rationing answers, remove the unreliable fallback, and grow KEJELA AI into the main support brain for everything I run.

## 🛒 @ejellabot — the Kejela Express order bot

A full automated store inside Telegram, plus a website and Telegram Mini App at [kejela.tech](https://www.kejela.tech):

- Product catalog with inline menus and **inline mode** — users can search products and tap "Buy here" from any chat.
- Orders for digital subscriptions, TikTok coins, game top-ups, and USDT, with daily updated rates.
- **Payment verification** for Ethiopian payment methods (Telebirr, CBE) using forwarded SMS matching, with manual screenshot review as fallback. Payment approval is always mine.
- Claim-lock fulfilment, order codes, promo and gift codes, post-purchase star ratings with daily/weekly/monthly reports.
- A downloader for social-media links, and the KEJELA AI fallback answering customer questions in the same chat.
- Python backend, MongoDB for orders/users/finance, hosted on Render with health checks and keep-warm pings.

## 💡 Ideas and plans

- **KEJELA AI as a product** — sell Special-mode access by questions, add prompt caching so long instructions cost less, and make usage survive redeploys.
- **Finance audit for Kejela Express** — export and review every transaction, track balances and who owes whom, and audit expenses on a fixed cycle.
- **ፋና (Fana)** — a campus navigator for Addis Ababa University, built with a friend.
- **Instagram not-following-back checker bot** — username-only, honest about what Instagram's API can and cannot show.
- **Tutoring agency** — connect students with tutors, run through Telegram like everything else I build.
- More automation where it's honest: automatic delivery only where it truly works, never claiming "automatic" for manual steps.

## 🔐 Security note

No API keys, tokens, or secrets live in my repositories. Every credential is kept in environment variables / secure storage on the hosting side only, and customer credentials are never stored.

## 🛠 Stack

Python · Telegram Bot API · Grok API (xAI) · MongoDB · Flask · Render · GitLab/GitHub · Vercel

---

**Reach me on Telegram:** [@UNSELD](https://t.me/UNSELD)
