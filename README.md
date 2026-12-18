# Suraksha Gullak

> **Spend safely from Paytm, and whatever you don't spend grows.**

**Team:** Data Flux · **Member:** Manasvi Mittal
**Hackathon:** Paytm Hackathon · Stage 1 Idea Proposal
**Theme:** Wallet: use the Paytm wallet to gain market share
**Status:** Stage 1 (idea). A prototype is planned for the next stage.

---

## The problem

Older and first-time digital payers in Hindi-belt India pay strangers, QR codes and apps straight from their only bank account. A single scam can empty it.

- **Losses are growing fast:** ₹7,465 Cr lost to cyber fraud in 2023, rising to **₹22,495 Cr in 2025** from 24 lakh complaints (I4C/NCRP).
- **Digital-arrest scams:** losses rose from ₹91 Cr (2022) to ₹1,935 Cr (2024).
- **Most money is never recovered:** only about ₹8,189 Cr has been frozen through the 1930 helpline since 2021.
- **Warnings don't reach people:** today's safeguards work behind the scenes or in English. Nothing warns the user out loud, in their own language, **before** they pay.

## The idea

Suraksha Gullak turns the relaunched Paytm wallet into a **safe spending pocket** that also **grows the money you don't spend**.

| Part | What it does |
|---|---|
| **Safe spending pocket** | Keep ₹2,000–5,000 in the Paytm wallet for daily payments. The bank account stays hidden, so a scam can take only the wallet balance. |
| **AI scam shield (core AI)** | Before every payment, AI scores the risk using: new payee, mule-account and reported-number flags, scam scripts ("digital arrest", "KYC expiry"), unusual amount or time, and screen-sharing. It speaks a warning in Hindi/Hinglish (*"Ruko, yeh payment fraud lag raha hai"*). High-risk payments get a cooling-off pause, and a trusted family member can be alerted. |
| **Gullak (auto-savings)** | Round-ups and unspent month-end balance go into a liquid mutual fund in the user's own name via Paytm Money. Gold is offered only through SEBI-regulated gold ETFs or funds. AI sets the pace: more on payday, less when cash is tight. |
| **Path into BFSI** | Regular savers with clean wallet behaviour become low-risk candidates for small credit-on-UPI lines (through partner lenders, never loaded into the wallet) and micro-insurance. |

**Why people keep money in the wallet without cashback:** safety (the bank account stays hidden) plus growth (spare change becomes savings).

## How it works

```
User pays ──► AI scam shield scores the payment
                 │
     low risk ───┼──► pay from wallet ──► round-up ──► Gullak (liquid fund, user's own name)
                 │
    high risk ───┴──► Hindi voice warning ──► cooling-off pause ──► optional family alert
```

## Why Paytm

- **New licence, no use case yet:** RBI gave Paytm Payments Services Ltd (PPSL) in-principle approval for a fresh wallet licence on 13 Nov 2026, and Paytm hasn't said what the wallet is for.
- **Scale:** 8.5 Cr monthly transacting users; 1.64 Cr Soundbox merchants and about 5 Cr registered merchants. Every wallet rupee is spent at Paytm's own merchants.
- **Investing is ready:** Paytm Money is already SEBI-registered.
- **Fraud work has started:** Paytm is already piloting a screen-share scam alert with NPCI.
- **Trust after 2024:** a separate company under a separate licence, small balances, and savings held in the user's own fund account, not with Paytm.

## Regulatory route

- **Wallet licence:** a full-KYC PPI wallet under PPSL's licence (balance up to ₹2 lakh, works on UPI). Final authorisation is pending.
- **RBI rules we build on:** RBI already requires user-set limits and cooling-off periods. The wallet pays no interest and can't be loaded with credit.
- **SEBI rules for wallet-to-fund investing:** no incentives for investing, and redemptions go to the bank account.
- **DPDP Act:** user consent before data is used for fraud scoring and savings nudges.

**Open questions**
- Can a wallet issuer delay a payment the user has authorised?
- Can a wallet issuer access RBI's Digital Payment Intelligence Platform (DPIP) and mule-account feeds?
- Is voice consent valid under DPDP?

## First pilot (45 days)

- **Who:** 5,000 new wallet users in Lucknow and Jaipur, 40%+ aged 50+, compared with a matched group using UPI only.
- **Metric that proves or kills the idea:** the share of users still holding **₹500 or more** (wallet + gullak) on day 45. **Target: 40% or more. Kill: below 15%.**
- **Also tracked:** warnings heeded, fraud loss per user compared with the control group, and average savings.
- **Guardrail:** false alarms under 5% of warned payments.

## Planned prototype (next stage)

- Risk-scoring service for payments, using the scam signals listed above
- Hindi/Hinglish voice warnings (Indic speech AI)
- Round-up savings engine with AI pacing
- Demo wallet app flow: pay → warn → pause → save

## Sources

I4C/NCRP data via Rajya Sabha (Feb 2026); Finance Ministry replies in the Lok Sabha; NPCI UPI statistics (Nov 2026); RBI payment system data (Oct 2026); RBI Master Direction on PPIs; SEBI caution on digital gold (8 Nov 2025); Paytm Q2 FY27 results (press reports). Figures marked as estimates are team assumptions.
