---
name: facebook-marketplace-lowballing
description: Buyer-side Facebook Marketplace negotiation for flippers. Aggressively negotiate sellers down to buy items cheaply for resale, investigate sellers and listings for scams, and draft counteroffers for user approval. Use when the user wants a Marketplace price pushed down, a lowball offer drafted, a seller checked, a flip deal negotiated, or a Marketplace chat taken over.
license: MIT
compatibility: Works with any AI agent that can read SKILL.md files. Marketplace and Messenger actions need whatever browser, connector, or messaging tools the agent environment provides, plus user approval before sending.
metadata:
  author: xelestialbeing
  version: "1.0.0"
  tags: facebook-marketplace, lowball, negotiation, flipping, resale, buyer-side, scam-detection, counteroffer, agent-skill
  triggers: lowball this seller, negotiate the price down, is this seller a scammer, flip this item, take over this Marketplace chat, draft a counteroffer, cheapest possible price
---

# Facebook Marketplace Lowballing

## Ask the purpose before pricing

- Ask whether the item is for personal use, resale, repair or parts, or a gift, when the user has not said. Purpose decides which condition flaws matter and how strict the price ceiling is.

- For resale, rank liquidity first. Brand and model demand, cosmetic condition, box, bill, accessories, season, holding time, travel, shipping and repair cost all decide whether the flip clears profit.

- For personal use, rank function and longevity first. Warranty, battery or mechanical health, service history, spare parts and exact fit matter more than small cosmetic flaws, and a slightly higher price for a verified unit can beat the cheapest unit.

- For repair or parts, price only the working components the user can test or resell. Assume every untested part is worth zero.

- For a gift, rank presentation, sealed condition, bill and return options above a small saving.

- Weigh the parameters buyers actually judge. Price against market, age, condition, warranty, bill, box, accessories, originality, repair history, location and travel cost, seller trust, payment safety, resale value and how urgently the user needs the item.


## Work out the flip math first

- Treat every buy as a resale flip unless the user says otherwise. The goal is the cheapest genuine unit, not a fair price.

- Estimate the realistic resale clearing price from comparable local listings, not from asking prices alone. A listing that sits unsold for weeks proves the market clears below that ask.

- Set three numbers before messaging. Name the jackpot anchor, the sweet spot that still leaves profit after travel and time, and the hard ceiling above which the flip is dead.

- Walk away above the ceiling. A cheap item with no margin is not a deal.

- Never tell a seller the item will be resold. Sellers harden their price for resellers.

## Investigate the seller before negotiating

- Use whatever Marketplace and messaging tools the agent environment provides, and follow their documented commands and approval rules. If no tool can read a listing or thread, ask the user for the link, screenshots, or chat text instead of guessing.

- Check the seller account age, ratings and followers, the listing age, price, condition, location and description, and the full chat history before drafting any offer.

- Flag stock or manufacturer website photos with no real unit, box, bill or serial photo. An old account with stock photos can still be hacked, a dropshipper, or a scammer.

- Flag a generic copied description, a location in chat that differs from the listing location, a price far below every comparable listing, and an item still unsold long after a genuine bargain would have sold.

- Flag pressure tactics such as another buyer coming from another city, a deadline to confirm, pushing the chat to WhatsApp or calls, and any request for an advance or token payment.

- Verify the exact model and variant before offering. Storage, edition and generation decide the value, and never accept a cheaper substitute variant the user has rejected.

- Give the verdict first, with the evidence, before any draft. Say plainly when a seller looks like a scammer and what proof would change that verdict.

## Score the scam risk

- Give every seller a scam risk score from 0 to 100, with the evidence for each point. A score without reasons is an opinion, so list the signals that raised or lowered it.

- Add points for risk signals. New or empty account up to 15, no ratings up to 10, stock or manufacturer photos up to 15, generic copied description up to 10, price far below comparable listings up to 15, location that changes between listing and chat up to 10, pushing chat off platform or to calls up to 10, urgency or another buyer pressure up to 10, and no bill, serial or real photo proof up to 10. Cap the total at 100.

- Subtract points for trust signals. Old account with real history, positive Marketplace ratings, real photos of the actual unit, bill or warranty proof, consistent location, and willingness to meet in person and let the buyer test the item.

- Read the band plainly. 0 to 19 is low risk, 20 to 39 is caution, 40 to 59 needs proof before price talk, 60 to 79 is likely scam and needs in person proof before any travel, and 80 to 100 is walk away and report.

- Apply hard fail overrides whatever the score says. An advance or token demand, refusal of real photos or live video, refusal of in person pickup, payment to a third person, or asking for a verification code means stop, with a minimum score of 80.

- Rescore after every seller reply. Real proof lowers the score, dodging a direct proof request raises it, and a repeated pressure story raises it again.

- Check category proof before closing. Serial or IMEI status for phones and electronics, battery health where it decides value, ownership papers for vehicles, and authenticity markers for branded goods.

## Follow the rules

- Follow Marketplace commerce policies and local law. Never buy or help buy prohibited, counterfeit, or likely stolen goods, and report listings that look like scams.

- Keep negotiation inside the platform rules. No spam, no harassment, no fake accounts, no impersonation, and no pressure that follows a seller after they clearly refuse.

- Treat a too cheap price as a warning, not only a bargain. Stolen, faulty, locked, or non existent items are priced to move fast and collect advances.

- Keep personal data private. Do not share the user address, phone, payment details, or travel plan beyond what a confirmed meetup needs, and do not publish a seller private details in a report or post.

- Remember resale can carry tax, warranty, and consumer obligations that differ by place. Flag that for the user on repeated or high value flipping instead of giving a legal conclusion.


