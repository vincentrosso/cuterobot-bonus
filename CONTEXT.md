# CONTEXT — read before building

## Who / what

Vincent Rosso, based in Yorba Linda, CA. California has no legal online sports betting, so the entire play is: drive to the nearest legal state, claim sportsbook welcome bonuses, hedge each bet across two books to lock in guaranteed profit ("matched betting" / "bonus extraction"). This is legal and openly practiced (DarkHorse Odds, ProfitDuel with 500K+ users, OddsJam all teach it). It is a one-time play per person — welcome bonuses don't repeat.

**Primary state now ARIZONA — one 4-day stay, no trip 2 (re-decided 2026-09-30).** Vincent + his wife each claim their own bonuses (doubles the take; see the checklist's Wife mode). Lodging is free with family in Phoenix. Flights: Southwest only (Frontier ruled out), SNA or LGB → PHX; the only sub-$300 window in October is Oct 21–28 (e.g. SNA Thu 10/22 → Mon 10/26 $246.82, LGB same dates $161.80 per person, 2026-09-30 prices). Not booked yet. Why AZ beat CO and the East Coast: welcome bonuses are one per person nationwide, so only offer size matters; AZ has the full BetMGM $1,500 (MI/PA/NJ get only "bet $10 get $150", verified Sept 2026), and MI/PA/NJ online-casino bonuses (~$400–700/person, unhedgeable) only offset that loss before paying for travel. Colorado (full BetMGM + Circa) is the fallback. Nevada is out (in-person casino registration, weak bonuses, aggressive limiting). 

> The table below is from June 2026. `data/books.json` has the 2026-11-28 reread and wins where they differ.

## The nine majors (claim once each, nationwide — burn them all in one state)

| Book | Offer (verify — rotates) | Deposit | Est. extract |
|---|---|---|---|
| BetMGM | $1,500 first-bet safety net | $1,500 | ~$450-1,050 (see math note) |
| Fanatics | 10 × $100/day bet match (10 days) | up to $1,000 | ~$500-700 |
| bet365 | Bet $10 → $365 bonus bets | $10 | ~$105-255 |
| FanDuel | $5/day × 7 days → $350 | $35 | ~$245 |
| Caesars | Bet $1 → 10 profit boosts (14-day) | $1 | ~$200-400 |
| Hard Rock Bet | Double first 10 wins ($50 max) | $500 | ~$200-350 |
| DraftKings | Bet $5 → $200 instantly | $5 | ~$140 |
| ESPN BET | Bet $10 → ~$150 | $10 | ~$100 |
| BetRivers | $500 second-chance | $500 | ~$350 |

## Honest economics (put a version of this on the landing page)

- Solo, one full day of work (skip multi-day promos): **~$1,500-1,700 net** after taxes — PENDING the itemization question.
- With multi-day promos (2 trips): ~$2,200-2,500 net.
- BetMGM reality: the "70% of $1,500" shorthand is wrong. Guaranteed floor is ~$450-750 because hedging the qualifying bet costs money; the $1,050 figure only lands in the branch where the first bet loses. Show both branches honestly in the tracker.
- This is not a business. It's a one-time cash grab. Multi-person only adds refer-a-friend bonuses (~$350-700/person). Each person runs their OWN independent accounts — no pooling, no splitting, no coordination.

## Corrected facts (mistakes caught in planning — bake these in)

1. **Float floor:** ~$1,500 solo captures BetMGM if sized down; $3,000 for full-size + simultaneous bets. Float recycles (bets settle 24-72 hrs, money returns). Test run: $1,000, 6 books, sequence BetMGM after BetRivers settles.
2. **CA taxes worldwide income** (~9.3% marginal), credit for tax paid to the betting state. Earlier nets were overstated.
3. **TAX — BLOCKING ISSUE:** IRS taxes GROSS winnings as income; losses (the losing hedge leg) deduct only on Schedule A if itemizing. Standard deduction → tax on gross wins with no offset → can eat 30-40% of profit or worse. Vincent has a CPA — get the answer before real money. Tracker must have a gross-winnings column and a pinned banner about this.
4. **Same-day completion isn't possible.** Bonus bets credit only after the qualifying bet settles, then a second in-state hedged bet converts them to cash. A noon-arrival day gets registration + qualifiers + maybe the one instant DK conversion. Real cash day-one ≈ $100-150; rest needs trip two. Don't promise "walk out with $600 today."
5. **Banking:** Chime/prepaid rejected by many books — use Ally or a normal bank debit. Unlock gambling MCC codes if the bank blocks them.
6. **Books can void bonuses / limit accounts** per their T&Cs (Caesars explicitly bars "exploitative" patterns). Downside is a confiscated bonus + wasted time, not lost capital. Never bet both sides on the SAME book. Stick to big liquid markets (MLB, World Cup, NBA) — obscure props draw flags.

## The hedge, in one paragraph (for the guide page)

Every example is: one side on the book with the promo, the other side on a different book, same game. Put the underdog on the promo book (you WANT the qualifier to lose so the "money back" bonus triggers). Hedge the favorite on a second book. Size stakes so both outcomes land within ~$50 of each other. When the bonus credits, repeat the move to convert bonus bets to cash — bonus bet on a big underdog (+200 to +300 converts best), cash hedge on the favorite elsewhere. DarkHorse Odds' Bonus Bet Finder computes these pairs; the site's tracker replicates the math so it's not dependent on a subscription.

## Game selection rules (for the guide)

- Any game listed on both books works. Tighter odds = smaller hedge cost = more profit. Tool picks the tightest pair.
- Must settle same-day if converting on the same trip (MLB afternoons, live World Cup through July 19 2026).
- Conversions want a big underdog (+200-300). Qualifiers want tightest available.
- Avoid low-liquidity markets (table tennis, obscure props) — wide spreads + weird patterns = account flags.

## Two-trip structure

- **Trip 1 (Denver):** register all books + KYC, place qualifying bets/hedges on same-day games, start FanDuel 7-day + Fanatics 10-day if staying, do the one instant DK conversion.
- **Trip 2 (1-2 wks later, any CO stop):** convert credited bonus bets, spend Caesars boost tokens (14-day expiry), withdraw everything.

## Rejected paths (don't rebuild these)

- Multi-partner coordinated 5-state network (original brief): coordination/trust risk, tax recharacterization, ring-detection. Dead.
- 50/50 split with a friend: pointless — independent accounts, splitting is tax-inefficient.
- Selling a paid guide/pamphlet: the info is free everywhere; free guides are the tool vendors' funnel.
- Automated betting bot: out of scope, against every book's terms, risks accounts. NOT in this project.

## Tone for site copy

Plain, honest, first-person, no hype. This is Vincent's personal tool and notes. Lead with the reality check, not the upside. If it ever pivots to public/audience-facing content, that's a separate decision (see BUILD_SPEC open items).
