- [ ] Start the game from a DomainController (`new Game().start()`) instead of the ConsoleApplication class
- [ ] Add card related methods to Player
    * `void giveCardRow(List<Card> cards)` to give a row of cards to a Player
    * `int countPoints()` to count the Players score based on the cards he currently has
    * The `cards` attribute should also be private
- [ ] Maybe rework the card distribution system to be more random
- [ ] Game should have a `currentPlayer` attribute to keep track if which Players turn it is, along with this we should have a `nextTurn()` method that changes `currentPlayer` to whoevers turn it is next.
- [ ] Game should have a `makeMove` method that lets the current Player make a move, this method should be called in the game loop in `startGame`, this method will give the `currentPlayer` the choice to either draw a card from the deck and add it to a row or to take a row. If the player chooses to take a row, this should call the `giveCardRow` method on the player.
- [ ] Game also needs a method to show the current state, maybe something like:
```
<Player 1 Name>: Orange     Blue     Brown      .....
                 5          6        1          .....
<Player 2 Name>: ....

Row 1: Orange - Blue - Brown
Row 2: Pink - Blue
Row 3: /
Row 4: /
...
```
- [ ] At the end of every loop we need to check if the current Player can continue playing this round and which Player is up next, then change the `currentPlayer` accordingly.
- [ ] Player should have an `isActive` attribute that we can use to check if the Player can still play this round
- [ ] When the last Player makes his final move we need to count the scores of every Player and show them on screen