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

### Launch Screen / App Entry Point

This is the menu that the user will see upon entering the app. It's simple, but it provides easy navigation between the different games and is presentable for our purposes. In the future, you may wish to incorporate images for each of the games or alter the layout as you add more games, but since we are only creating three a simply list will suffice for this tutorial.

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 35 49 PM" src="https://github.com/user-attachments/assets/a6890961-70c8-40b8-9fe6-43e60dca9120" />
</div>

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 36 51 PM" src="https://github.com/user-attachments/assets/2357b000-12d3-4122-9019-8be7e9dd98ba" />
</div>

<div>
  <img width="350" alt="Screenshot 2025-04-16 at 3 38 39 PM" src="https://github.com/user-attachments/assets/a32450ee-b623-42a8-be4e-e900be11f590" />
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

<img width="350" alt="Screenshot 2025-04-16 at 3 35 49 PM" src="https://github.com/user-attachments/assets/a6890961-70c8-40b8-9fe6-43e60dca9120" />

<img width="350" alt="Screenshot 2025-04-16 at 3 36 51 PM" src="https://github.com/user-attachments/assets/2357b000-12d3-4122-9019-8be7e9dd98ba" />

<img width="350" alt="Screenshot 2025-04-16 at 3 38 39 PM" src="https://github.com/user-attachments/assets/a32450ee-b623-42a8-be4e-e900be11f590" />

<img width="350" alt="Screenshot 2025-04-16 at 3 39 28 PM" src="https://github.com/user-attachments/assets/d68326cb-4695-4bc6-bbfd-05aa8f1d4a33" />

<img width="350" alt="Screenshot 2025-04-16 at 3 39 57 PM" src="https://github.com/user-attachments/assets/e7285828-6910-4584-9c05-63b9f890bb52" />

<img width="350" alt="Screenshot 2025-04-16 at 3 40 45 PM" src="https://github.com/user-attachments/assets/f621c15e-6f10-4671-a0bd-b3eff8dd6ebf" />

<img width="350" alt="Screenshot 2025-04-16 at 3 41 08 PM" src="https://github.com/user-attachments/assets/64bf7dd5-210a-4edc-95fb-5664a120c245" />

<img width="350" alt="Screenshot 2025-04-16 at 3 42 18 PM" src="https://github.com/user-attachments/assets/6bb87d30-fff0-4182-bcf6-3fadd8d89a3a" />
