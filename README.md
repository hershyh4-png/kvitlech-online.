# Kvitlech Online
Upload package.json, server.js and index.html to the root of a GitHub repository. On Render create a Node Web Service connected to that repository. Build command: npm install. Start command: npm start. Free instance is sufficient for testing. Run locally with npm start and open http://localhost:3000.

First edition: 1–8 human players share a computer banker, with private rooms and points only. Simplified rules inspired by https://www.pagat.com/banking/quitlok.html . Rooms are in memory and disappear after restart or two hours of inactivity. A disconnected player can reconnect in the same browser tab; no host transfer or abandonment recovery yet. No real-money features.

V2: unlimited virtual funds, adjustable whole-dollar stakes ($1–$1 billion per round), cumulative net wins/losses, 1:1 payouts. No real money. Room data resets on server restart.

V3: During your turn, enter a higher total stake and select Raise bet. Raises are locked when the hand ends; the next round uses your saved base bet.

V4: Raising during a hand immediately draws one card in the same server action. No raise is accepted if the deck is empty. Normal draw and stay remain available without raising.

V5: Host selects a human or computer banker between rounds. Human banker plays last, draws or stays, and receives the opposite of each player payout. Ordinary drawing never requires a raise.
