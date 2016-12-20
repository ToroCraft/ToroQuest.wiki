Every player in the game has an independent reputation level with each civilization.  All players start with a reputation level of 0 (drifter). When a player is inside a civilization boundary a small GUI will be displayed showing the player's current reputation and reputation level along with an icon representing the civilization.

--GUI SCREENSHOT--

There are seven reputations levels supported:
* **Hero** (1000 or greater)
* **Ally** (100 or greater)
* **Friend** (10 or greater)
* **Drifter** (-9 to 9)
* **Outcast** (-10 or less)
* **Enemy** (-100 or less)
* **Villain** (-1000 or less)

Each reputation level can change aspects of the game.  For example as your reputation increases, the price of items you buy from the village [shopkeeper](Entities#shopkeeper) decrease. [Guards](Entities#guard) and [sentries](Entities#sentry) will start attacking you if your reputation level falls to outcast or lower.

Reputation can gained and lost through various means. 

Ways to gain reputation:
* planting crops
* breeding livestock
* killing mobs
* placing valuable blocks
* donating to the [Village Lord](Entities#village-lord) (in development)
* complete quests (in development)

Ways to lose reputation:
* killing animals
* breaking valuable blocks
* harvesting crops
* attacking the [Village Lord](Entities#village-lord)
* killing villagers, [guards](Entities#guard) or [sentries](Entities#sentry)
