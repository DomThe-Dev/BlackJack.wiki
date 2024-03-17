# Introduction
Hello! In case you couldn't read the title, this is a development log of the BlackJack program, which will document my thought process when developing this program. Everybody says documentation is good, so I might as well get used to making it. Just so you know, this won't be too detailed, as writing down each thought would take far too long.

At the very beginning, after having completed the GitHub page and uploaded all the work, I created a new branch called "beta" so that all the code that doesn't work does not mix with the main branch. Once the code in the beta branch works, I will be merging the 2, and deploying the next version of BlackJack.

Anyways, following that, I commented out all the previous code, in case I need to look back at how I did something and started with, basically, a fresh project.

## The Class Issue
My first course of action was to start using classes for the program, rather than just variables. Thinking back now to the sheer amount of variables is practically sickening. Anyways, like the silly person I am, I thought it would be simple to split the code up into different .cpp files and header files.

It was not.

No matter what I did, I could not properly split the classes into different files, and after a brief bit of googling, I decided to just carry on with all the classes in the main file and split them up later.  

With that hour of my time wasted, I moved on and noticed that the dealer and the player were very similar, both sharing hands, needing to draw cards, etc. This gave me the idea to create a user class, which had a hand, a bust mechanism, and a drawing mechanism, then inheriting that class into a Player class and a Dealer class, while obviously adding in whatever else I needed.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/4e4efada-c4d6-4f22-a217-2f7a831415ad)

## New Drawing and Hand System
I quickly added in the vector hand, and a boolean to determine whether the user is bust. I then moved on to one of the most important functions in this class: the draw function.
### Draw
I simply copied over the code from the previous version, but altered it so that it only takes the amount, and edits the `hand` that is present within the class, which will allow me to write code such as `player1.draw(2);`.

![image](https://github.com/DomThe-Dev/BlackJack/assets/122572944/ef9f6005-8c5b-4e50-9bd3-ee3af9781ee8)

other than that, the code is the same, with the hand vector receiving a new random number between 2 and 14, including 2 and 14. You may be wondering why, and the answer is rather simple.

To make things simple, if the hand is simple enough, I can just go through the entire hand vector and add everything up, seeing as the cards 2 - 10 are worth exactly what they are. The Jack, the Queen, and the Ace will have to be different, however.

When you are playing BlackJack, if you draw an ace, you practically always consider it as an 11 first, and then a 1 if you go over a total of 21, since an Ace is both a 1 and an 11. This means that by default, an ace will be worth 11 in the hand, and will be changed to a 1 when needed.