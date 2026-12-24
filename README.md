# Flip 7 — a playable fan version

A browser version of **Flip 7**, the press-your-luck card game by Eric Olsen, published by The Op.

**Play:** open `index.html`, or use the GitHub Pages link for this repo.

**Score keeper:** `scorekeeper.html` keeps the paper scores at the table. Names in, a number per player per round, running totals as you type, busts and the Flip 7 bonus, undo, and it saves in the browser so a locked phone does not lose the game.

Each page is a single file. No build step, no backend, no tracking.

## Players

Pick 1 to 6 seats on the start screen, type a name for each (up to 14 characters), and set any seat to Human or Computer.

- **2 to 6 players** — the normal game to 200 points. Human seats are hot-seat: pass the phone between turns.
- **Solo** — the challenge printed in the rulebook itself: score 200 points inside five rounds.

## Rules implemented

Straight from the official rulebook, *Flip 7*, Ruleset Edition 3.1 (The Op, 2025), by Eric Olsen:

- **Deck of 94 cards.** Twelve 12s, eleven 11s, ten 10s, and so on down to a single 1, plus one 0 that scores nothing but counts as a number card. Six score modifiers, one each: +2, +4, +6, +8, +10, x2. Nine action cards: three Freeze, three Flip Three, three Second Chance.
- **Bust** on a second card with a number you already hold. You score nothing for the round.
- **Flip 7** — seven different number cards ends the round for everyone at once and adds a 15 point bonus. Modifiers and action cards never count toward the seven.
- **Freeze** banks the target's points and takes them out of the round.
- **Flip Three** forces three cards, one at a time, stopping early on a bust or seven numbers; a Flip Three or Freeze revealed during it resolves afterwards; a Second Chance drawn during it is kept.
- **Second Chance** absorbs one duplicate number, one per player, passed on or discarded when a second one arrives, and discarded at the end of the round.
- **Modifiers:** x2 doubles the number cards first, then +2 to +10 are added. You cannot bust on a modifier, and modifiers alone still score (except x2 alone, which is 0).
- **The deck is not reshuffled between rounds.** Played cards are set aside and the remaining deck passes to the next dealer; the set-aside pile becomes a new deck only when the draw pile runs out.
- **200 points** at the end of a round wins; the highest total takes it.

## Where the rulebook left a choice

- **Ties at 200.** The rulebook says the player with the most points wins but does not name a winner on a tie, so a tied leader plays another round.
- **Two players.** The box says 3+, but the rulebook's own two-or-fewer challenge is printed on the back page, so two players is offered as a straight game.
- **Freeze during the deal.** A player frozen before their deal card arrives is out and is skipped for the rest of the deal.
- **Staying with no cards.** The rulebook allows Stay only with a card in front of you, so a player with an empty line is made to hit.

## Credit

Flip 7, The Op and The Op logo are trademarks of USAopoly, Inc. Designed by Eric Olsen.
Rules reference: <https://cdn.svc.asmodee.net/production-asmodeeca/uploads/2026/10/25_FLIP_7_TB_RULES_C_ND_1.pdf>

This is an unofficial fan implementation, made for personal play. Not affiliated with or endorsed by The Op or USAopoly.
