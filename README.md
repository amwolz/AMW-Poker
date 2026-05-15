# Poker Website

Poker application built with JS and HTML/CSS.

## Gameplay

5 player Texas Hold'em poker game. The player can check/call, raise/allin, or fold. After each round, the game displays a recap that shows active players' cards and bets. In round and folded players are ranked by hand and tiebroken with their amount won. Play continues until one player remains, then the game resets.

<p align="center">
    <img src="images/gameplay-firstround.png" width="45%" style="margin-right: 4%;" />
    <img src="images/gameplay-rankings.png" width="45%" />
</p>

## Features

The codebase implements the following features to support gameplay:

- **Hand Setup** — Rotates blinds, shuffles deck, and deals cards to the board and active players.
- **Pot Management** — Manages pots and tracks bets. Players can be all in with unequal amounts.
- **AI Opponents** — Computer opponents play to the strength of their hand.
- **Hand Ranking** — Evaluates players' hands and sorts them by type then rank.
- **Pot Partitioning** — Partitions pot(s) to their respective winner(s).

## Design

I used Vanilla JS to implement the logic of this game. It was a learning project and uses a few common design patterns. There are interfaces and file level functions that mostly manipulate the DOM frontend, and there are class definitions that represent players and hands. 

Most of the backend logic is in the Hand class. It contains the betting progression, pot management, and hand ranking system needed for a game of poker. The betting progression checks if the player is a bot and either uses `async/await` with a promise that resolves when the player actions or calls `cpuMove` to retrieve the AI action. When there are more than one pots, when a player has gone all in, the pot management system still stores the pot as a single integer. It partitions the pot at the end of the round as if there are multiple pot amounts regardless. `betThisHand` attributes are used to determine each player's commitment to a pot. The house takes any decimal amount from the winnings calculated by a pot amount divided by the number of winners of that pot. Player ranks are calculated by assigning the correct hand type then by resolving any tiebreaks with the ranks of their cards.

I also built test and simulation modes to verify the game behavior. Individual hands with input cards were run in test mode to test the hand ranking system and pot distribution. Simulation mode was used with a logic check to further validate the game flow before deploying a version to production.

## Getting Started

Play the live version on https://amwpoker.surge.sh/ or play locally. Open `index.html` in a browser and follow the game instructions.  

## License

MIT — Use it, modify it, share it.
