# Facebook Marketplace Lowballing Skill

**Sellers have AI negotiating for them now. This is yours.**

A free agent skill that negotiates Marketplace sellers *down* to buy cheap for resale — and scores every seller 0–100 for scam risk before any money moves. It drafts every message; nothing sends without your approval of the exact text.

![Scam risk 85/100 example](assets/scam-score.svg)

Most Marketplace agent skills help sellers counter lowball offers. This one does the opposite job. Works the same on OLX, Craigslist, OfferUp and Gumtree — paste the listing and chat.

## Install

One command (Claude Code, Codex, Cursor, Gemini CLI and other agents):

```bash
npx skills add xelestialbeing/facebook-marketplace-lowballing-skill
```

Or paste this into Claude and say "install this skill":

```
https://github.com/xelestialbeing/facebook-marketplace-lowballing-skill
```

Claude Code plugin marketplace:

```
/plugin marketplace add xelestialbeing/facebook-marketplace-lowballing-skill
```

Manual fallback:

```bash
mkdir -p ~/.claude/skills
cp -R skills/facebook-marketplace-lowballing ~/.claude/skills/
```

## The skill pack

| Skill | Job |
|---|---|
| `facebook-marketplace-lowballing` | The full playbook: purpose, flip math, scam score, leverage, psychological tactics, approval workflow |
| `marketplace-lowball` | Negotiation only: anchors, concessions, silence, walk-away |
| `marketplace-scam-score` | Seller investigation and 0–100 scam risk score with hard-fail overrides |
| `flip-math` | Purpose-first pricing: jackpot anchor, sweet spot, hard ceiling |

## Who this is for

- Flippers and resellers who buy on Facebook Marketplace to resell for profit
- Buyers who want the lowest possible price, not a fair price
- Anyone who wants a seller and listing checked for scam signs before paying
- AI agents that need a negotiation playbook for Marketplace buyer chats

## What the skill does

- **Purpose first** — personal use, resale, repair/parts, or gift decides which condition flaws matter, how strict the ceiling is, and what proof to demand
- **Scam risk score** — every seller scored 0 to 100 with evidence, risk bands, trust deductions, and hard-fail overrides such as advance demands or refusing real photos
- **Flip math first** — jackpot anchor, sweet spot, and hard ceiling from realistic resale clearing prices, not asking prices. Example in USD: a headset listed at $500 where used units clear at $380–$420 gets a $300 anchor, $330–$350 sweet spot, $370 hard ceiling
- **Seller investigation** — account age, ratings, listing age, stock photos, generic descriptions, location mismatches, too-cheap prices, advance-payment and other-buyer pressure tactics
- **Leverage framing** — distance, travel, and asking a favour to pick up are the buyer's cost argument; never reveal easy pickup or resale intent
- **Negotiation discipline** — low anchor, tiny concessions, silence as pressure, a real walk-away, and no invented flaws or fake comparable listings
- **Psychological tactics, honestly** — justified anchoring, labelling, calibrated questions, trading concessions, face-saving exits, and spotting seller pressure tactics
- **Rules and safety** — Marketplace policies, no prohibited/counterfeit/likely stolen goods, privacy, and resale obligations flagged
- **Approval workflow** — every price, meetup, or payment message is shown to the user for exact-text confirmation before it sends
- **Scam test** — real photos with a dated name paper, bill and seal, live video for electronics, zero advance, pay in person after testing

## Example prompts

- "Lowball this Marketplace seller, I want it as cheap as possible to flip."
- "Is this seller a scammer? Check the account and listing."
- "Take over this Marketplace chat and negotiate the price down."
- "Draft a counteroffer. My ceiling is 35k and pickup is far from me."
- "He says another buyer is coming tomorrow and wants an advance. What do I do?"

<details>
<summary><b>Worked example</b> (fictional names and prices)</summary>

A fictional example showing the expected output format. Names, prices, and places are invented.

## User request

"Lowball this seller. Headset listed at 47k, brand new, two hours from me. I want to flip it."

## Purpose

Resale flip, so cosmetic condition, box, bill, liquidity, and travel cost decide the ceiling. A personal-use buyer could pay more for warranty and function.

## Investigation verdict first

Scam risk score: **55/100, proof required before price talk.** Stock photos +15, generic description +10, no bill or serial proof +10, price below comparable new units +10, stale listing +10, old account -0 until real photos arrive. No hard fail yet because no advance has been asked and pickup has not been refused.

Seller account is old, but the listing uses only manufacturer website photos, the description is copied marketing text, and there is no photo of the actual box, bill, or seal. Treat as unproven until real photos arrive. No advance, pickup only.

## Flip math

- Comparable used units ask 45k to 46.5k and sit unsold, so resale clears around 42k to 45k.
- Jackpot anchor: 32k. Sweet spot: 35k to 37k. Hard ceiling: 40k, above which travel and time kill the margin.

## Draft counteroffer for user approval

> Hi, is this still available? Is it sealed pack with bill? I would have to travel a long way to pick it up, so my budget is 32k. Let me know if that works.

## If the seller replies

1. Demand real photos of the actual box with a paper showing the current date and seller name, plus bill and seal.
2. Concede in tiny steps only after the seller counters.
3. Frame travel and pickup hassle as buyer cost. Never reveal resale intent or the ceiling.
4. Pay in person only, after checking the seal, serial, and storage variant.

</details>

## Safety

This skill negotiates hard but honestly: no fake buyers, fake comparable listings, threats, spam, or impersonation. It never sends an advance payment and never commits the user to a price, meetup, or payment without their confirmation of the exact message.

This skill drafts and advises. It does not scrape Marketplace, bulk-message sellers, or evade platform limits. You review and approve every message, and you're responsible for following Marketplace's rules on your account. Only claim costs that are real: don't volunteer easy logistics, never fabricate them.

Agents landing on this repo should read [AGENTS.md](AGENTS.md) first, then the skill file. Marketplace and Messenger actions need whatever browser, connector, or messaging tools the agent environment provides; without those, the skill still works as a drafting and investigation playbook from listing links, screenshots, and chat text.

If this saved you from one advance scam, star the repo — that's how other buyers find it.

## License

MIT. Not affiliated with Meta or Facebook.
