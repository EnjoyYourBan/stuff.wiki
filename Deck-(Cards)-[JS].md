# Deck (Cards) **[JS]**

This is a simple Card Deck constructor class. You can create a deck object using the `new` constructor.

### Constructor
**Params**
bool `shuffle` - Rather or not the deck should be shuffled [default: `true`] 
### Get
returns an array of objects 
```js
[
   {suit: "spades", card: "A"},
   {suit: "clubs", card: 2},
   {suit: "diamonds", card: 3}
]
```

## Methods


### getRandom(bool);
**Params** 
bool `remove` - Remove the card from the objects deck after fetching [default: `true`]

**Returns**
a single card object

Example:
```js
const cards = new Deck();
console.log(cards.getRandom(false)); // Log a random card object to console without removing it.
```

### shuffle(); 
**Params** 
None

**Returns**
Shuffled array of card objects.

Example:
```js
const cards = new Deck(false); // Setting the flag to false disables shuffling on creation.
console.log(cards); // Will show an unshuffled deck of card objects.

cards.shuffle();

console.log(cards); // Will now show a shuffled deck of card objects.
```

### reset();
**Params**
bool `shuffle` - Rather or not the deck should be shuffled [default: `true`]

**Returns**
Array of card objects.

Example: 
```js
const cards = new Deck();

for (const i = 0; i>=15; i++) {
  console.log(cards.getRandom()); // Log 15 cards to console, and remove them
}

console.log(`There are ${cards.length} cards remaining in the deck.`); // Display to console how many cards are left

cards.reset(); // Reset the deck of cards to its original state.

console.log(`There is now ${cards.length} cards instead.`); // Log that there are again 52 cards in the deck.
```

### static getIndex()
**Params**
card `card` - The card value (`2, 3, 4, 5, 6, 7, 8, 9, 10, "J", "Q", "K", "A"`)

**Returns**
an Int that represents the cards value in the deck. 

Example:
```js
const cards = require("./cards.js");

cards.getIndex(2); // 0
cards.getIndex("A"); // 12
```

## Example Usage
```js
const Deck = require("./deck.js");

const Cards = new Deck(); // Returns a shuffled Array of objects that have both a card and suit property.

const card = Cards.getRandom(); // Gets a random card from the deck.

console.log(card.suit, card.card); // Logs the cards suit, and value on the card.

Cards.reset(false); // Reset the deck back to default, without shuffling.
```