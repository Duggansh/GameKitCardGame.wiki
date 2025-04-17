# Setting Up the Cards and the Deck

As a basis for our card games, we created a general card struct as well as a general deck class in a file called CardModel.

## Card Struct
<img width="404" alt="Screenshot 2025-04-17 at 3 11 28 PM" src="https://github.com/user-attachments/assets/a3326dd2-44a5-4b14-9c76-4d869f7179a9" />

<img width="602" alt="Screenshot 2025-04-17 at 3 12 20 PM" src="https://github.com/user-attachments/assets/4cbbd95d-47ab-49ad-86c3-afa6acebe1f9" />
<img width="468" alt="Screenshot 2025-04-17 at 3 12 32 PM" src="https://github.com/user-attachments/assets/692dbcd7-212a-4e23-ac1a-4bd1961b29ae" />
<img width="376" alt="Screenshot 2025-04-17 at 3 12 41 PM" src="https://github.com/user-attachments/assets/33c58043-e2d0-41da-b18e-597fceec5903" />

## Deck Class
Our deck class contains three published variables as well as four functions that cover a lot of the logic of the deck found in most card games. For our variables, we have:
 * cardPile, which is an array of card structs that indicates the cards left in the deck
 * drawnCards, which is another array of card structs that indicates the cards removed from the deck after being drawn
 * endofDeck, which is a Boolean that is used to indicate when there are no more cards left in the cardPile

<img width="344" alt="Screenshot 2025-04-17 at 3 02 48 PM" src="https://github.com/user-attachments/assets/831e5715-e75a-41d1-a500-e2ee2e4df18f" />
<img width="288" alt="Screenshot 2025-04-17 at 3 08 34 PM" src="https://github.com/user-attachments/assets/17d43113-a514-47d7-a38a-890f80f2febb" />
<img width="597" alt="Screenshot 2025-04-17 at 3 08 47 PM" src="https://github.com/user-attachments/assets/a7ba0402-666a-401d-8ec2-754573d4f2c8" />

<img width="498" alt="Screenshot 2025-04-17 at 3 09 23 PM" src="https://github.com/user-attachments/assets/fa19df94-114a-4e07-9f35-3259aa53ba2d" />
<img width="293" alt="Screenshot 2025-04-17 at 3 09 36 PM" src="https://github.com/user-attachments/assets/b7c5229f-c9eb-407f-98f8-0991a0d92fa1" />
<img width="411" alt="Screenshot 2025-04-17 at 3 10 02 PM" src="https://github.com/user-attachments/assets/0865b07f-bc8a-4cb5-9fb4-c752fc12a19b" />
