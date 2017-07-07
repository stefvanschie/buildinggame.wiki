Arenas are the core elements of this plugin. An arena is the place where your players are going to be playing this minigame. This plugin supports multiple arenas across multiple worlds. Arenas are identified with a name, which is unique to the arena (no two arenas can have the same name). The name `main-spawn` is also an invalid name due to the file setup. The name must contain no spaces. Other than that you can use anything you want. It's recommended to give the arena an obvious name as this makes setting up everything a lot easier.

To create an arena type the following command:

    /bg createarena <name>

> bg can be replaced with buildinggame if you prefer that

The \<name\> should be replaced with the name of your arena. If you want to name your arena bg-1, you'd enter:

    /bg createarena bg-1

In case you messed up you can delete the arena with:

    /bg deletearena <name>

Where \<name\> is replaced by the name of the arena you want to delete.

## Lobby

Each arena contains a lobby. This is where all players will wait until the match starts and can vote on their preferred theme and join teams (only available with team arenas, explained below). Despite each arena requiring a lobby, not all of the lobbies have to be separate. If you want you can put each lobby point at the same place to create one giant lobby for all arenas.

To set the lobby point, type the following command.

    /bg setlobby <name>

\<name\> should be replaced with the name of the arena you just created.

Now the lobby position will be set at the point you're standing as a player. That's where the players will spawn. The plugin makes no attempt to contain people in a certain region, so all players can freely wonder around once their teleported to the lobby. In case you don't want this you'd have to build something yourself so no players can escape.

## Matches

Traditionally in an arena you play one match. You build something, vote and after that everyone is done and is removed from the arena so new people can play. However you can also play multiple matches if you prefer that. That way once one match is done, everything will reset again and the same players will play the game again until you have played the amount of matches specified. To set the amount of matches to play type the following command:

    /bg setmatches <name> <amount>

\<name\> should be replaced with the name of your arena and <amount> should be replaced with the amount of matches you want to play. Note that everything of 0 and lower means that the game will go on forever unless all players leave the arena.

## Solo / Team arenas

All arenas are by default solo; each player is alone on one plot and will build something by themselves. If you want you can also choose to change the a team game. That way multiple people can join one plot and build something together as a team.

> Only change your arena to a team arena once you have set all plots. So please follow the steps on that page first for every plot and then come back here if you want a team arena

To change your arena to a team game, type the following command:

    /bg setgamemode <name> <solo | team>

\<name\> should be replaced with the name of your arena and <solo | team> should be either solo or team for the according mode you want to set it to (`solo` for solo mode and `team` for team mode).

Now you need to set the maximum amount of players that can play on one plot. To change this type:

    /bg setmaxplayers <name> <amount>

\<name\> should be replaced with the name of your arena and <amount> should be the maximum amount of players for **the entire arena**. So if you have 6 plots and want 3 players on each you should set it to 18. Numbers that aren't evenly divisible by the amount of plots you have aren't allowed.