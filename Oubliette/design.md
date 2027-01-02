<!--
SPDX-FileCopyrightText: 2026 John Colagioia <john@colagioia.net>

SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Design Notes

One of my long-term projects that I never seem to actually get around to touching involves resurrecting Elizabeth Magie's [**The Landlord's Game**](https://en.wikipedia.org/wiki/The_Landlord%27s_Game), the forerunner of the game that most of you know as [**Monopoly**](https://en.wikipedia.org/wiki/Monopoly_%28game%29), but which Magie designed to contrast unregulated markets (the version that you know) with [Georgism](https://en.wikipedia.org/wiki/Georgism), a proposed economic system where the government taxes everybody for sitting on and gate-keeping resources (primarily land - due to the age of the original idea - rather than taxing income or spending, to discourage centralized ownership of resources by making it too expensive to resell or rent unused resources.

This game doesn't do that.  But I also like to imagine what a modern **Landlord**-like game might look like with additional subsystems, especially the stranger systems people commonly use as house rules.  For example, a favorite classic addition to **Monopoly** in some circles involves replacing the Jail (where a player is sidelined for some length of time, which makes the game less engaging for everybody) with a roleplaying-like dungeon crawl, often using TSR's [**Dungeon!**](https://en.wikipedia.org/wiki/Dungeon!) board game.

This informal rule has some nice benefits, such as eliminating the stretches of the game where a player, due entirely to random chance, has nothing to do for three turns.  If that player doesn't have other things to attend to, then they can notice the loose grate in the Jail's floor and start exploring.

While I appreciate the broad concept, I never liked the *implementation* of the idea for a few reasons.

- Copies of **Dungeon!** don't come along often anymore, so very few people would even recognize the game, let alone having the ability to play it on demand.
- **Dungeon!** has a large board, making it inconvenient and unwieldy to use for an uncommon occurrence like Jail.
- The **Dungeon!** rules seam fairly complicated and mean to serve as a sort of insufficiently simplified "Dungeon Master," instead of blending quietly into a primary game.
- While I can justify thinking about **Monopoly** as preparation for an eventual return of **The Landlord's Game** (long fallen into the public domain), no Free Culture equivalent of **Dungeon!** exists.

Therefore, exit **Dungeon!** and enter...**Open Oubliette**.  The name, as mentioned at the start, indicates a dungeon only accessible through a single trap door in the ceiling, which neatly justifies the standalone game structure of a single entry/exit *and* the combined game that a **Landlord's Game** player can only access the space through the jail.

To pull this off, I wanted a game where we get the combat/treasure/event flow of a classic fantasy roleplaying game, but without the time spent making strategy decisions or resolving rules.  It should also needs a setup such that, if **Open Oubliette** (or **Oubliette**, informally) gets used as part of a larger game, it should have a convenient "checkpoint" that players also use as a winning condition.

The first problem resolves by simplifying fights to a single "round" and using cards to define the outcomes.

Since a Jail sentence consists of (a maximum of) three turns, we presumably want to solve the second problem with some goal that a player *can* reached, but might not, so that the time spent in the Oubliette might not always provide benefits.  If we assume that each roll (exactly like the main game) involves adding the values on two six-sided dice, that means we want something that takes somewhere in the neighborhood of twenty-one (three, times the most likely roll of seven) spaces.  For this prototype, that comes to twenty spaces (spaces along the perimeter of a six-by-six square), where one square---the Entrance or Exit space---notionally exists "inside" or "beneath" the jail of another game via that trap door in the ceiling.

For the prototype, the monsters come from all around the world to at least briefly celebrate a variety of cultures.

If it doesn't quite hold together in playing, feel free to file issues or pull requests at the game's [Codeberg repository](https://codeberg.org/jcolag/board-games/).

