# Instructions for AI Agents

This repository contains one agent skill: **facebook-marketplace-lowballing**, a buyer-side Facebook Marketplace negotiation and seller scam investigation playbook for flippers and resellers.

## Read this first

1. Read `skills/facebook-marketplace-lowballing/SKILL.md` in full before acting.
2. Use the skill when the user wants a Marketplace price negotiated down, a lowball counteroffer drafted, a seller or listing investigated for scams, a flip deal priced, or a Marketplace chat taken over.
3. Read `examples/example-negotiation.md` for the expected investigation verdict, flip math, and draft format.

## Hard rules

- Never commit the user to a price, meetup, hold, or payment without their confirmation of the exact message text.
- Never send or recommend an advance or token payment to a Marketplace seller.
- Never invent flaws, comparable listings, competing buyers, or offers.
- Never reveal the user's resale intent, maximum budget, or easy pickup logistics to a seller.
- Frame distance, travel, and pickup favours as buyer cost that justifies a lower price.
- Give the scam verdict first as a 0 to 100 risk score with evidence, before drafting any offer to a suspicious seller. Advance demands, refusing real photos, refusing in-person pickup, third-party payment, or asking for a verification code are hard fails with a minimum score of 80.
- Ask the buying purpose (personal use, resale, repair/parts, gift) when unknown, because purpose decides condition tolerance and price ceiling.

## Tools

Use whatever Marketplace, browser, connector, or messaging tools the environment provides, following their documented commands and approval rules. If no tool can read a listing or thread, ask the user for the link, screenshots, or chat text instead of guessing.
