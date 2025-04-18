# Overview
---

This project focuses on developing simple card and tabletop games in Swift for iOS devices through the SwiftUI framework. The games included in this tutorial are Crazy 8's, War, and Tic-Tac-Toe. Through following this tutorial, you should have a general understanding of how to create games for Apple devices running iOS, and how to structure future game related Swift projects to create more games than the ones covered in this tutorial.

## Important Details to Note

Sadly, Apple requires you to have a developer account in order to make use of GameKit, specifically Game Center, in your project. At the time of creating this tutorial, an Apple Developer account costs $99 a year and provides a variety of features in addition to what is covered in this tutorial. Without a developer account, features such as achievements, leaderboards, and multiplayer will not be feasible through this tutorial, but you may still follow along to create the games that we've created here. This projected intended to make use of such features in the created games, but due to numerous issues with joining our professor's developer team, we were ultimately unable to make use of the vast amount of features GameKit has to offer. Rather than focus this tutorial on implementing and understanding GameKit's features, our professor instructed us to instead cover the development process for the games we've created. We apologize for the inconvenience.

## Proposed Functionality

The application we will be creating through this tutorial is broken up into four sections, one being the launch screen and the others being the respective games we wish to implement (Crazy 8's, Tic-Tac-Toe, War). These games represent 3 tiers of complexity for creating games in Swift, with Tic-Tac-Toe being the easiest, then War, and finally Crazy 8's. You are free to follow the tutorial in any manner you wish (everything will be hyperlinked in the navigation tab), but I recommend more inexperienced programmers follow the order we lay out the games here.

With that being said, let's take a look at the different games and the flow of the application we will be creating!

## [App Entry Point / Game Selection Screen]( https://youtube.com/shorts/k8fsEI9-JLg)

This is the menu that the user will see upon entering the app. It's simple, but it provides easy navigation between the different games and is presentable for our purposes. In the future, you may wish to incorporate images for each of the games or alter the layout as you add more games, but since we are only creating three a simply list will suffice for this tutorial.

<div>
  <img width="350" alt="image" src="https://github.com/user-attachments/assets/347a9660-ec39-4558-b8d6-719ad83c37b6" />
</div>

## [Tic-Tac-Toe](https://youtube.com/shorts/2rULN-TJUY0)

This is the launch screen for Tic-Tac-Toe that the user will see upon selecting "Play Tic-Tac-Toe" from the game selection screen. The game itself is a simple 3 by 3 grid that alternates between players as they select squares on the grid. Tic-Tac-Toe is local multiplayer, meaning the game is meant to be played on a table with someone where both players are present. If you wish to make an AI for for the game, you can base it heavily off of the AI used for the other players in Crazy 8's since the logic is very similar. If you wanted to make a more advanced AI other than one that simply chooses a viable move, you could prioritize squares relative to where your previous placements are to seek out a winning formation. For this game, player 1 is always X and player 2 is always O. Once a player wins the game, a "Play Again" button appears, allowing for subsequent games if desired. There is also a back button to navigate back to the game selection screen.

<div>
  <img width="350" alt="image" src="https://github.com/user-attachments/assets/894f5209-6085-47b7-9f3a-1336d50ecfbd" />
</div>

## [War](https://youtube.com/shorts/x_Sebh75dT0?feature=share)

This is the launch screen for War that the user will see upon selecting "Play War" from the game selection screen. Here you can see each player is given a deck of 26 cards (since war splits the deck in half), with the bottom deck being the player and the top being the bot you are plying against. Each time the user draws from the deck the bot will also play a card, with the higher card winning the hand. Upon one player winning the hand, the cards will be added to the bottom of the winner's deck and an animation will play. When both cards are even, a war occurs, and both players must flip their cards again to determine who gets the larger pot of cards. The game ends when one player has all the cards, which will trigger a "Play Again" button to appear, allowing for subsequent games if the player desires. There is also a back button to navigate back to the game selection screen.

<div>
  <img width="350" alt="image" src="https://github.com/user-attachments/assets/4e2f4266-5274-46ce-8b4f-07802dd689a9" />
</div>

# Getting Started
---

Since this project focuses on creating a game for iOS devices, we will be using Apple's Xcode IDE. To use Xcode, you must be on a Mac and have a supported version of macOS:

[Xcode Install](https://apps.apple.com/us/app/xcode/id497799835?mt=12)

[Xcode Support](https://developer.apple.com/support/xcode/)

<img width="850" alt="Screenshot 2025-04-17 at 2 50 00 PM" src="https://github.com/user-attachments/assets/89c01e50-5db7-4e3b-951a-d63cd61a5283" />

For this project, we are using version 16.2 of Xcode. You can check this by opening Xcode, clicking Xcode on the top taskbar, and selecting "About Xcode":

<img width="539" alt="Screenshot 2025-04-17 at 2 55 41 PM" src="https://github.com/user-attachments/assets/3d42c92d-cb29-4c24-a0f5-1af32719fdb1" />

## Installing Assets:

Install the following assets for later use when developing the application.

[Playing Card Assets](https://moxica.itch.io/casino-playing-cards)

[Playing Card Suits Background](https://www.pinterest.com/pin/407998047468791892/)

[Felt Poker Table Background](https://www.freepik.com/free-photos-vectors/poker-table-felt)

## Creating an Xcode Project

Under the iOS tab, select App for the template, and then hit next. Then, for the Organization Identifier, enter something relevant to either you or your organization. Since my team is doing this project through GVSU we used gvsu, but all that really matters is that it's something you can remember and use. For Interface, select SwiftUI instead of Storyboard, and then for Language ensure that Swift is the selected language instead of Objective-C, although in order to use SwiftUI it should clamp the language to Swift. The rest of the settings don't matter too much, so don't worry about them for our use case. The important thing is that you make note of your Bundle Identifier, which is created based on your Product Name and Organization Identifier. 

# Programming Helper Model
---

Now that we have an Xcode project, the first step is to pull in all the assets downloaded in the previous step. The Xcode project you created should have an image collection name Assets, which is where we will put the felt background (which we named felt-background) as well as the title screen (which we named title_screen). Simply drag these assets in from where you saved them in the previous step. When you complete this step, Assets should look like this:

![Screenshot 2025-04-17 at 4 58 29 PM](https://github.com/user-attachments/assets/ed7c6f81-bc54-4f4e-b09f-7bbb329146ca)

Next, we want to import the card assets that will be used by our card games. When you installed the card assets in the previous step, you should have obtained a zip folder, which once unzipped contains a subfolder named cards. In Xcode, right click on the top folder of your project and select "New File from Template". Then, search for an Asset Catalog and add one to the project named Cards. Drag the card assets inside this asset catalog, and rename them in the following fashion (do this for all suits!):

![Screenshot 2025-04-17 at 5 04 56 PM](https://github.com/user-attachments/assets/b7157f41-5fb8-4d44-b22c-bb2cee9f8a45)

Now we are ready to create our helper file. Since we have multiple games that will be using cards, we want a model for the cards that has common logic and attributes that can be reused between games. To do this, we will create a file named CardModel.

The first thing we want in this file is a struct named Card:

```swift
import SwiftUI

struct Card: Comparable, Equatable, Hashable {
    var suit: String
    var rank: String
    var shown: Bool
    var model: String
    var color: String
    var aceisHigh: Bool = true
    
    // conform to Comparible
    static func < (lhs: Card, rhs: Card) -> Bool {
        func getRankValue(card: Card) -> Int {
            switch card.rank {
            case "A":
                // might in the future not want to have ace is high tied to card
                return card.aceisHigh ? 14 : 1
            case "J":
                return 11
            case "Q":
                return 12
            case "K":
                return 13
            default:
                return Int(card.rank)!
            }
        }
        
        let lhsValue: Int = getRankValue(card: lhs)
        let rhsValue: Int = getRankValue(card: rhs)

        return lhsValue < rhsValue
    }
    
    // conform to Equatable
    static func == (lhs: Card, rhs: Card) -> Bool {
        return lhs.suit == rhs.suit && lhs.rank == rhs.rank
    }
    
    // conform to Hashable
    func hash(into hasher: inout Hasher) {
        hasher.combine(suit)
        hasher.combine(rank)
    }
}
```

Card has the following properties:

* `suit`: The suit of the card, expressed as either "clubs", "hearts", "diamonds", or "spades"
* `rank`: The rank of the card, expressed as a string so that we can use "J", "Q", "K", and "A" to represent non-numerically represented cards rather than assigning them arbitrary values.
* `shown`: A boolean indicating if the card is being shown (face-up) or if it should be displayed face-down with the card backing instead.
* `model`: A string representing the image asset to use for the card, such as "diamonds_2"
* `color`: A string representing the color of the card, which is either "red" or "black"
* `aceisHigh`: A boolean indicating if an ace is the highest or lowest card for the game. This is set to true by default, and is not changed by any of the games implemented in this tutorial. For best practice this should be moved out of the card struct and into the specific game if this property was going to be used. For your purposes, you can simply hardcode the ace to always be high, since that is the standard for most games.

Card conforms to 3 different protocols: Comparable, Equatable, and Hashable. Comparable allows us to override the < function, letting us do custom comparisons between cards. Similarly, Equatable lets us override the == function, allowing for custom behavior when we want to check if 2 cards are equal. Hashable needs to be conformed to so that when we override ==, we are able to compare two Cards using only suit and rank (since that's all we care about), rather than using other properties of card such as shown, model, and color.

```swift
static func < (lhs: Card, rhs: Card) -> Bool {
        func getRankValue(card: Card) -> Int {
            switch card.rank {
            case "A":
                // might in the future not want to have ace is high tied to card
                return card.aceisHigh ? 14 : 1
            case "J":
                return 11
            case "Q":
                return 12
            case "K":
                return 13
            default:
                return Int(card.rank)!
            }
        }
        
        let lhsValue: Int = getRankValue(card: lhs)
        let rhsValue: Int = getRankValue(card: rhs)

        return lhsValue < rhsValue
    }
```

Here we override the < function. < takes two parameters: lhs and rhs. These correspond to the left and right side of the <, and thus both must be cards, since it only makes sense to compare one card to another card. The function will return a bool indicating if the lhs is less than rhs. Inside the function, we create another function that will be used to obtain a number value for what the card represents. By switching on the card's rank, we can assign an integer based on the rank stored in card.rank. For most numbers this will simply mean casting the string to an integer, but for the ace, jack, queen, and king, we will assign a point value based on the presumed value of these cards in most card games. This is where we use the aceisHigh attribute, although as said earlier it would be better practice to include it per game rather than per each card, and for our case aces will always be high. After we get the integer value of both the left and right side of the <, we simply return if lhsValue is < rhsValue. This overridden function can now easily be used elsewhere when we want to compare the values of the cards for a game.

```swift
    // conform to Equatable
    static func == (lhs: Card, rhs: Card) -> Bool {
        return lhs.suit == rhs.suit && lhs.rank == rhs.rank
    }
```

This function overrides the == function. This will be used when we wish to check if a card is exactly equal to another card, which we determine by ensuring the suit and rank are the same. 

```swift
    // conform to Hashable
    func hash(into hasher: inout Hasher) {
        hasher.combine(suit)
        hasher.combine(rank)
    }
```

This function is what determines how cards are hashed. We want cards to be hashed based upon the suit and rank, since the hash method must be consistent with the == method so that equal cards generate the same hash value. By overriding == and <, we enable the cards to be used in collections such as sets and dictionaries. 

Next, we want to implement a class named Deck in the same file:

```swift
class Deck {
    
    @Published var cardPile: [Card] = []
    @Published var drawnCards: [Card] = []
    @Published var endofDeck: Bool = false
    
    init() {
        populate()
        shuffle()
    }
    
    init(cards: [Card]){
        cardPile = cards
        shuffle()
    }
    
    func populate() {
        let ranks = ["2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K", "A"]
        for suit in ["clubs", "hearts", "diamonds", "spades"] {
            for rank in ranks {
                let color = (suit == "hearts" || suit == "diamonds") ? "red" : "black"
                cardPile.append(Card(suit: suit, rank: rank, shown: false, model: "\(suit)_\(rank)", color: color))
            }
        }
    }
    
    func deal(playerCount: Int, cardCount: Int) -> [[Card]] {
        var hands: [[Card]] = []
        for _ in 1...playerCount {
            var hand: [Card] = []
            for _ in 1...cardCount {
                if let drawnCard = draw() {
                    hand.append(drawnCard)
                }
            }
            hands.append(hand)
        }
        return hands
    }
    
    func shuffle() {
        cardPile.shuffle()
    }
    
    func draw() -> Card? {
        if cardPile.isEmpty {
            endofDeck = true
            return nil
        }
        let drawnCard = cardPile.removeFirst()
        drawnCards.append(drawnCard)
        return drawnCard
    }
}
```

Deck has the following instance variables:

* cardPile: an array of Card structs representing the draw pile
* drawnCards: an array of Card structs representing the cards that have already been drawn from the card pile
* endofDeck: a boolean indicating the end of the draw pile has been reached

These instance variables are marked with @Published so that views that are observing them automatically update when they change, which will be important later when we begin scaffolding out the games themselves.

```swift
    init() {
        populate()
        shuffle()
    }
    
    init(cards: [Card]){
        cardPile = cards
        shuffle()
    }
```

There are two different versions of the initializer. One takes no parameters and calls the populate method (which we will cover in just a moment), and the other takes an array of cards to use for the deck and sets cardPile to these cards. Both methods call the `shuffle()` method, which is responsible for shuffling the cards in place.

```swift
    func populate() {
        let ranks = ["2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K", "A"]
        for suit in ["clubs", "hearts", "diamonds", "spades"] {
            for rank in ranks {
                let color = (suit == "hearts" || suit == "diamonds") ? "red" : "black"
                cardPile.append(Card(suit: suit, rank: rank, shown: false, model: "\(suit)_\(rank)", color: color))
            }
        }
    }
```

Populate simply loops for each suit (clubs, hearts, diamonds, spades) and creates a new card of every rank for this suit. It determines if the color of the card should be read or black based on the suit, and then appends the new card to the cardPile, since no cards have been dealt yet. This method populates the cardPile with the 52 cards that make up a standard deck. Note that the model for each card is set to suit_rank, which corresponds to how we named the card assets earlier in the tutorial.

```swift
    func deal(playerCount: Int, cardCount: Int) -> [[Card]] {
        var hands: [[Card]] = []
        for _ in 1...playerCount {
            var hand: [Card] = []
            for _ in 1...cardCount {
                if let drawnCard = draw() {
                    hand.append(drawnCard)
                }
            }
            hands.append(hand)
        }
        return hands
    }
```

Deal is what distributes cards to the players of a particular game. It takes the number of players and the amount of cards to give each player, and then loops to draw a card at a time and append it to the players hand, which is an array of Card structs. Then, an array composed of each player hand array is returned, which can be used later by the games to manage each player's cards.

```swift
    func shuffle() {
        cardPile.shuffle()
    }
    
    func draw() -> Card? {
        if cardPile.isEmpty {
            endofDeck = true
            return nil
        }
        let drawnCard = cardPile.removeFirst()
        drawnCards.append(drawnCard)
        return drawnCard
    }
```

Shuffling and drawing cards are fairly straightforward. Shuffle simply takes the cardPile and calls the built in `shuffle()` method for arrays, which moves the elements around the array in place. The draw method checks if the cardPile is empty, and if so sets the boolean endofDeck to true. Otherwise, it will draw a card via removing the first card from the cardPile and appending it to drawnCards. It also returns this drawnCard to be used by the games we will be creating in just a moment. 

Now that we have a good idea of how the helper model works, lets begin programming the games themselves!

# Programming Tic-Tac-Toe
---

## Model

```swift
import SwiftUI

class TicTacToeGame: ObservableObject{
    @Published var board: [[String]] = Array(repeating: Array(repeating: "", count: 3), count: 3)
    @Published var xTurn = true
    @Published var gameEnd = false
    @Published var infoText: String = "Player 1's Turn!"

    func checkWin(player: Int) -> (Bool,String) {
        // Check rows
        for row in 0..<3 {
            if board[row][0] != "" && board[row][0] == board[row][1] && board[row][1] == board[row][2] {
                return (true,"Player \(player) wins on row \(row + 1)!")
            }
        }

        // Check columns
        for col in 0..<3 {
            if board[0][col] != "" && board[0][col] == board[1][col] && board[1][col] == board[2][col] {
                return (true,"Player \(player) wins on column \(col + 1)!")
            }
        }

        // Check diagonals
        if board[0][0] != "" && board[0][0] == board[1][1] && board[1][1] == board[2][2] {
            return (true,"Player \(player) wins on the main diagonal!")
        }

        if board[0][2] != "" && board[0][2] == board[1][1] && board[1][1] == board[2][0] {
            return (true,"Player \(player) wins on the anti-diagonal!")
        }
        
        let isBoardFull = !board.flatMap { $0 }.contains("")
        
        if isBoardFull{
            return(true,"Tie Game! No Winners")
        }
        
        if player == 1{
            return (false,"Player \(player + 1)'s Turn!")
        } else {
            return (false,"Player \(player - 1)'s Turn!")
        }
    }

    
    func resetGame(){
        board = Array(repeating: Array(repeating: "", count: 3), count: 3)
        infoText = "Player 1's Turn!"
        xTurn = true
        gameEnd = false
    }
    
}
```
The model for Tic-Tac-Toe is very simple, having only four variables and two functions. We have a variable board which is an array of an array of strings, which is populated to simulate the three by three grid of the board. It starts up as empty when created. The boolean variable xTurn is to keep track of whether X's or O's are playing. The boolean gameEnd variable is there to keep track of if someone has one the game or if there is a tie. Finally, the variable infoText is used to display messages to the players indicating what is going on in the game.

```swift
    @Published var board: [[String]] = Array(repeating: Array(repeating: "", count: 3), count: 3)
    @Published var xTurn = true
    @Published var gameEnd = false
    @Published var infoText: String = "Player 1's Turn!"
```
The checkWin function is where the majority of the game logic is found. It takes a parameter of an int to determine which player's turn it is, and returns a tuple of a boolean, which indicates whether the game is over or not, and a string, which is what the game will display to the users. The board first checks to see if any column, row, or diagonal has three in a row, and if does, returns true and a string saying which player won and how they won. If none of these cases are true, then it checks to see if the board is filled up, and if so, calls a draw. Otherwise, the game continues and the string returns that it is the next player's turn.

```swift
  func checkWin(player: Int) -> (Bool,String) {
        // Check rows
        for row in 0..<3 {
            if board[row][0] != "" && board[row][0] == board[row][1] && board[row][1] == board[row][2] {
                return (true,"Player \(player) wins on row \(row + 1)!")
            }
        }

        // Check columns
        for col in 0..<3 {
            if board[0][col] != "" && board[0][col] == board[1][col] && board[1][col] == board[2][col] {
                return (true,"Player \(player) wins on column \(col + 1)!")
            }
        }

        // Check diagonals
        if board[0][0] != "" && board[0][0] == board[1][1] && board[1][1] == board[2][2] {
            return (true,"Player \(player) wins on the main diagonal!")
        }

        if board[0][2] != "" && board[0][2] == board[1][1] && board[1][1] == board[2][0] {
            return (true,"Player \(player) wins on the anti-diagonal!")
        }
        
        let isBoardFull = !board.flatMap { $0 }.contains("")
        
        if isBoardFull{
            return(true,"Tie Game! No Winners")
        }
        
        if player == 1{
            return (false,"Player \(player + 1)'s Turn!")
        } else {
            return (false,"Player \(player - 1)'s Turn!")
        }
    }
```

The reset game function is also quite simple. It simply changes the variables so that the board becomes empty, gameEnd is false, xTurn is true, and infoText displays that it's the first player's turn.

```swift
 func resetGame(){
        board = Array(repeating: Array(repeating: "", count: 3), count: 3)
        infoText = "Player 1's Turn!"
        xTurn = true
        gameEnd = false
    }
```

## View

```swift
import SwiftUI

struct TicTacToeView: View {
    @EnvironmentObject var ticTacToe: TicTacToeGame
    @Environment(\.dismiss) private var dismiss // Use dismiss for NavigationStack
    
    func handleTap(row: Int, col: Int) {
        if ticTacToe.board[row][col] == "" && !ticTacToe.gameEnd {
            if ticTacToe.xTurn {
                ticTacToe.board[row][col] = "X"
                (ticTacToe.gameEnd, ticTacToe.infoText) = ticTacToe.checkWin(player: 1)
            } else {
                ticTacToe.board[row][col] = "O"
                (ticTacToe.gameEnd, ticTacToe.infoText) = ticTacToe.checkWin(player: 2)
            }
            ticTacToe.xTurn.toggle()
        }
    }
    
    var body: some View {
        ZStack {
            Color.black.ignoresSafeArea()
            
            VStack(spacing: 20) {
                Spacer()
                Text(ticTacToe.infoText)
                    .font(.title)
                    .foregroundColor(.red)
                    .padding(.top, 20)
                
                ForEach(0..<3, id: \.self) { row in
                    HStack(spacing: 8) {
                        ForEach(0..<3, id: \.self) { col in
                            ZStack {
                                RoundedRectangle(cornerRadius: 12)
                                    .stroke(Color.red, lineWidth: 3)
                                    .background(RoundedRectangle(cornerRadius: 12).fill(Color.black))
                                    .frame(width: 90, height: 90)
                                
                                Text(ticTacToe.board[row][col])
                                    .font(.system(size: 48, weight: .bold))
                                    .foregroundColor(ticTacToe.board[row][col] == "X" ? .red : .white)
                            }
                            .onTapGesture {
                                handleTap(row: row, col: col)
                            }
                        }
                    }
                }
                
                Group {
                    if ticTacToe.gameEnd {
                        Button(action: {
                            ticTacToe.resetGame()
                        }) {
                            Text("Play Again")
                                .foregroundColor(.black)
                                .fontWeight(.bold)
                                .padding(.horizontal, 30)
                                .padding(.vertical, 12)
                                .background(Color.red)
                                .cornerRadius(10)
                                .shadow(radius: 10)
                        }
                    } else {
                        Color.clear.frame(height: 44)
                    }
                }
                .padding(.top, 20)
                
                Spacer()
            }
            .padding()
        }.navigationBarBackButtonHidden(true)
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Button(action: {
                        dismiss()
                    }) {
                        HStack(spacing: 6) {
                            Image(systemName: "arrow.backward.circle.fill")
                                .font(.system(size: 24))
                                .foregroundColor(.red)
                            Text("Back")
                                .foregroundColor(.red)
                                .font(.headline)
                                .fontWeight(.bold)
                        }
                        .padding(.vertical, 6)
                        .padding(.horizontal, 12)
                        .background(Color.black)
                        .cornerRadius(12)
                        .shadow(color: .red.opacity(0.4), radius: 6, x: 0, y: 3)
                    }
                }
            }

    }
    
} 


struct TicTacToeView_Previews: PreviewProvider {
    static var previews: some View {
        TicTacToeView().environmentObject(TicTacToeGame())
    }
}
```

The view is mostly just visual stuff to display the board, but there is some things special to note. The function handle tap is used every time a player takes their turn on the grid. If the space is empty, the spot in the board array is filled with a respective X or O, and then is displayed on the screen. It then calls the check win function to see if the game is over. Finally, it toggles whose turn it is.

```swift
 func handleTap(row: Int, col: Int) {
        if ticTacToe.board[row][col] == "" && !ticTacToe.gameEnd {
            if ticTacToe.xTurn {
                ticTacToe.board[row][col] = "X"
                (ticTacToe.gameEnd, ticTacToe.infoText) = ticTacToe.checkWin(player: 1)
            } else {
                ticTacToe.board[row][col] = "O"
                (ticTacToe.gameEnd, ticTacToe.infoText) = ticTacToe.checkWin(player: 2)
            }
            ticTacToe.xTurn.toggle()
        }
    }
```

The other special thing to note here is this group:

```swift
   Group {
                    if ticTacToe.gameEnd {
                        Button(action: {
                            ticTacToe.resetGame()
                        }) {
                            Text("Play Again")
                                .foregroundColor(.black)
                                .fontWeight(.bold)
                                .padding(.horizontal, 30)
                                .padding(.vertical, 12)
                                .background(Color.red)
                                .cornerRadius(10)
                                .shadow(radius: 10)
                        }
                    } else {
                        Color.clear.frame(height: 44)
                    }
                }
```

This group either displays a play again button, which calls reset game, or holds empty space. This was done in order to make sure that when the play again button appeared upon game end, it wouldn't move around everything else displayed on the screen.


# Programming War
---

## Model

```swift
import SwiftUI

class WarGame: ObservableObject {
    @Published var playerOneDeck: [Card]
    @Published var playerTwoDeck: [Card]
    @Published var p1Card: Card?
    @Published var p2Card: Card?
    @Published var centerString: String
    @Published var cardsForGrabs: [Card]
    @Published var gameOver: Bool
    
    enum drawOutcome {
        case p1
        case p2
        case tie
    }
    
    init() {
        let deck: Deck = Deck()
        deck.populate()
        let playerDecks = deck.deal(playerCount: 2, cardCount: 26)
        playerOneDeck = playerDecks[0]
        playerTwoDeck = playerDecks[1]
        centerString = ""
        p1Card = nil
        p2Card = nil
        cardsForGrabs = []
        gameOver = false
    }
    
    func resetGame() {
        let deck: Deck = Deck()
        deck.populate()
        let playerDecks = deck.deal(playerCount: 2, cardCount: 26)
        playerOneDeck = playerDecks[0]
        playerTwoDeck = playerDecks[1]
        centerString = ""
        p1Card = nil
        p2Card = nil
        cardsForGrabs = []
        gameOver = false
    }
    
    func compareCards() -> drawOutcome {
        cardsForGrabs.append(p1Card!)
        cardsForGrabs.append(p2Card!)
        if p1Card! > p2Card! {
            centerString = "Your card is higher, you win the cards!"
            playerOneDeck.append(contentsOf: cardsForGrabs)
            cardsForGrabs.removeAll()
            return drawOutcome.p1
        } else if p2Card! > p1Card! {
            centerString = "Your card is lower, you lose the cards!"
            playerTwoDeck.append(contentsOf: cardsForGrabs)
            cardsForGrabs.removeAll()
            return drawOutcome.p2
        } else{
            centerString = "WAR! Flip Again!"
            return drawOutcome.tie
        }
    }  
}
```

The war model is fairly simple. First, we have the following instance variables:

* playerOneDeck: Player 1's deck of cards for the game
* playerTwoDeck: Player 2's deck of cards for the game
* p1Card: The card played by player 1 in a given round
* p2Card: The card played by player 2 in a given round
* centerString: The string shown to the user in the center of the screen. This servers as a message indicating the status of a given round
* cardsForGrabs: An array of Card structs that represent the cards up for grabs in a given round. Usually this is simply 2 cards (your card and the opponents), but in situations where there is a war it may be more
* gameOver: A boolean indicating that the game has concluded and one player has obtained all the cards
* drawOutcome: An enum representing who was one the given round (p1, p2, tie - in the event of a war)

```swift
    init() {
        let deck: Deck = Deck()
        deck.populate()
        let playerDecks = deck.deal(playerCount: 2, cardCount: 26)
        playerOneDeck = playerDecks[0]
        playerTwoDeck = playerDecks[1]
        centerString = ""
        p1Card = nil
        p2Card = nil
        cardsForGrabs = []
        gameOver = false
    }
    
    func resetGame() {
        let deck: Deck = Deck()
        deck.populate()
        let playerDecks = deck.deal(playerCount: 2, cardCount: 26)
        playerOneDeck = playerDecks[0]
        playerTwoDeck = playerDecks[1]
        centerString = ""
        p1Card = nil
        p2Card = nil
        cardsForGrabs = []
        gameOver = false
    }
```

Init and resetGame are identical, which is intended since upon playing the game we want to reinitialize all attributes of the game while preserving the same instance. In these methods we set the initial state of the game such as creating the deck, dealing 26 cards to each player (since we are splitting the deck in half), and assigning the split decks to each player. The rest of the assignments here should be fairly straightforward, as we are simply beginning the game in a known default state where nothing has occurred yet.

```swift
    func compareCards() -> drawOutcome {
        cardsForGrabs.append(p1Card!)
        cardsForGrabs.append(p2Card!)
        if p1Card! > p2Card! {
            centerString = "Your card is higher, you win the cards!"
            playerOneDeck.append(contentsOf: cardsForGrabs)
            cardsForGrabs.removeAll()
            return drawOutcome.p1
        } else if p2Card! > p1Card! {
            centerString = "Your card is lower, you lose the cards!"
            playerTwoDeck.append(contentsOf: cardsForGrabs)
            cardsForGrabs.removeAll()
            return drawOutcome.p2
        } else{
            centerString = "WAR! Flip Again!"
            return drawOutcome.tie
        }
    }  
}
```

The compareCards method is the real meat and potatoes of the war game. This is what determines who was won the round, and who the cardsForGrabs should go to. First, both of the player's cards are added to the cardsForGrabs array. Then, we compare if player 1's card is greater than player 2's, or vice-versa. If there is a winner for the round, we set centerString to a message indicating the winner, remove the cards from cardsForGrabs, and add them to the appropriate players deck (on the bottom) before finally returing the outcome via the drawOutcome enum. If there is no winner, a war has occured! No one gets the cards, and instead we prompt the user to flip again before deciding the next result. Then, we return drawOutcome.tie to indicate a tie for the round and leave cardsForGrabs as is for the next round (so that the winner will get the all of the cards involved in the war).

## View

The view is best described via comments within the file itself:

```swift
import SwiftUI

struct WarView: View {
    @EnvironmentObject var warGame: WarGame
    @Environment(\.dismiss) private var dismiss // Use dismiss for NavigationStack
    @State private var cardPosition: CGFloat = 0 // Position of the cards (0 = center, negative = top, positive = bottom)
    @State private var isAnimating = false // To track whether the animation is in progress
    @State private var flipComplete = false // To track whether the card flip is complete
    @State private var moveComplete = false // To track whether the movement animation is complete

    var body: some View {
        ZStack {
            Image("felt-background")
                .resizable()
                .scaledToFill()
                .ignoresSafeArea()

            VStack {
                HStack {
                    Image(warGame.playerTwoDeck.count > 0 ? "back07" : "").resizable()
                        .scaledToFit()
                        .scaleEffect(0.8)
                    Text("Cards left: \(warGame.playerTwoDeck.count)").foregroundColor(.yellow)
                }
                
                // Player 2 Card: Flip animation and move
                Image(warGame.p2Card == nil || !flipComplete ? "" : warGame.p2Card!.model) // Show image after flip
                    .resizable()
                    .scaledToFit()
                    .scaleEffect(0.8)
                    .offset(y: cardPosition) // Move card based on position state
                    .animation(isAnimating && !moveComplete ? .easeInOut(duration: 1) : nil, value: cardPosition) // Apply movement animation
                    .zIndex(0)
                
                Text(warGame.centerString).foregroundColor(.yellow)
                    .zIndex(1)
                
                // Player 1 Card: Flip animation and move
                Image(warGame.p1Card == nil || !flipComplete ? "" : warGame.p1Card!.model) // Show image after flip
                    .resizable()
                    .scaledToFit()
                    .scaleEffect(0.8)
                    .offset(y: cardPosition) // Move card based on position state
                    .animation(isAnimating && !moveComplete ? .easeInOut(duration: 1) : nil, value: cardPosition) // Apply movement animation
                    .zIndex(0)
                
                HStack {
                    Text("Cards left: \(warGame.playerOneDeck.count)").foregroundColor(.yellow)
                    Image(warGame.playerOneDeck.count > 0 ? "back05" : "").resizable()
                        .scaledToFit()
                        .scaleEffect(0.8)
                }
                .onTapGesture {
                    if(!warGame.gameOver){
                        if !isAnimating { // Only allow taps when not animating
                            if warGame.playerOneDeck.count > 0 {
                                warGame.p1Card = warGame.playerOneDeck.removeFirst()
                                if warGame.playerTwoDeck.count > 0 {
                                    warGame.p2Card = warGame.playerTwoDeck.removeFirst()
                                    let outcome = warGame.compareCards()
                                    
                                    // Immediately show the image and start the flip
                                    flipComplete = false
                                    isAnimating = true
                                    
                                    // Wait for a very brief moment (to let the state update) before flipping
                                    DispatchQueue.main.asyncAfter(deadline: .now() + 0.05) {
                                        flipComplete = true // Immediately set flipComplete to true after a brief delay
                                        
                                        // Now the cards are flipped and updated, proceed to move them
                                        DispatchQueue.main.asyncAfter(deadline: .now() + 0.2) {
                                            // Based on outcome, move the cards
                                            if outcome == .p1 {
                                                cardPosition = 100 // Move to bottom if Player 1 wins
                                            } else if outcome == .p2 {
                                                cardPosition = -100 // Move to top if Player 2 wins
                                            }
                                            
                                            // After the movement, hide the card image and reset position instantly to the center
                                            DispatchQueue.main.asyncAfter(deadline: .now() + 1) {
                                                // Set the image to empty (disappear)
                                                
                                                warGame.p1Card = nil
                                                
                                                warGame.p2Card = nil
                                                
                                                
                                                // Reset the position to the center instantly (no animation)
                                                cardPosition = 0
                                                
                                                // End the animation so the cards stay at the top/bottom and disappear
                                                isAnimating = false
                                            }
                                        }
                                    }
                                    
                                    // Update the center string based on the game state
                                    if warGame.playerTwoDeck.isEmpty {
                                        warGame.gameOver = true
                                        warGame.centerString = "GAME OVER! You win!"
                                    } else if warGame.playerOneDeck.isEmpty {
                                        warGame.gameOver = true
                                        warGame.centerString = "GAME OVER! You lose!"
                                    }
                                }
                            }
                        }
                    }
                }
                
                // Play Again Button (only visible if the game is over)
                if warGame.gameOver {
                    Button(action: {
                        // Reset the game
                        warGame.resetGame() // Implement this method in WarGame to reset the game
                        warGame.gameOver = false
                        warGame.centerString = "Play Again!"
                        cardPosition = 0 // Reset card position to center
                        flipComplete = false
                        isAnimating = false
                        moveComplete = false
                    }) {
                        Text("Play Again")
                            .font(.title)
                            .fontWeight(.bold)
                            .foregroundColor(.blue)
                            .padding()
                            .background(Color.white)
                            .cornerRadius(10)
                            .shadow(radius: 5)
                    }
                    .padding(.top, 50)
                }
            }
        }
        .navigationBarBackButtonHidden(true) // Hide the default back button
        .navigationBarItems(leading:
            Button(action: {
                dismiss() // Use dismiss() method from Environment to pop the view
            }) {
                HStack {
                    Image(systemName: "arrow.left.circle.fill") // Custom back icon
                        .font(.title)
                        .foregroundColor(.white)
                    Text("Back")
                        .fontWeight(.bold)
                        .foregroundColor(.white)
                }
            }
        )
    }
}

struct WarView_Previews: PreviewProvider {
    static var previews: some View {
        // Initialize the GameState and pass it via environmentObject
        WarView().environmentObject(WarGame())
    }
}
```

# Programming Crazy 8's
---

## Model

```swift
import SwiftUI

class Crazy8Game: ObservableObject {
    @Published var numPlayers: Int = 4
    @Published var playerTurn: Int = 0
    @Published var drawPile: Deck
    @Published var discardPile: [Card] = []
    @Published var playerHands: [[Card]] = []
    @Published var message: String
    @Published var roundIsOver: Bool
    @Published var eventCard: Bool = false
    @Published var reversed: Bool = false
    
    init(numPlayers: Int) {
        self.roundIsOver = false
        self.numPlayers = numPlayers
        self.playerTurn = 0
        self.drawPile = Deck() // a new shuffled deck
        message = "Your Turn!"
        startGame()
    }
    
    func startGame() {
        // deal 7 cards to each player
        playerHands = drawPile.deal(playerCount: numPlayers, cardCount: 7)
        
        // start the discard pile with a single card
        if let startingCard = drawPile.draw() {
            discardPile.append(startingCard)
        }
    }
    
    func resetGame() {
        self.roundIsOver = false
        self.numPlayers = numPlayers
        self.playerTurn = 0
        self.drawPile = Deck() // a new shuffled deck
        message = "Your Turn!"
        startGame()
    }
    
    func drawCard(playerIndex: Int, numCards: Int) {
        var drawSuccessful: Bool = false
        if !roundIsOver {
            for _ in 0..<numCards {
                if let drawnCard = drawPile.draw() {
                    playerHands[playerIndex].append(drawnCard)
                    
                    if playerIndex == 0 {
                        message = "You drew \(numCards) card(s)"
                    }
                    else {
                        message = "Bot \(playerTurn) drew \(numCards) card(s)."
                    }
                    drawSuccessful = true
                }
                else {
                    message = "Cannot draw card"
                }
            }
            if drawSuccessful {
                nextTurn()
            }
        }
    }
    
    func playCard(playerIndex: Int, card: Card) {
        if !roundIsOver {
            if playerTurn != 0 {
                message = "It is not your turn!"
                return
            }
            
            // basic logic for playing a card
            if card.suit == discardPile.last?.suit || card.rank == discardPile.last?.rank || card.rank == "8" && playerIndex == playerTurn  {
                // remove the card from the player's hand
                playerHands[playerIndex].removeAll {$0 == card}
                discardPile.append(card)
                
                if card.rank == "8" {
                    message = "You're feeling crazy!"
                }
                else if card.rank == "2" {
                    message = "You played a draw 2!"
                    eventCard = true
                }
                else if card.rank == "J" {
                    message = "You played a skip!"
                    eventCard = true
                }
                else if card.rank == "Q" && card.suit == "spades" {
                    message = "You played the Queen of Spades!"
                    eventCard = true
                }
                else if card.rank == "K" {
                    message = "You played a reverse!"
                    reversed = !reversed
                }
                else {
                    message = "You played \(card.rank) of \(card.suit)"
                }
                nextTurn()
            }
            else {
                message = "Invalid Play!"
            }
        }
    }
    
    func botPlayTurn() {
        if !roundIsOver {
            // check for if there are any valid cards to play
            var validCardFound = false
            
            for i in 0..<playerHands[playerTurn].count {
                let card = playerHands[playerTurn][i] // the card the bot is looking at
                
                if card.suit == discardPile.last?.suit || card.rank == discardPile.last?.rank {
                    validCardFound = true
                    if card.rank == "2" {
                        message = "Bot \(playerTurn) played a draw 2!"
                        eventCard = true
                    }
                    else if card.rank == "J" {
                        message = "Bot \(playerTurn) played a skip!"
                        eventCard = true
                    }
                    else if card.rank == "Q" && card.suit == "spades" {
                        message = "Bot \(playerTurn) played the Queen of Spades!"
                        eventCard = true
                    }
                    else if card.rank == "K" {
                        message = "Bot \(playerTurn) played a reverse!"
                        reversed = !reversed
                    }
                    else {
                        message = "Bot \(playerTurn) played \(card.rank) of \(card.suit)"
                    }
                }
                else if card.rank == "8" {
                    validCardFound = true
                    message = "Bot \(playerTurn) is feeling crazy!"
                }
                
                if validCardFound {
                    // play the card
                    playerHands[playerTurn].remove(at: i)
                    discardPile.append(card)
                    break
                }
            }
            
            if !validCardFound {
                drawCard(playerIndex: playerTurn, numCards: 1)
            }
            else {
                nextTurn()
            }
        }
    }
    
    func nextTurn() {
        checkRoundStatus()
        
        playerTurn = reversed ? (playerTurn + 3) % numPlayers : (playerTurn + 1) % numPlayers
        
        print(discardPile.last!)
        
        if eventCard{
            let lastCard = discardPile.last!.rank
            if lastCard == "2"{
                eventCard = false
                drawCard(playerIndex: playerTurn, numCards: 2)
                return
            }
            else if lastCard == "J"{
                eventCard = false
                playerTurn = reversed ? (playerTurn + 3) % numPlayers : (playerTurn + 1) % numPlayers
            }
            else if lastCard == "Q"{
                eventCard = false
                drawCard(playerIndex: playerTurn, numCards: 5)
                return
            }
        }
        // let bots play after the player's turn
        if playerTurn >= 1 {
            DispatchQueue.main.asyncAfter(deadline: .now() + 1.5) {
                self.botPlayTurn()  // Pass the function as a closure
            }
        }
        
        if playerTurn == 0 {
            message = "Your Turn!"
        }
    }

    func checkRoundStatus() {
        // check if any player has no cards left
        if playerHands.contains(where: { $0.isEmpty }) {
            roundIsOver = true
            if playerTurn == 0 {
                message = "You win the round!"
            }
            else {
                message = "Bot \(playerTurn) has won the round!"
            }
            return
        }
        
        // check if the draw pile is empty and no one can make a valid move
        if drawPile.cardPile.isEmpty {
            drawPile.cardPile = discardPile.shuffled()
            
            // start the discard pile with a single card
            if let startingCard = drawPile.draw() {
                discardPile.append(startingCard)
            }
            return
        }
        
        roundIsOver = false
    }
}
```

Crazy8Game has the following instance variables:

numPlayers: An integer representing the number of players in the game. For our purposes this will always be 4
playerTurn: An integer representing who's turn it is in the game. This is used as an index for the different playerHands, so it starts at 0
drawPile: A Deck instance representing the drawPile to pick up cards from for the game
discardPile: An array of Card structs representing the discarded cards from the players as the game progresses. This will be reshuffled and become the new draw pile if drawPile becomes empty.
playerHands: A 2-dimensional array of Card structs used for each player to represent the cards each player has in their hand
message: A string representing the message we wish to display to the user on the screen indicating the status of the game. 
roundIsOver: A boolean indicating that the current round of the game is over
eventCard: A boolean indicating that a special card has been played.
reversed: A boolean indicating the direction of play, which can be reversed by the Jack

```swift
    init(numPlayers: Int) {
        self.roundIsOver = false
        self.numPlayers = numPlayers
        self.playerTurn = 0
        self.drawPile = Deck() // a new shuffled deck
        message = "Your Turn!"
        startGame()
    }
    
    func startGame() {
        // deal 7 cards to each player
        playerHands = drawPile.deal(playerCount: numPlayers, cardCount: 7)
        
        // start the discard pile with a single card
        if let startingCard = drawPile.draw() {
            discardPile.append(startingCard)
        }
    }

    func resetGame() {
        self.roundIsOver = false
        self.numPlayers = numPlayers
        self.playerTurn = 0
        self.drawPile = Deck() // a new shuffled deck
        message = "Your Turn!"
        startGame()
    }
```

The constructor for Crazy8Game is fairly simple. It receives the number of players (which in our case will always be 4), and sets defaults for the rest of the game variables. The message is initially set to "Your Turn!" since the playerTurn always starts at 0, representing the user. roundIsOver is set to false (since the game is about to start), and the drawPile is set to a new shuffled Deck. After this, `startGame()` is called. The `resetGame()` method is the same as the constructor, allowing for multiple rounds to played using the same Crazy8Game instance.

The `startGame()` method deals 7 cards to each player in the match and assigns the result of the operating to playerHands. Since Crazy 8's must start with one card in the discard pile, a card is drawn from the deck and appended to the discardPile before play can commence.

```swift
    func drawCard(playerIndex: Int, numCards: Int) {
        var drawSuccessful: Bool = false
        if !roundIsOver {
            for _ in 0..<numCards {
                if let drawnCard = drawPile.draw() {
                    playerHands[playerIndex].append(drawnCard)
                    
                    if playerIndex == 0 {
                        message = "You drew \(numCards) card(s)"
                    }
                    else {
                        message = "Bot \(playerTurn) drew \(numCards) card(s)."
                    }
                    drawSuccessful = true
                }
                else {
                    message = "Cannot draw card"
                }
            }
            if drawSuccessful {
                nextTurn()
            }
        }
    }
```

The `drawCard(playerIndex: Int, numCards: Int)` method takes two parameters: playerIndex and numCards. `playerIndex` represents the index for the given player in the playerHands array, with 0 representing the user and the rest representing the bots. `numCards` is the number of cards the player should draw. This will typically be 1, but in cases where a draw 2 (any 2 in the deck) or draw 5 (the queen of spades) is played, it will also be able to accommodate those. Inside the method we set a boolean named drawSuccessful to false, which is used at the end of the method to ensure we only progress to the next turn if drawing the cards was successful. Before drawing a card, we first check that the round is not over. This prevents the user from drawing a card after the round is complete when they are sitting on the play again screen. If the round is in progress, we simply loop for the number of cards to draw and add the cards to the appropriate player's hand. Notice how we also set the message depending upon whether it is a player drawing the cards or a bot. This makes the game feel more personalized, but if desired you can simplify the logic to refer to everyone in the game as "Player" along with the appropriate player index. 

```swift
    func playCard(playerIndex: Int, card: Card) {
        if !roundIsOver {
            if playerTurn != 0 {
                message = "It is not your turn!"
                return
            }
            
            // basic logic for playing a card
            if card.suit == discardPile.last?.suit || card.rank == discardPile.last?.rank || card.rank == "8" && playerIndex == playerTurn  {
                // remove the card from the player's hand
                playerHands[playerIndex].removeAll {$0 == card}
                discardPile.append(card)
                
                if card.rank == "8" {
                    message = "You're feeling crazy!"
                }
                else if card.rank == "2" {
                    message = "You played a draw 2!"
                    eventCard = true
                }
                else if card.rank == "J" {
                    message = "You played a skip!"
                    eventCard = true
                }
                else if card.rank == "Q" && card.suit == "spades" {
                    message = "You played the Queen of Spades!"
                    eventCard = true
                }
                else if card.rank == "K" {
                    message = "You played a reverse!"
                    reversed = !reversed
                }
                else {
                    message = "You played \(card.rank) of \(card.suit)"
                }
                nextTurn()
            }
            else {
                message = "Invalid Play!"
            }
        }
    }
```

The `playCard(playerIndex: Int, card: Card)` method is what allows the user to play a card in the game. It takes the player index and the card that the player wishes to play. Inside, we ensure that the round is not over before attempting to play a card so that the user cannot play cards while on the play again screen. Our implementation restricts playCard to only being usable for the player (index 0), but in the future it could be expanded to allow handling for multiple users to use the same method. However, since we only have 1 player with the rest being bots this logic works nicely for us. Next, we check that the card attempting to be played conforms to the rules of the game. These rules for Crazy 8's are fairly simple: cards played must either be the same suit or rank as the card before them. 8's are "crazy" or "wilds" and are allowed to be played in any use case. There are some special cards as well which can be reasoned through via observing the logic for them above. If the card is valid we set the message as well as special variables such as reversed and eventCard based on the type of card that was played. We remove that card from the player's hand using a closure (this is why we needed card to conform to ==), and add the card to the discardPile before progressing to the next turn.

```swift
    func botPlayTurn() {
        if !roundIsOver {
            // check for if there are any valid cards to play
            var validCardFound = false
            
            for i in 0..<playerHands[playerTurn].count {
                let card = playerHands[playerTurn][i] // the card the bot is looking at
                
                if card.suit == discardPile.last?.suit || card.rank == discardPile.last?.rank {
                    validCardFound = true
                    if card.rank == "2" {
                        message = "Bot \(playerTurn) played a draw 2!"
                        eventCard = true
                    }
                    else if card.rank == "J" {
                        message = "Bot \(playerTurn) played a skip!"
                        eventCard = true
                    }
                    else if card.rank == "Q" && card.suit == "spades" {
                        message = "Bot \(playerTurn) played the Queen of Spades!"
                        eventCard = true
                    }
                    else if card.rank == "K" {
                        message = "Bot \(playerTurn) played a reverse!"
                        reversed = !reversed
                    }
                    else {
                        message = "Bot \(playerTurn) played \(card.rank) of \(card.suit)"
                    }
                }
                else if card.rank == "8" {
                    validCardFound = true
                    message = "Bot \(playerTurn) is feeling crazy!"
                }
                
                if validCardFound {
                    // play the card
                    playerHands[playerTurn].remove(at: i)
                    discardPile.append(card)
                    break
                }
            }
            
            if !validCardFound {
                drawCard(playerIndex: playerTurn, numCards: 1)
            }
            else {
                nextTurn()
            }
        }
    }
```

The `botPlayTurn()` method is what handles the turns of the bots. First, we check if the round is over. Like before, this prevents the bots from playing after the round completes and the user is sitting on the play again screen. We then set a boolean named validCardFound to false, which indicates if the bot has found a playable card in their hand. By looping through the cards in the bot's hand, we search for a valid card that the bot can play. This will prioritize finding cards of the same suit or rank, and as a last resort will play the crazy 8 to avoid drawing a card, mimicking typical player behavior. If a valid card is found we play it, otherwise we simply draw a card. Since drawCard already progresses to the next turn, we want to ensure that we only call `nextTurn` within this method if we are not drawing a card and are instead playing one.

```swift
    func nextTurn() {
        checkRoundStatus()
        
        playerTurn = reversed ? (playerTurn + 3) % numPlayers : (playerTurn + 1) % numPlayers
        
        if eventCard{
            let lastCard = discardPile.last!.rank
            if lastCard == "2"{
                eventCard = false
                drawCard(playerIndex: playerTurn, numCards: 2)
                return
            }
            else if lastCard == "J"{
                eventCard = false
                playerTurn = reversed ? (playerTurn + 3) % numPlayers : (playerTurn + 1) % numPlayers
            }
            else if lastCard == "Q"{
                eventCard = false
                drawCard(playerIndex: playerTurn, numCards: 5)
                return
            }
        }
        // let bots play after the player's turn
        if playerTurn >= 1 {
            DispatchQueue.main.asyncAfter(deadline: .now() + 1.5) {
                self.botPlayTurn()  // Pass the function as a closure
            }
        }
        
        if playerTurn == 0 {
            message = "Your Turn!"
        }
    }
```

The `nextTurn()` method is fairly simple and is responsible for progressing to the next player's turn in the game. It also handles applying special cards to the game such as draw 2's, skips (jacks), and the draw 5 (queen of spades). The notable logic for this method is the following:

```swift
        // let bots play after the player's turn
        if playerTurn >= 1 {
            DispatchQueue.main.asyncAfter(deadline: .now() + 1.5) {
                self.botPlayTurn()  // Pass the function as a closure
            }
        }
```

This logic is the backbone of how the bots function. We check if `playerTurn` is greater than 0, and if so we know we are dealing with one of the bots. Then to make the game feel more realistic, we schedule a task to run 1.5 seconds after the current time. Since this will update the UI, we need to run these tasks on the main thread, which is done via `DispatchQueue.main`. The asyncAfter signals the task will run asynchronously 1.5 seconds after the current time. We pass to it a closure that calls the `botPlayTurn()` method, effectively making the bot take their turn 1.5 seconds after the player before the them. This is helpful for mimicking actual game flow and make it seem like the bots are thinking rather than the instantly playing or drawing a card.

```swift
    func checkRoundStatus() {
        // check if any player has no cards left
        if playerHands.contains(where: { $0.isEmpty }) {
            roundIsOver = true
            if playerTurn == 0 {
                message = "You win the round!"
            }
            else {
                message = "Bot \(playerTurn) has won the round!"
            }
            return
        }
        
        // check if the draw pile is empty and no one can make a valid move
        if drawPile.cardPile.isEmpty {
            drawPile.cardPile = discardPile.shuffled()
            
            // start the discard pile with a single card
            if let startingCard = drawPile.draw() {
                discardPile.append(startingCard)
            }
            return
        }
        
        roundIsOver = false
    }
```

The `checkRoundStatus()` method is extremely simple and serves the purpose of checking if a player has one the round, setting the appropriate message if so. It also checks if the draw pile is empty and no one can make a valid move, in which case it makes the discard pile the new draw pile and shuffles it. `roundIsOver` is set accordingly based on if a round winning condition (a player having no cards left) is reached.

## View 

The Crazy 8's view is best explained through the comments inside the file:

```swift
import SwiftUI

struct Crazy8View: View {
    @EnvironmentObject var game: Crazy8Game
    @State private var selectedCard: Card?
    @Environment(\.dismiss) private var dismiss // Use dismiss for NavigationStack
    
    // Helper function to get the image for the card model
    func getCardImage(for card: Card) -> String {
        return "\(card.suit)_\(card.rank)"
    }
    
    var body: some View {
        ZStack {
            Image("felt-background")
                .resizable()
                .scaledToFill()
                .ignoresSafeArea()
            
            VStack {
                ForEach(1..<game.playerHands.count, id: \.self) { i in
                    Text("Bot \(i): \(game.playerHands[i].count) cards")
                        .foregroundColor(.yellow)
                }
                Spacer()
                Text(game.message)
                    .foregroundColor(.yellow)
                HStack {
                    Button(action: {
                        if game.playerTurn != 0 {
                            game.message = "It is not your turn!"
                        }
                        else {
                            game.drawCard(playerIndex: game.playerTurn, numCards: 1)
                        }
                    }) {
                        Image("back05").resizable()
                            .scaledToFit()
                            .frame(width: 80, height: 120)
                    }
                    Image(game.discardPile.isEmpty ? "" : getCardImage(for: game.discardPile.last!)).resizable()
                        .scaledToFit()
                        .frame(width: 80, height: 120)
                }
                Spacer()
                Group {
                    if game.roundIsOver {
                        Button(action: {
                            game.resetGame()
                        }) {
                            Text("Play Again")
                                .foregroundColor(.black)
                                .fontWeight(.bold)
                                .padding(.horizontal, 30)
                                .padding(.vertical, 12)
                                .background(Color.red)
                                .cornerRadius(10)
                                .shadow(radius: 10)
                        }
                    } else {
                        Color.clear.frame(height: 44)
                    }
                }
                ScrollView(.horizontal) {
                    HStack {
                        ForEach(game.playerHands[0], id: \.self) { card in
                            Button(action: {
                                selectedCard = card
                            }) {
                                Image(getCardImage(for: card))
                                    .resizable()
                                    .scaledToFit()
                                    .frame(width: 80, height: 120)
                                    .overlay(
                                        // blue border when selected
                                        selectedCard == card ?
                                        RoundedRectangle(cornerRadius: 8)
                                            .stroke(Color.blue, lineWidth: 4) : nil
                                    )
                            }
                        }
                    }
                }
                .frame(width: 400.0, height: 100.0, alignment: .center)
                Button(action: {
                    if selectedCard != nil {
                        game.playCard(playerIndex: 0, card: selectedCard!)
                    }
                }) {
                    Text("Play Card")
                        .foregroundStyle(.yellow)
                }
                Spacer()
            }
        }
        .navigationBarBackButtonHidden(true) // Hide the default back button
        .navigationBarItems(leading:
            Button(action: {
                dismiss() // Use dismiss() method from Environment to pop the view
            }) {
                HStack {
                    Image(systemName: "arrow.left.circle.fill") // Custom back icon
                        .font(.title)
                        .foregroundColor(.white)
                    Text("Back")
                        .fontWeight(.bold)
                        .foregroundColor(.white)
                }
            }
        )
    }
}

struct Crazy8View_Previews: PreviewProvider {
    static var previews: some View {
        Crazy8View().environmentObject(Crazy8Game(numPlayers: 4))
    }
}

```

# Programing Content View
---

```swift
import SwiftUI
import GameKit

struct ContentView: View {
    
    @State private var isAuthenticated = false // Track authentication status
    
    var body: some View {
        NavigationStack {
            ZStack {
                // Background Image
                Image("title_screen")
                    .resizable()
                    .scaledToFill()
                    .ignoresSafeArea()
                
                // Overlay to darken the background image slightly for better text visibility
                Color.black.opacity(0.4)
                    .ignoresSafeArea()
                
                VStack {
                    // Title Text
                    Text("Card Games")
                        .font(.system(size: 44, weight: .bold, design: .rounded))
                        .foregroundColor(.white)
                        .shadow(radius: 10)
                        .padding(.top, 50) // Add some padding from the top
                    
                    Spacer()
                    
                    // Play War Button
                    NavigationLink(destination: WarView().environmentObject(WarGame())) {
                        Text("Play War")
                            .font(.title2)
                            .fontWeight(.bold)
                            .foregroundColor(.white)
                            .padding()
                            .frame(maxWidth: .infinity)
                            .background(
                                LinearGradient(
                                    gradient: Gradient(colors: [Color.red, Color.black]),
                                    startPoint: .leading,
                                    endPoint: .trailing
                                )
                            )
                            .cornerRadius(12)
                            .shadow(radius: 10)
                            .padding(.horizontal, 30)
                    }
                    
                    NavigationLink(destination: TicTacToeView().environmentObject(TicTacToeGame())) {
                        Text("Play Tic Tac Toe")
                            .font(.title2)
                            .fontWeight(.bold)
                            .foregroundColor(.white)
                            .padding()
                            .frame(maxWidth: .infinity)
                            .background(
                                LinearGradient(
                                    gradient: Gradient(colors: [Color.red, Color.black]),
                                    startPoint: .leading,
                                    endPoint: .trailing
                                )
                            )
                            .cornerRadius(12)
                            .shadow(radius: 10)
                            .padding(.horizontal, 30)
                    }
                    
                    NavigationLink(destination: Crazy8View().environmentObject(Crazy8Game(numPlayers: 4))) {
                        Text("Play Crazy 8's")
                            .font(.title2)
                            .fontWeight(.bold)
                            .foregroundColor(.white)
                            .padding()
                            .frame(maxWidth: .infinity)
                            .background(
                                LinearGradient(
                                    gradient: Gradient(colors: [Color.red, Color.black]),
                                    startPoint: .leading,
                                    endPoint: .trailing
                                )
                            )
                            .cornerRadius(12)
                            .shadow(radius: 10)
                            .padding(.horizontal, 30)
                    }
                    Spacer()
                }
                .padding()
            }
        }
        .onAppear {
            authenticatePlayer()
        }
    }

    // Authenticate the player with GameKit
    func authenticatePlayer() {
        GKLocalPlayer.local.authenticateHandler = { (viewController, error) in
            if let vc = viewController {
                // If authentication requires presenting a view controller, show it
                if let windowScene = UIApplication.shared.connectedScenes.first as? UIWindowScene {
                    if let rootVC = windowScene.windows.first?.rootViewController {
                        rootVC.present(vc, animated: true, completion: nil)
                    }
                }
            } else if GKLocalPlayer.local.isAuthenticated {
                // Player is authenticated, ready to use Game Center features
                self.isAuthenticated = true
                print("Player is authenticated")
            } else {
                // Handle authentication failure
                self.isAuthenticated = false
                print("Player authentication failed: \(error?.localizedDescription ?? "Unknown error")")
            }
        }
    }
}

struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
            .environmentObject(WarGame())  // Add your environment objects for testing
            .environmentObject(TicTacToeGame())  // Add environment objects for TicTacToe
            .environmentObject(Crazy8Game(numPlayers: 4))  // Add environment object for Crazy 8
    }
}
```

The content view is the entry point of the application. This is what the user will see as soon as they open the app, with the most important section being the navigation links to the other views for the app. The rest is simple styling that can be reasoned through by reading the comments in the view. Disregard the GameCenter logic, since we were sadly unsuccessful in being able to use GameCenter due to being locked out of the Apple Developer account.

# Conclusions
---

Through this tutorial you have learned to create 3 card/tabletop games of varying complexity. By creating a universal Card struct and Deck class, adding additional games besides the ones covered in this tutorial should be fairly straightforward. In the future, you may wish to add more elaborate animations, 3D models, or simply spruce up the application by scaffolding it out in a different way. An alternate approach that could be taken is to use SpriteKit alongside 3D models to lean in heavier towards tabletop games rather than 2D cards games. For this, I would look into abstracting the assets of the game and creating a reusable game table class to manage which pieces of the game can be manipulated by the players. You may also wish to create multiplayer games or games with achievements using GameKit, which is what we intended to utilize as well before we were roadblocked. To do this, the games may need restructuring and could all refer to a common file for authenticating GameCenter or progressing achievements in a reusable way rather than being specific to each game. Such abstractions could also be made with implementing online multiplayer via GameKit rather than using local multiplayer or bots. Apple has documentation for implementing such features through GameKit, but sadly since we were unable to make use of the kit due to lack of access to a developer account we are unable to give proper step-by-step procedure for alternatives for creating such a game.

# See Also
---

Since we were unable to use GameKit for the project, we didn't follow any other tutorials or instructions for creating our games. Here are some helpful links to things referenced in this tutorial as well as instructional sources we would've used if we were successful in implementing GameKit:

* [Overview of Game Center](https://developer.apple.com/help/app-store-connect/configure-game-center/overview-of-game-center)
* [Enabling and configuring Game Center](https://developer.apple.com/documentation/gamekit/enabling-and-configuring-game-center)
* [Xcode Install](https://apps.apple.com/us/app/xcode/id497799835?mt=12)
* [Xcode Support](https://developer.apple.com/support/xcode/)
* [Playing Card Assets](https://moxica.itch.io/casino-playing-cards)
* [Playing Card Suits Background](https://www.pinterest.com/pin/407998047468791892/)
* [Felt Poker Table Background](https://www.freepik.com/free-photos-vectors/poker-table-felt)
