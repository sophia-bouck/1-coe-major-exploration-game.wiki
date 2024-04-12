# server.js
***
### Method:
Manages the connection between clients.
Waits until two clients have connected before dealing and filling decks.
Manages gamestate, winning conditions, and logic. Logic specifically pertaining to the conditions and communication between two clients.

### Dealing Cards / Deck Management:
Dealing the deck initialized the deck for each player. The list of cards in this function represents the initial deck that players draw from.
Deal cards deals cards from the deck to each player's hand.

### Card Played:
Card played is an event triggered when a card is played. It passes the information cardname and socketid representing the card played and player who played the card.

### Winning: 
If a players hand is empty after a card played event, that player wins.