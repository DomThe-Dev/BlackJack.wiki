The first iteration of the BlackJack game consists of 265 lines of bare-bones code, culminating in a simple game.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/f94f7cff-38a2-475d-850d-ee1b3317a201)

## The General Workflow
Due to this initial code being made in 2023, most of the workflow has been forgotten, and due to there being no documentation back then on my workflow, most of the struggles and thoughts are not noted down. 
Nonetheless, the project code can still be analyzed.

### Pre-Main
Before the contents of main, all the functions are defined, as well as some of the variables. The function definitions will not change throughout the game, so there is no need to put them in main.
The variables declared outside of main are ones that do not need to get reset every time someone restarts the while true loop, and therefore the variable is outside main.
Having them outside main makes them accessible everywhere, and are not just bound in one scope.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/d8506ada-acca-47d2-9940-bcb54eb3140a)

#### The Functions
- **result** - This function serves to display within the console what state the round is in, with there being 3 possible states: winning, losing, or drawing. The function also automatically changes the value of money, which is the player's balance, due to it using a pointer.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/47c5a6f9-c76a-4ea1-b7c7-7641194d00f8)

- **handTotal** - This function simply calculates the total of all the cards within the player's hand. It goes through all the numbers within the hand vector in a for loop, and adds them all together, translating the Jacks, Queens, and Kings into the 10 that they count as as the hand is being counted. It then returns the hand total as an integer. This is primarily used for checking if the player has a better hand than the dealer.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/f91bbf53-31c8-45b6-8b65-795502d19223)

- **isBust** - This function calculates if the hand is irredeemable, and the player is bust, returning a boolean value to tell the program if they are or are not. This goes through the hand in a loop, and increments the value of aces, so that if the hand is over 21 and there's an ace, the ace is turned from an 11 to a 1 in the vector, and the ace value is decreased. 

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/a5dd35c5-97d5-48d5-b720-804371006426) 
![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/402c0623-807f-4493-bb72-94060813ed66)

- **Draw** - This simple function just draws a random number that is not 0, due to no such card value existing in BlackJack, and not 1, because most of the time an ace will be 11, unless the hand will go bust because of this value, meaning that the minimum value to the hand is 2, and the max is 14. This gives each card a unique ID, with cards with ID 2-10 being the same as their worth, as well as the ace, which gets changed to a 1 later on, and 12, 13, and 14 each representing the Jack, Queen, and King respectively, allowing the program to display this information.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/f10869b4-f6ad-4117-8159-d87270f11da3)

- **checkInt** - This function checks if the string input is an integer, so that if the player needs to input a number for something like the amount they bet, they cannot just input some letters, which would throw an error, or give an incorrect sum, when trying to convert it into an integer. 

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/1e576c3b-9452-4c0a-9b7f-2c5fa8f2d74c)

- **whatHave** - This function takes the hand vector, and what card the program may want to know about, and after checking that the "which" value is not illegal, translates the card ID to the card. For example, a card with ID 1 or 11 both equal an Ace, so that is what the program outputs. This does it for all the special cards, and simply returns the number cards, due to their ID being the same as the card. However, if the "which" value is anything illegal, such as -1, then the entire hand is translated and returned to the player, using "timesRun" to make sure that cards that do not exist are not checked. The program then outputs this information in a readable format, printing and not ending a line until the final card is printed to the console.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/20354165-4d69-4f9b-b8dd-d14b865a9d6f)![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/ce24caa6-10a3-42e1-bc16-46db06f6efbb)![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/2eb9d8a6-fb4e-4b9b-aa2f-20447c674fc3)

### Main
All of the game is in a "while true" loop, with every round restarting at the start. At the start of the loop, a random "seed" is taken, using the current time, which serves to help provide random numbers for the player, meaning that they can receive different cards.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/f4de9df5-7106-4a8e-8c5b-b287c79f0921)

After that, the player hand and dealer hand are declared as integer vectors, because you can easily manipulate a vector.
Following that, the player is put into another loop and asked to input a bet amount, with the loop only breaking when an acceptable number is put in. If an acceptable number is put in, then that amount is subtracted from the amount of money the player has.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/47472b4b-7907-453c-9f8e-026f6bdde569)

Following that, the player draws 2 cards, as well as the dealer, with the first card in the dealer's hand being displayed in the console.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/9b0c8d05-7a3a-41ff-968d-8344ddf32913)

The program is then put into another loop, where the player is told all the cards within their hand, and then checked if they have gone bust. If the player is not bust, the program continues to ask them if they want to draw a card, where if they answer yes, that new card is told to them, and the loop restarts, while if they say no, the loop breaks and the program continues on.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/d6e7bab1-5073-434d-954c-e611d4cf8b1e)

Next, a loop begins while the dealer and player are not bust. This stops the dealer from playing if the player has already gone bust and lost. At the start of the loop, all the cards within the dealer's hand are displayed, and the program checks if the dealer's hand is better than the player's and it is not over 17. If either of those conditions is true, the loop breaks and the program moves on. 
Otherwise, the dealer draws a card, and what they receive is displayed to the player in the console, and the loop repeats. 

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/bd2f761a-ff6f-4e94-a6c2-fcfdaf1a5b79)

Finally, the program checks what the round condition is, and deals with the money from that.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/09115b99-73db-45bb-80d0-2815d2d93a15)

As a final note, the program outputs a new line in the console to not mix up anything in the console onto the same line. 
The program then loops.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/e5eedc72-bef8-4b6c-be30-135980a53b71)

## Issues Encountered
Due to the project being so long ago, most of the issues and problems that were encountered and overcome have been completely forgotten.
Any issues with the initial version of the game have been documented in the issues tracker on this GitHub repository.