# Rock Paper Scissors

A two player rock paper scissors game that runs in the browser. The Node.js server holds the only official copy of the game, and Socket.IO keeps both players updated without refreshing the page.

## Objective

Be the first player to win 3 rounds.

## Rules

- Each round, both players pick rock, paper, or scissors.
- Rock beats scissors, scissors beats paper, paper beats rock. The same pick is a tie and nobody scores.
- Players pick in turns. Player 1 picks first in odd rounds and Player 2 picks first in even rounds.
- A pick is hidden from the other player until both picks are in, so going second is not an advantage.
- The first player to 3 round wins takes the match.

## Players

- Minimum: 2 players. Maximum: 2 players.
- Anyone who opens the page connects as a watcher. Pressing Join Game takes an empty seat (Player 1 first, then Player 2).
- If both seats are taken, Join Game is rejected and that browser keeps watching. Watchers see the full game but cannot act.
- A player is identified by their socket ID, stored by the server in seat 1 or seat 2. The browser never sends its own player number.
- Late joining is only allowed into an empty seat, which can only happen before a match starts or after a player leaves.

## Type

Turn based.

## Installation

    npm install

## Startup

    npm start

Then open http://localhost:3000 in two separate browser sessions (for example a normal window and an incognito window).

## Controls

- Join Game: take an empty seat.
- Ready: mark yourself ready. The match starts when both players are ready.
- Rock, Paper, Scissors: make your pick when it is your turn.
- Play Again: ask for a new match after the game ends.

## Server State

The server keeps one game object in memory:

- phase: waiting, ready, playing, or over
- players: the socket ID in seat 1 and seat 2
- ready: whether each player pressed Ready
- scores: round wins for each player
- choices: the hidden picks for the current round
- round: the current round number
- turn: which seat may pick next
- lastRound: both picks and the winner of the last finished round
- winner and endReason: the final result (score or forfeit)
- resetVotes: which players pressed Play Again

The picks in choices are never sent to the browsers. The browsers only get a picked true or false flag until the round finishes.

## Game Phases

    waiting --(2 players joined)--> ready --(both pressed Ready)--> playing
    playing --(a player reaches 3 wins)--> over
    playing --(a player disconnects)--> over (other player wins by forfeit)
    over --(every seated player pressed Play Again)--> ready, or waiting if only 1 player is left
    ready --(a player disconnects)--> waiting

Inside playing, each round goes: first picker's turn, second picker's turn, the server scores the round, and the next round begins with the other player picking first.

## Socket.IO Events

Client to server: joinGame, playerReady, playerAction, resetGame.

Server to client: stateUpdate, playerAssigned, playerJoined, gameStarted, choiceAccepted, actionRejected, gameOver, gameReset, playerLeft.

The server always sends the full public game state in stateUpdate after any accepted change, and the page is drawn from that. The other events are short announcements. Every event is described in multiplayer-events.txt.

## Rejected Actions

The server rejects and ignores:

- Picking before the match starts or after it ends
- Picking when it is not your turn
- Picking twice in one round
- A pick that is not rock, paper, or scissors, a missing pick, or the wrong data type
- Any game action from a watcher
- Pressing Ready twice or before 2 players have joined
- Joining twice or joining a full game
- Play Again before the game is over

A rejected action leaves the game unchanged and sends actionRejected only to the browser that tried it.

## Game Over Rule

The game ends when a player reaches 3 round wins, or when a player disconnects during a match. The server sets the winner, stops accepting picks, and sends gameOver to everyone.

## Reset Rule

After the game ends, every player still seated must press Play Again. The server then clears the scores, round, picks, winner, and ready flags, and sends gameReset. Both players then press Ready to start the next match.

## Disconnect Rule

- While waiting or ready: the player is removed and the game goes back to waiting.
- During a match: the player who stayed wins by forfeit.
- After the game is over: the result stays on screen and the seat opens up.
- In every case the seat opens, so a watcher or a new browser can press Join Game and another match can start.
- Refreshing the page counts as a disconnect. The refreshed page comes back as a new connection and has to join again.

## Known Limitations

- Only one game can run at a time.
- There are no accounts, names, or saved scores.
- A refreshed or disconnected player cannot reclaim their old seat or score.
- The game state lives in memory, so restarting the server clears it.
