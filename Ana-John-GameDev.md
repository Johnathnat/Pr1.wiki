# En Pisees Excellent Adventure (By Ana and John)

## Synopsis
The player is introduced to En Pisee who tells them a story where the player is a lone hero who slays a dragon to save a village.
The story is linear path with multiple options for the player with their own endings. The player must pick the correct options to avoid death and reach one of the endings.

## Features
1. Console-based adventure game: A player opens the game, text shows in the console describing the story and senarios they will encounter. The player then enters what they want to do into the console.
2. Multiple choices: The player will be presented with a number of choices. Items, and reactions to encounters. The player gets the choose what reaction they wish to take and what items they pick up.
3. Multiple endings: Depending upon the choices the player makes, they will get a different ending. If the player picks up a specific item, the ending will change. If the player makes specific choices, the ending will also change based upon said choices.
4. Quick time event boss fight: One of the encounters is a boss fight. To add an element of challenge along side picking the correct options to win, their choices will be timed. If the player does not make a selection in time, they will lose.
5. Held items that affect endings and options: As mentioned, the player's choices will affect the ending. This includes the items they select in game. In addition, certain items will present additional options for the player. If the player has not picked up those specific items, the choice will show but will not work. Encouraging replayability.
6. Multiple story paths: As mentioned, the player's decisions will affect what ending they get. If a player picks certain choices in the correct way, they will unlock a different ending. Additionally, some of the choices will affect the path of the story. One option derailing the story for humour, and another option affecting the boss encounter.

## Development

### Game presentation
The game is a text based adventure game. Due to the time limit and lack of experience making games, we thought a detailed text-based game would be best for us to develop. If we are able to develop a functioning game, we could look into possible visuals. One idea being using ASCII graphics instead of more detailed visuals. Tying into early, text-based games. 

<img align="left" src="https://user-images.githubusercontent.com/114746439/207457247-9d405de4-d63f-4b31-8734-85d9e6a95b64.jpg" width="350" height="500" alt="En Pisee Concept Design">

### Graphics potential

When coming up with the game concept, we did develop a design for En Pisee. En Pisee is the narrator of the whole game. Describing the events to the player as if they were a Game Master in Dungeons and Dragons. En Pisee is a simple, little blob person. Easy to draw but able to be very expressive via their eyes and body language. The game is meant to have little else, design wise. Keeping it more of a thearte of the mind. Once again, reiterating that En Pisee is telling a story. The visuals work in tandem with the "WTF" ending since the game shows no graphics of the story, only En Pisee. Driving home a larger shock value when the "WTF" ending reaches its conclusion.

### Coding
* Java: Since the game functions soley as a text-based game and Java being the language we have the most confidence with, we chose Java as our coding language. We do not need to worry about special graphics being displayed since this game is meant to be played via a console.
* Function: The game uses a series of switch statements. Since the game functions via the user selecting from a range of prompts, using switches allows for consistent looping around a number of objects. Using if-else statements for the same function would result in nesting and messy code meaning it would be difficult to fix any issues that may arise. However, they can be used to see if a player has equiped a certain item for specific endings and options.

### Story
The main story of the game is fairly basic. Player is the hero, they save the day, done. However, one of the endings is designed to be shocking. If the player gets the "WTF" ending. En Pisee narrates the whole game. However, they are also part of the game itself. Meaning, the player is able to kill both them and the world they created. It's mostly for shock value, but it can also be linked to players having a real impact on the characters they interact with in games. To drive home the shock value, when the player achieves the "WTF" ending, they are only presented with one choice. They cannot quit or pause. They no longer have other options. They can only progress the story when they achieve the "WTF" ending and kill En Pisee

### Early Development

These are the early development notes for the game.

<img src="https://user-images.githubusercontent.com/114746439/207451831-901350ef-6d7a-4585-93e6-3910f12aebb3.jpg" width="400" height="325">

This image shows some of the early concepts for the game. Including a possible design for En Pisee, the original four endings and some basic ideas on how the game could work. The "lost" ending was eventually merged with the "WTF" ending as it would be more impactful gameplay wise.

<img src="https://user-images.githubusercontent.com/114746439/207451943-291744e8-a09f-47d8-8d28-bdbee269a840.jpg" width="250" height="400">

This was the rough structure I had as an idea for how the multiple paths/ endings would work. Originally keeping a score and whatever the score the player got would determine the ending. In the end, we kept a more simplistic linear story path with multiple endings which depended upon the items and actions of the player with an additional route early in game. The joke bomb ending was later turned into a regular encounter.

<img src="https://user-images.githubusercontent.com/114746439/207451948-732534db-3676-46c2-a519-27737248cd63.jpg" width="200" height="400">

This is a brief write up of how I felt the code structure would look. Eventually, this was changed to proper code with various switch statements.

### Inspriation
Henry Stickman: Popular multichoice adventure game with multiple endings.

Undertale: Small, story driven RPG with impactful, 4th wall breaking ending.

