# Tutorial

## Overview
---

This project focuses on developing simple card and tabletop games in Swift for iOS devices through the SwiftUI framework. The games included in this tutorial are Crazy 8's, War, and Tic-Tac-Toe. Through following this tutorial, you should have a general understanding of how to create games for Apple devices running iOS, and how to structure future game related Swift projects to create more games than the ones covered in this tutorial.

### Important Details to Note
---

Sadly, Apple requires you to have a developer account in order to make use of GameKit, specifically Game Center, in your project. At the time of creating this tutorial, an Apple Developer account costs $99 a year and provides a variety of features in addition to what is covered in this tutorial. Without a developer account, features such as achievements, leaderboards, and multiplayer will not be feasible through this tutorial, but you may still follow along to create the games that we've created here. This projected intended to make use of such features in the created games, but due to numerous issues with joining our professor's developer team, we were ultimately unable to make use of the vast amount of features GameKit has to offer. Rather than focus this tutorial on implementing and understanding GameKit's features, our professor instructed us to instead cover the development process for the games we've created. We apologize for the inconvenience.

### Proposed Functionality

The application we will be creating through this tutorial is broken up into four sections, one being the launch screen and the others being the respective games we wish to implement (Crazy 8's, Tic-Tac-Toe, War). These games represent 3 tiers of complexity for creating games in Swift, with Tic-Tac-Toe being the easiest, then War, and finally Crazy 8's. You are free to follow the tutorial in any manner you wish (everything will be hyperlinked in the navigation tab), but I recommend more inexperienced programmers follow the order we lay out the games here.

With that being said, let's take a look at the different games and the flow of the application we will be creating!

### App Entry Point / Game Selection Screen

This is the menu that the user will see upon entering the app. It's simple, but it provides easy navigation between the different games and is presentable for our purposes. In the future, you may wish to incorporate images for each of the games or alter the layout as you add more games, but since we are only creating three a simply list will suffice for this tutorial.

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 35 49 PM" src="https://github.com/user-attachments/assets/a6890961-70c8-40b8-9fe6-43e60dca9120" />
</div>

### Tic-Tac-Toe - Launch Screen

This is the launch screen for Tic-Tac-Toe that the user will see upon selecting "Play Tic-Tac-Toe" from the game selection screen. The game itself is a simple 3 by 3 grid that alternates between players as they select squares on the grid. Tic-Tac-Toe is local multiplayer, meaning the game is meant to be played on a table with someone where both players are present. If you wish to make an AI for for the game, you can base it heavily off of the AI used for the other players in Crazy 8's since the logic is very similar. If you wanted to make a more advanced AI other than one that simply chooses a viable move, you could prioritize squares relative to where your previous placements are to seek out a winning formation. For this game, player 1 is always X and player 2 is always O. Once a player wins the game, a "Play Again" button appears, allowing for subsequent games if desired. There is also a back button to navigate back to the game selection screen.

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 38 39 PM" src="https://github.com/user-attachments/assets/a32450ee-b623-42a8-be4e-e900be11f590" />
</div>

### War Game - Launch Screen

This is the launch screen for War that the user will see upon selecting "Play War" from the game selection screen. Here you can see each player is given a deck of 26 cards (since war splits the deck in half), with the bottom deck being the player and the top being the bot you are plying against. Each time the user draws from the deck the bot will also play a card, with the higher card winning the hand. Upon one player winning the hand, the cards will be added to the bottom of the winner's deck and an animation will play. When both cards are even, a war occurs, and both players must flip their cards again to determine who gets the larger pot of cards. The game ends when one player has all the cards, which will trigger a "Play Again" button to appear, allowing for subsequent games if the player desires. There is also a back button to navigate back to the game selection screen.

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 36 51 PM" src="https://github.com/user-attachments/assets/2357b000-12d3-4122-9019-8be7e9dd98ba" />
</div>

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 39 28 PM" src="https://github.com/user-attachments/assets/d68326cb-4695-4bc6-bbfd-05aa8f1d4a33" />
</div>

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 39 57 PM" src="https://github.com/user-attachments/assets/e7285828-6910-4584-9c05-63b9f890bb52" />
</div>

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 40 45 PM" src="https://github.com/user-attachments/assets/f621c15e-6f10-4671-a0bd-b3eff8dd6ebf" />
</div>

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 41 08 PM" src="https://github.com/user-attachments/assets/64bf7dd5-210a-4edc-95fb-5664a120c245" />
</div>

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 42 18 PM" src="https://github.com/user-attachments/assets/6bb87d30-fff0-4182-bcf6-3fadd8d89a3a" />
</div>