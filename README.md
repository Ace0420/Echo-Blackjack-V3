# Echo Blackjack

A voice-controlled blackjack table for blind and visually impaired players. Part of the Echo games from Asa Hartz Games, free for the community.

It is built on the same core as Echo Dungeon and Echo Tactical Ops. You tap anywhere on the screen, wait for the chirp, and speak.

## How to Play
1. Open the game in Chrome or Edge, which have the best voice recognition.
2. Allow microphone access when asked.
3. Tap anywhere on the screen, wait for the rising chirp, and speak.
4. A falling chirp tells you the microphone has closed.

## The Table
- Six decks, shuffled fairly, with a fresh shoe when it runs low.
- The dealer stands on every 17.
- Blackjack pays three to two.
- Insurance is offered when the dealer shows an ace.
- You can split up to four hands. Split aces get one card each.
- You can double on your first two cards, including after a split.
- You can surrender your first two cards for half your bet back.

## Voice Commands
- "bet" and an amount, like "bet fifty". An amount on its own also works.
- "deal" starts a hand. On its own it repeats your last bet.
- "all in" bets everything.
- "hit", "stand", "double", "split", "surrender"
- "insurance yes" or "insurance no"
- "cards" tells you your hand. "dealer" tells you the dealer's card. "chips" tells you your money.
- "repeat" says the last thing again. "help" tells you what you can say right now.
- "new bankroll" starts over with 1000 chips.
- "hub" goes back to the Echo Hub. In the middle of a hand it asks you first.
- "donate" tells you how to support the games.

## Sharing a Phone
Save by name, with the same words as Echo Dungeon: "save Bob", "load Bob", "list saves", "new player", and "delete save Bob", which asks you to confirm.

Your chips are saved on your own device. Nothing is sent anywhere.

## Changing the Rules
The table rules are in Part 2 of `index.html`. Change a number and the whole table follows it.

## Requirements
- A modern web browser (Chrome or Edge recommended)
- Microphone access
- A secure (https) web address
