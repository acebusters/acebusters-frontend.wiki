

state:

the usual gamestate looks something like this:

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