## Steps and options

	1. En Pisee introduces themselves and the game
a.	Respond positively (OK!!)

b.	Respond with insult and confusion (Wtf are you?)

	2. En Pisee introduces the village and their story
a.	Continue to insult En Pisee (En Pisee Tries to continue story. Repeats 5 times.)

i.	Player insults 5 times En Pisee gets upset and leaves (Insult Ending Achieved)

ii.	Player follows story (progress)

b.	Pity the villagers (progress as normal)

c.	Sympathise with villagers (progress as normal)

d.	Look at them with disgust (En Pisee looks uncomfortable but progress)

	3.  Sets player up to pick their items (determines ending)

a.	Hero Item (sword and shield)

b.	Neutral Item (long sword)

c.	Evil Item (dark dagger)

d.	WTF item (lighter)

	4. Venture out of village to first encounter. An old crone. Offering aid to the player.

a.	Accept aid (receive potion of vitality and progress)

i.	If chosen long sword: You are unsure if it had an effect.

ii.	If chosen sword and shield: (stores for fight)

b.	Ignore her (progress)

c.	Berate her (she bestows a curse, you turn into a cactus, restart game or section)

	5. Venture across river

a.	Swim through (swept away by current, reset option)

b.	Grab a nearby by person and use them to get across (sink and drown both, how would that have worked? Reset option)

c.	Hop across rocks (slip and fall in, reset option)

d.	Take the bridge (progress)

	6. Find chest – Bomb encounter

a.	Throw bomb

b.	Hold on to bomb (kills player, reset option)

c.	Give bomb to En Pisee (kills En Pisee, restart game or section)

d.	Extinguish bomb (if lighter held)

	7. Climb mountain

a.	Scale unsafe cliffside (player dies, reset option)

b.	Take the scenic route (progress)

c.	Wait for a lift (loop option, will loop 5 times until En Pisee gets bored and makes the player walk to progress)

	8. Carve through cave

a.	Say hi to bats (swarmed by 100 bats and killed, restart option)

b.	Use weapon on broken wall (progress)

c.	Walk through dangerous cave (killed by stilagtite? Stilagmite? The pointy ceiling things. Restart option)

	9. Encounter dragon

a.	Insult dragon (killed by lightening breath)

b.	Challenge (initiate fight)

c.	Drink potion (if sword and shield AND took potion)

d.	Sneak up to dragon (able to sneak behind them)

	10. Battle Dragon

a.	Challenge

i.	Dodge (progress)

ii.	Charge (electrocuted, reset option)

iii.	Dance (dragon looks confused, then electrocutes, reset option)

iv.	It’s just a joke bro! (burnt alive, reset option)

b.	Sneak (dragon raises their head)

i.	Freeze (spotted by dragon, stepped on, reset option)

ii.	Hide behind rocks (dragon resumes rest, progress)

iii.	Say hi (eaten by dragon, reset option)

	11. Battle Dragon Part 2

a.	Challenge

i.	Strike the dragon (progress)

ii.	Dodge (near miss but progress)

iii.	Leap (chomped, reset option)

b.	Sneak

i.	Lighter – Set alight to the dragon’s tail (kills dragon, sets off Evil or WTF ending depending on if player kept the bomb as well)

ii.	Sneak to the belly of the beast (progress)

iii.	Sneeze (dragon looks at you, says really and kills you, rest option).

	12. Battle Dragon Part 3

a.	Challenge

i.	Leap into the maw of the beast (triggers good or hero ending depending upon weapon and if player chose the sword and shield AND drank the potion)

ii.	Dodge (dragon catches on, kills you, reset option)

iii.	Charge (killed by falling stalactite, dragon is surprised, reset option)

b.	Sneak

i.	Gut the dragon (evil ending)

ii.	Tickle the dragon (dragon’s not ticklish, die from being crushed, reset option)

iii.	Stab the dragon (wake up dragon, killed, reset option)

	13. Ending

a.	Hero ending – Sword + Shield AND drank potion(kill the dragon and survive, become hero for village and gain high status in realm)

b.	Good ending – Sword + Sheild OR Long sword (kill the dragon but die in the process)

c.	Insult En Pisee ending (achieved by continuously insulting En Pisee from start of game)

d.	Evil ending – Dagger OR Lighter (kill the dragon but take their place and enslave village)

e.	WTF ending – Lighter AND Held Bomb

i.	kill the dragon, En Pisee tries to end game but player has 1 option to walk back to the village

ii.	En Pisee is scared and tried to stop again, option to burn a villager appears, only option to progress

iii.	Burn the villager, can use the held bombkill the village and then burn En Pisee to death)

## Flowchart of the story
![](https://user-images.githubusercontent.com/114746425/207973912-d38a0045-5dd1-4460-a856-4078508c0e5c.png)
### key
<img src="https://user-images.githubusercontent.com/114746425/207976046-7d0c45c5-c849-4f97-a194-3f4fa07cacf0.png" width="400" height="440">