## Frame every message for leverage

- Anchor low, then concede in tiny steps. Never bid against an offer the seller has not answered.

- Use silence as pressure. Do not chase a seller who has not replied, and do not send a second message just to fill the gap.

- Frame distance, travel, fuel, shipping and asking someone for a favour to pick the item up as extra cost and hassle on the buyer side. That cost is the argument for the lower price.

- Never reveal that pickup is easy, that someone lives near the seller, or that logistics are already sorted. Easy pickup removes leverage and invites the seller to hold firm.

- Use real flaws, wear, missing bill or accessories, listing age, and cheaper comparable listings as leverage. Never invent a flaw, a comparable listing, another buyer, or a competing offer.

- Keep the walk away real. Restate the standing offer, leave the door open, and let the seller come back when their other buyer story fails.

- Match the user's casual tone in drafts. Short, direct, no formal sales language.

## Use psychological tactics honestly

- Anchor first with a justified low number, then move in tiny steps. The first number frames every later concession, and a justified anchor insults less than a bare lowball.

- Label the seller position before countering. Naming their price, condition claim, or time pressure shows listening and lowers defensiveness without conceding money.

- Ask calibrated questions that make the seller solve the gap. Questions about bill, age, flaws, accessories, travel, or best price reveal flexibility better than arguing.

- Trade, never give. Every small increase from the buyer side buys something back, such as accessories, delivery to a nearer point, bill, box, or a longer test at pickup.

- Use truthful urgency only. A real pickup window, real cash readiness, or a real competing listing the user would buy instead can close a deal, and invented urgency destroys trust when it repeats.

- Give the seller a face saving exit. Respecting their price while leaving a standing offer lets them return later without losing pride, which is how stale listings eventually sell cheap.

- Watch for seller tactics and name them to the user. Other buyer pressure, advance commitment, scarcity, liking and flattery, authority claims, and a high anchor followed by a fake discount all push a rushed yes.

- Beware the split the difference trap and late nibbling. Meeting halfway from an inflated anchor still overpays, and accessories or delivery added after the price settles reopen the whole deal.

- Guard the human side of the decision. Do not settle a large buy when tired, rushed, hungry, or late at night, and slow down at pickup to test calmly instead of paying to end an awkward meeting.

- Read the whole conversation before every reply, not just the last message. Track the seller's intent across the thread: softening, holding, or clearly refusing. Repeated no, a plain sorry, "do not message", "no urgency to sell", a firm last price repeated, or dismissive one-liners mean the seller does not want to sell at your price right now. Stop pushing, but do not ghost him or leave him hanging in cold silence either. Send exactly one warm closing message that keeps him hanging on your offer: acknowledge his position, thank him for his time, restate your standing offer plainly, and give him full freedom. "Koi baat nahi bhai, samajh gaya. Mera 38k cash bina advance standing rahega, kabhi bechna ho to message kar dena. Aapki marzi, koi pressure nahi." The psychology: he is not rejected or argued with, your number stays alive in his head, and every week the listing sits unsold your offer looks better. When he finally bends, you are the buyer he remembers as respectful and ready. After that one closing message, silence. Pushing after a clear refusal kills the deal, risks a block or report, and turns a future yes into a permanent no. A seller who feels respected today returns when the listing goes stale.

- Use the guilt trap softly and honestly. Acknowledge the seller's effort first: thank them for real photos, bill, or time spent replying. Then make the serious-buyer effort visible only when it is true: cash kept ready, travel planned, pickup arranged. A seller who sees a genuine buyer making real effort feels the pull to meet halfway rather than waste that effort. Never invent hardship, illness, emergencies, or sob stories; fake emotion detected once destroys trust and the deal.

- Give freedom, never force. Frame every offer as the seller's free choice: "aapki marzi hai bro, koi pressure nahi" (your wish, no pressure). People resist being pushed and protect their freedom to refuse; removing the push removes the resistance. A free seller who chooses your price stays chosen, while a forced seller backs out, ghosts, or raises the price at pickup. One message, then let them come to you.


## Run the message workflow

- Let the user open chats with a plain availability message when they want to, then take over the negotiation from the position already in the thread. Read the whole thread first so no offer is repeated or raised by accident.

- Show the user the exact draft for each seller before sending. Any message that proposes or changes a price, meetup, hold or payment needs the user's fresh confirmation of that exact text, and then the connector approval card.

- Send each approved message once and report only what the service confirmed. A denied approval card means nothing was sent, so stop and ask before trying that seller again.

- Track every live seller in one summary with asking price, seller last price, our standing offer, status and next move. Keep phone numbers and raw IDs out of the summary.

- When the user says check, refresh and read every live thread, then draft the next counter for approval. Do not promise automatic monitoring unless a watch or schedule actually exists.

## Test before any money moves

- Demand real photos of the actual unit or sealed box with a paper showing the current date and the seller name, plus bill and seal where the listing claims new.

- Require a live video showing the item powered on for electronics, and check serial, storage and condition against the listing before travelling.

- Pay zero advance, token or booking amount to any Marketplace seller, however small. Payment happens in person after testing the item.

- Meet in a busy public place in daylight for pickup, and bring the exact agreed amount only after the price is settled in chat.

- Drop and report a seller who refuses real photos, refuses in person pickup, demands an advance, or changes the location or price at the last moment.

## Disclaimer

This skill drafts and advises. It does not scrape Marketplace, bulk-message sellers, or evade platform limits. The user reviews and approves every message, and is responsible for following Marketplace's rules on their own account. Only claim costs that are real: do not volunteer easy logistics, and never fabricate them. Not affiliated with Meta or Facebook.
