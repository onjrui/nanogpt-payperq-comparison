# NanoGPT alternative: is PayPerQ worth it? Monero, minimum top-ups, refunds and DeepSeek pricing compared

If you want a NanoGPT alternative because of Monero, no signup and very small top-ups, PayPerQ is the closest match on the market right now. It's a pay-per-query chat and API service that takes Bitcoin, Lightning, Litecoin and Monero, starts at **$0.10 over Lightning**, needs no account, and runs chats in encrypted hardware (TEE). The trade-offs are equally concrete: deposited credit cannot be withdrawn, and its API prices carry a documented +5.5% markup over upstream.

> **Quick verdict:** Pick PayPerQ if you want to pay in Monero or Lightning sats, refuse to create an account, and prefer topping up $0.10 at a time instead of committing to a subscription. Skip it if a written refund rule or the largest possible model catalog matters more to you. 👉 [Open PayPerQ and start with a $0.10 Lightning top-up](https://ppq.ai/invite/febae3ed)

## How the crypto AI services actually compare

These are the services that sell model access for crypto and don't require a card. NanoGPT, OpenRouter and LLMwithCrypto were last checked on 13 November 2026; the others on 23 October 2026, based on a survey by LLMwithCrypto. PayPerQ's own pricing page was re-checked on 13 December 2026.

| Service | Crypto accepted | Minimum top-up | Account needed | Unused crypto refunded? |
| --- | --- | --- | --- | --- |
| NanoGPT | 29 options incl. Monero, Nano, BTC, USDT, USDC | $0.10 (crypto), $1 (card) | Not needed | Not addressed in policy |
| PayPerQ | BTC, Lightning, LTC, Monero | $0.10 (Lightning), $5 (Monero) | Not needed | Non-withdrawable |
| LLMwithCrypto | BTC, USDT, USDC, ETH, SOL, LTC | $25 | Account number, email optional | Written rule: 72h window under 20% spent; top-up surplus back within 30 days |
| OpenRouter | USDC only | $5 | Required | Never; credit refundable only within 24h of purchase |
| Venice | USDC on Base or Solana | $5 | Wallet or account | No refund for partly used credits |
| SilentAPI | Monero direct, plus anonymized crypto via NowPayments | Not stated | Username only | Not documented |

The key split in this table: PayPerQ and NanoGPT are the only ones that pair Monero with a $0.10 entry point. LLMwithCrypto is the only one with a refund rule written in numbers, but it wants a $25 minimum and carries no Monero. OpenRouter and Venice keep Claude and GPT at list price in USDC only, with the weakest refund terms of the group.

## Why people are leaving NanoGPT

Three specific complaints recur, and they're the ones worth checking against any replacement:

1. **The refund policy sets no deadline and never mentions crypto deposits.** If something goes wrong, there's no written window you can point to.
2. **A browser-only balance has no recovery path.** Without an account, your balance is tied to the browser session. Clear it and the money is gone.
3. **The terms allow deleting accounts unused for a year.** A dormant prepaid balance can simply disappear.

There's also a privacy incident from November 2026: NanoGPT disclosed that multiple upstream providers had exposed prompts and outputs for periods ranging from weeks to months, and took the affected routes offline. If that's what pushed you here, note that any router-style service shares this risk class, because someone upstream sees your traffic unless the route is end-to-end encrypted or zero-retention.

## What NanoGPT still does better

Honesty first: on raw catalog and price floor, NanoGPT is still ahead in several ways, and PayPerQ is not the answer for everyone.

- **DeepSeek V4 Pro at $0.66 input / $2.50 output per million tokens** (as listed on 13 November 2026) was the lowest input rate among the services surveyed. LLMwithCrypto charged $1.254/$3.762, OpenRouter's default listing was $1.32/$3.96, Venice $1.65/$3.301.
- **29 supported coins**, including Nano and stablecoins, against PayPerQ's four payment methods.
- **About 1,000 models, closed ones included**, where PayPerQ lists hundreds. If your workflow depends on one specific Claude, Gemini or Grok endpoint, check it exists before you deposit anywhere.
- **An optional $12/month PRO plan** (with a weekly input cap since February 2026) and card payments from $1, which PayPerQ has no equivalent for.

If none of your three pain points applies and you were only browsing alternatives out of curiosity, staying put is a defensible answer.

## What PayPerQ actually costs

This is the part most roundup articles skip, and it changes the math. PayPerQ applies two different markups depending on where you use it: **+5.5% on API prices and +65% in its web app**, according to LLMwithCrypto's 23 October 2026 check. The official pricing page lists the two modes separately, and the gap shows up in real line items, for example ElevenLabs Music at $0.42 per generation via API versus $0.50 in the web app. If you're an API user, the +5.5% is tolerable. If you plan to live in the web chat, budget for the web-app rates instead.

Now the DeepSeek comparison, using each service's own published rate:

|  | Input / 1M tokens | Output / 1M tokens |
| --- | --- | --- |
| PayPerQ, DeepSeek V4 Pro 0813 (official page, 13 Dec 2026) | $0.58025 | $2.11 |
| NanoGPT, DeepSeek V4 Pro (13 Nov 2026 survey) | $0.66 | $2.50 |

One million tokens in plus one million out costs **$2.69 on PayPerQ's listed rate versus $3.16 on NanoGPT's November rate**. So despite the +5.5% API markup, PayPerQ's current DeepSeek rate undercuts the NanoGPT figure from the November survey. Two cautions: these prices are from different dates and per-token rates move, and it's not clear how much of the markup is already baked into PayPerQ's displayed prices. Treat the pricing page as the source of truth and confirm the number before you send volume at it. 👉 [Check PayPerQ's current per-model prices before you deposit](https://ppq.ai/invite/febae3ed)

One more useful detail from the model pages: PayPerQ shows badges per model, including a TEE label for models running in trusted execution hardware and an "Anon" flag that warns the model provider may retain prompt data. Read those before routing anything sensitive; the badge is doing the work a privacy policy usually hides.

## Deposits, refunds and getting your credit ID back

Since there's no registration, your balance lives on a credit ID stored in your browser. The recovery mechanism is the genuinely differentiating bit: **the credit ID can be recovered from the payment memo of the wallet transaction you funded it with**. That's a real answer to the failure mode that annoys NanoGPT users, where a cleared browser session means a lost balance with no path back. Save the memo or screenshot it right after your first deposit.

The refund side is where PayPerQ gets strict:

- Deposited funds are **non-withdrawable**. The stated exceptions are mistakes and service problems, not changed minds.
- Gift card credit doesn't expire and carries no inactivity fees, but the same non-withdrawal rule applies.

Payment methods and minimums:

| Method | Minimum top-up | Note |
| --- | --- | --- |
| Lightning | $0.10 | The cheapest entry of any service surveyed |
| Monero | $5 | Direct privacy-coin support |
| Bitcoin, Litecoin | Not documented | Confirm on the deposit screen |

There's one line in the terms you should read before funding: transactions are processed through MixPay, which screens every payment and reserves the right to freeze funds, and can require identity verification directly from you if a deposit is flagged by its risk criteria, for example based on the wallet address you paid from. If your threat model requires that no KYC scenario can ever be triggered, know that this lever exists on the payment rail, even though PayPerQ itself asks for nothing at signup. 👉 [Try PayPerQ with Monero or Lightning, no account needed](https://ppq.ai/invite/febae3ed)

A Bitcoin user on nostr recently described exactly the workflow PayPerQ is built for: no account, no subscription, topping up with sats, then wiring it into a self-hosted agent that auto-tops-up over Lightning with a monthly budget. That's the profile of user this service fits best.

## How to choose, by scenario

- **Monero plus micro top-ups, no account, pay per prompt** → PayPerQ. Nothing else in this set combines all four.
- **Written refund rules matter most, open-weight models only** → LLMwithCrypto, with its 72-hour/20% rule and 30-day top-up surplus return. No Monero, $25 minimum.
- **Tor and I2P access, per-key budgets, anonymized Monero** → SilentAPI, which runs 43 chat models and its whole site and API on Tor and I2P.
- **The widest API catalog with closed models, USDC is fine** → OpenRouter, but note the never-refunded fee and credit expiry after a year of account inactivity.
- **$0.66 DeepSeek input, 29 coins, roughly 1,000 models** → staying on NanoGPT remains reasonable if the three complaints above don't bother you.

Before you deposit anywhere, including via the links here: confirm the current per-token rate for the specific model you'll run, check the minimum for your chosen coin on the deposit screen, and re-read the withdrawal rule, because every service in this comparison holds your money differently and none of them will wire it back because you asked nicely. 👉 [Start on PayPerQ from $0.10 in Lightning or $5 in Monero](https://ppq.ai/invite/febae3ed)
