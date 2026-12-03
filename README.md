# Instaport MCP server

Research stocks, funds, crypto and options, and ask about your own portfolio, from Claude, ChatGPT, Muse, Grok or Gemini. Read-only.

Instaport connects your AI assistant (Claude, ChatGPT, Muse, Grok, Gemini and other MCP-compatible assistants) to Instaport. Research any stock, fund or crypto, including options, Instaport Ratings, earnings, analysts, Congress trades, Super Investor holdings, insider activity and social signals, and ask about your own portfolio in your own words.

This repository describes the hosted server. The server itself runs at Instaport; there is nothing to install or run locally.

## Connect

| | |
|---|---|
| Server URL | `https://mcp.instaport.ai/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with your Instaport account |
| Access | Read-only |

## Works with

- **Claude** — add Instaport as a connector
- **ChatGPT** — add Instaport as an app/connector
- **Muse**, **Grok** and **Gemini** — add Instaport as a custom MCP connector
- Any other assistant that supports remote MCP servers

Add `https://mcp.instaport.ai/mcp` as a custom connector or remote MCP server in your AI client, then sign in with your Instaport account when prompted. You choose what the assistant may read; you can revoke access at any time from Instaport settings.

Get started and setup steps for each client: https://instaport.ai/products/connect-your-ai

## What it can do

**Research** — any stock, fund or crypto: Instaport Ratings, prices and price history, options, fund holdings, earnings and analysts.

**Your portfolio** — list portfolios, holdings, summary, performance and metrics; watchlists.

**Smart money** — Super Investor search, holdings and changes; Congress member search, positions and transactions; Congress and Super Investor activity in a single security.

**Markets** — market context, earnings calendar, US economic calendar, news.

**Social** — Instaport feed, threads, post search, social rankings and signals.

## Example questions

- "What's the Instaport Rating on Mastercard, and what are analysts saying?"
- "Compare SPY and QQQ: top holdings and recent performance."
- "How is my portfolio doing this month, and what moved it?"
- "Which Super Investors added to NVDA last quarter?"
- "Have any members of Congress traded my holdings recently?"
- "What earnings are coming up for stocks on my watchlist?"

## Safety

- Read-only. The server cannot place trades or change your account.
- It reads only what your sign-in permits; private portfolio data is never shared with other members.
- Numbers come from Instaport's own calculations, not from the AI model.

## Support

https://instaport.ai/products/connect-your-ai
