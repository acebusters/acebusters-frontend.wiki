

## State

The state of the frontend is managed using redux. The usual game-state looks something like this:

```
{
  dealer: 3,   // position of player in lineup array that is dealing
  state: 'dealing',  // state of the hand 
  holeCards: [2, 5], // private cards the player receives in waiting/dealing state
  cards: [21, 3],    // optional - board cards, public
  lineup: [{
      address: 0x1234,  // 20 bytes hex Ethereum address of player
      last: ABC..=, // optional - base64 encoded byte array
      cards: [2, 5], // optional - same like holeCards, after showdown
      sitout: 12345, // optional - unix timestamp
      exitHand: 3, // optional - handId when player will leave the table
    }, ... // more players
  ]
}
````
hand state diagram: https://docs.google.com/drawings/d/12J9BZ-kj5308wgF52fiwHGrDeJr51STAwkktTnFLNrE

example:  https://github.com/acebusters/oracle-cashgame/blob/master/index.test.js#L369-L385

### Receipts

Receipts are binary data, which the blockchain understands (like bitcoin transactions). Different examples for receipts can be found here: https://github.com/acebusters/poker-helper/blob/develop/lib/receipt.spec.js

The poker-helper receipt lib can also be used for parsing receipts.

Lineup `last: ` receipts are a bit different, they can be parsed using https://www.base64decode.org/ (paste in data between first and second `.`)


## Backend

The web-app communicates with 5 different APIs on the backend:

- **Web3 Javascript Dapp API:** reading information from the blockchain. Explained [here](https://github.com/ethereum/wiki/wiki/JavaScript-API)
- **Tx-Worker API:** writing to the blockchain
- **Pusher Websocket:** receiving updates about the game-state from the backend.
- **Cashgame API:** sending actions to modify the game-state using receipts.
- **Account API:** reading and writing regarding signup, login/logout.


![infrastructure diagram](img/ab-backend.png)
