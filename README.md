# Facebook Marketplace Lowballing Skill

**Buyer-side negotiation for Facebook Marketplace flippers.** An AI agent skill that negotiates sellers *down* to buy items cheaply for resale, and investigates sellers for scams before any money moves.

Most Marketplace agent skills help sellers counter lowball offers. This one does the opposite job.

## Who this is for

- Flippers and resellers who buy on Facebook Marketplace to resell for profit
- Buyers who want the lowest possible price, not a fair price
- Anyone who wants a seller and listing checked for scam signs before paying
- AI agents that need a negotiation playbook for Marketplace buyer chats

## What the skill does

- **Purpose first** — personal use, resale, repair/parts, or gift decides which condition flaws matter, how strict the ceiling is, and what proof to demand
- **Scam risk score** — every seller scored 0 to 100 with evidence, risk bands, trust deductions, and hard-fail overrides such as advance demands or refusing real photos
- **Flip math first** — jackpot anchor, sweet spot, and hard ceiling from realistic resale clearing prices, not asking prices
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

See [examples/example-negotiation.md](examples/example-negotiation.md) for a worked example.

## Install

Copy the skill folder into your agent's skills directory:

```bash
mkdir -p ~/.claude/skills
cp -R skills/facebook-marketplace-lowballing ~/.claude/skills/
```

Agents that read `SKILL.md` files from a skills directory can then discover it by its name and description: `facebook-marketplace-lowballing`. Agents landing on this repo should read [AGENTS.md](AGENTS.md) first, then the skill file.

Marketplace and Messenger actions need whatever browser, connector, or messaging tools the agent environment provides. Without those tools, the skill still works as a drafting and investigation playbook from listing links, screenshots, and chat text the user supplies.

## Safety

This skill negotiates hard but honestly: no fake buyers, fake comparable listings, threats, spam, or impersonation. It never sends an advance payment and never commits the user to a price, meetup, or payment without their confirmation of the exact message.

## Keywords

Facebook Marketplace, lowball, negotiate down, counteroffer, flipping, resale, reseller, buyer side, scam detection, scam score, seller investigation, advance payment scam, negotiation psychology, agent skill, Claude skill, AI agent

## License

MIT
