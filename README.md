# Kvitlech Online
Upload package.json, server.js and index.html to the root of a GitHub repository. On Render create a Node Web Service connected to that repository. Build command: npm install. Start command: npm start. Free instance is sufficient for testing. Run locally with npm start and open http://localhost:3000.

First edition: 1–8 human players share a computer banker, with private rooms and points only. Simplified rules inspired by https://www.pagat.com/banking/quitlok.html . Rooms are in memory and disappear after restart or two hours of inactivity. A disconnected player can reconnect in the same browser tab; no host transfer or abandonment recovery yet. No real-money features.

V2: unlimited virtual funds, adjustable whole-dollar stakes ($1–$1 billion per round), cumulative net wins/losses, 1:1 payouts. No real money. Room data resets on server restart.

V3: During your turn, enter a higher total stake and select Raise bet. Raises are locked when the hand ends; the next round uses your saved base bet.

V4: Raising during a hand immediately draws one card in the same server action. No raise is accepted if the deck is empty. Normal draw and stay remain available without raising.

V5: Host selects a human or computer banker between rounds. Human banker plays last, draws or stays, and receives the opposite of each player payout. Ordinary drawing never requires a raise.

V6: Draw card — keep same bet is the primary action. Optional raise controls are collapsed until selected. Ordinary draws never change the stake.

## v7 balances
Default opening virtual balance is $10,000 for each player and the computer banker. Host can change it before the first round. Wins and losses transfer the final stake between player and banker. Balances carry over between rounds, can be negative, and reset when the room/server expires. Human banker uses their own running balance.

A player bust immediately ends their turn and transfers their final stake to the bank. Settlement skips already-paid busts.

## v9
Shared final round results display exact signed winnings/losses, final balances and the revealed banker hand. Results are held until the next round.

## v10
Banker pays only winning players; losing bets are collected, never paid out. Final results show total collected and total paid separately.

## v11
If every non-banker player busts, finish immediately without a banker turn or additional banker draws. Reveal the existing banker card and show that play was unnecessary. Otherwise settle surviving hands normally.

## v13
Zero-dollar default and minimum. Players may draw or stop without wagering. After any player wins, the server starts the next shared round after eight seconds, preserving the results briefly. Other completed rounds retain manual next-round control.

## v14
Any 21 or existing special hand wins instantly. Banker draws are skipped when all players have already won instantly or busted. In mixed rounds the banker plays only for unresolved outcomes. Banker selection is in an inline gear settings panel, available to the host between rounds. Opening host settings pauses automatic advancement; closing resumes the eight-second countdown.


## v15 — Join games in progress
Existing invite links work after the game starts. New arrivals occupy a seat (maximum eight total), spectate until the next round, and receive the configured starting balance. They are excluded from current-round settlement and automatically dealt in next round.

## v16 — Skip player
The human banker can skip the currently active non-banker player. A skipped player sits out the remainder of that round without a balance adjustment, is listed as Skipped, and automatically plays next round. Already settled hands cannot be skipped.

## v17 — Change display name
Every player, including the banker, can open Settings and save a new display name at any time. The authenticated session, cards, balance, bets and role are unchanged. Other players see the new name on their next state refresh; completed round summaries retain the names recorded at settlement. Names must be 1–24 characters.

## v18
Starting player rotates each round, excluding banker. Leave Game is in settings. Unresolved departing player hands are skipped without charge; if banker leaves, unresolved hands are skipped and the round closes. Settled outcomes remain.

## v19
Leave Game is a prominent button at the bottom of the main game screen, available to every player and banker, even during active rounds. Confirmation and existing departure rules remain unchanged.

## v20
The shared deck contains 48 cards, four of each number 1–12, shuffled in full at the start of every round.


Visual update in v21: cards numbered 2 and 11 now render with a decorative inner crown border to match traditional framed Kvitlech cards.


Visual update in v22: the special 2 and 11 cards now use a more traditional framed style with a full inner crown border around the number (top, bottom, left, and right crown accents).


v23: traditional-style original ornamental cartouches on 2 and 11, inspired by historic printed Kvitlech cards. No game logic changes.
