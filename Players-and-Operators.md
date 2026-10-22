# Players and Operators

Open the menu (type `mc-server-installer` in a terminal) and press the **`p`** key - or click **Players** on the menu's bottom line.

![Players: who may join, the operators, who is playing now, and the whitelist switch](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-server-installer/images/players.png)

## Who can join: the whitelist

- **Add player / Remove player:** who may join. This list is the *whitelist*.
- **Turn whitelist on / off:** the list only keeps people out while the whitelist is **on**. With it off, anyone at home can join, listed or not, and the Players screen says so in yellow.

When you add someone while the whitelist is off, the menu offers to turn it on. Before you do, make sure **you** are on the list too (or are an operator), or you'll be turned away as well. Turning the whitelist on or off takes effect straight away.

**Operators can always join**, whitelist or not. That's Minecraft's own rule.

Names are checked with Mojang, so a typo is caught before it is saved. This works whether the server is running or stopped.

## Operators: commands in the game

**Make operator / Remove operator.** An operator can type server commands in the game's chat (press **T**, or **/**), from any computer, without coming to the one the server runs on. For example:

| Command | Does what |
| --- | --- |
| `/time set day` | Morning, now |
| `/weather clear` | Stops the rain |
| `/gamemode creative Steve` | Steve can fly and build freely (`survival` to go back) |
| `/give Steve minecraft:diamond 5` | Five diamonds for Steve |
| `/tp Steve Alex` | Moves Steve to Alex |
| `/whitelist add Alex` | Lets Alex join |
| `/say Dinner time!` | A message to everyone |

Operators can do anything on the server, including stopping it and making others operators. Give this only to people you trust with your world. If you gave your name in the setup, you are already an operator.

## Bedrock players

With [[Bedrock Players]] on, type a Bedrock player's gamertag with a dot in front, as it shows in the game: `.Steve`.

## The numbered options

Options 14 to 16 do the same as the buttons, as in earlier versions, and 17 removes a player from the whitelist.
