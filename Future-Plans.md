With this feature being supposed to be a long-term project, there are a few features that are already in mind, which I will consider implementing into the project. When and how I do that will be determined at a random time.

## Code Revamp
The code should be revamped to make use of classes, header files, etc, to make the program code cleaner. Furthermore, this would help with futureproofing the program, meaning that the code will not have to constantly be adjusted for future versions. 
If the player is also turned into it's own thing, then it would make it easier to add AI and other players.

## Split Hand
Being able to split a hand is possible in a game of BlackJack if that hand is 2 of the same card. Bets on both hands will also need to be set to work, meaning a betting revamp.

## Suits
Cards are split into 4 different suits, which the current version does not display. By adding in the suits too, some more information flavor would be added to the game.

## Limited Cards
The game should take place with 2-4 packs of cards, and not just an infinite amount of random cards. This would allow the players to try card counting, which brings a form of strategy to the game. When the amount of cards left is low enough, the cards should be shuffled back together into one pile.

## AI Players
By having other "players" at the table, the game won't feel as lonely. This can be accomplished in some fairly simple ways:
- A random number can be picked at the start, which dictates how many people are at the table.
- Each player will get a "boldness" score, which dictates how risky they're willing to be when betting.
- Each player will be given a "hope" score, which dictates how long they will be at the table playing. Losing constantly will decrease the score, which increases their chances of leaving.
- Each player will get a random description, to make them feel more life-like.

## Save Data
When playing the game, the amount of money earned will be saved to a file, and accessed whenever the game launches again. Other information will be saved here too, such as other players, and statistics.

## Statistics
The statistics, such as the amount of cards drawn, what cards are drawn, the amount of money bet, the amount of money earned, etc, should all be tracked and looked back on at a later date.

## Database Integration
The game should connect to some sort of leaderboard and database to show off people's scores. This would involve quite a few features, such as:
- A login system
- An anti-cheating system
- A way to connect to a different database, for things such as private groups of players.

## Dealer Personality
The dealer should have some characteristics displayed, such as looks, and gender, which should make the game feel more lifelike. Furthermore, it should be possible to tip the dealer.

## ASCII Revamp
The console should display the information more nicely, rather than just some words. 

## GUI Revamp
Having a proper GUI, with the cards, table, balance, etc being displayed would be nice to have, as after some time, the console method will get clunky.

## Multiplayer
At some point, adding in local and global multiplayer would make the game more fun. Perhaps there are multiple people on the same network, or even the same PC playing the game. Perhaps you can join a table with other players around it too, from other places around the world.