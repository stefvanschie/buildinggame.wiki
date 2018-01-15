This plugin supports [LeaderHeads](https://www.spigotmc.org/resources/leaderheads.2079/). It will automatically recognize when LeaderHeads is installed on your server and register its statistics. There are currently seven tracked statistics:
* Plays (bg-plays)
* First place (bg-first)
* Second place (bg-second)
* Third place (bg-third)
* Broken blocks (bg-broken)
* Placed blocks (bg-placed)
* Walked blocks (bg-walked)
* Points given (bg-points_given)
* Points received (bg-points_received)

The names in parentheses are the values which should be used when creating a sign/hologram/armorstand for LeaderHeads. The usage is exactly the same as any other statistic from the plugin.

The gui titles and sign lines can be changed in the messages.yml (inside `leader-heads-gui`). The placeholders are the same as specified in the LeaderHeads documentation.

---

When you don't have LeaderHeads, you can still make signs which track the Building Game statistics, look [here](https://github.com/stefvanschie/buildinggame/wiki/Signs#statistic-sign) on how to do that.