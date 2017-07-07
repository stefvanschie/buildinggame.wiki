There are a few menus / GUIs in the plugin: Build GUI and its children, Subject GUI, Team GUI, Spectator GUI and the Arena GUI. They're explained below.

## Build GUI

The build GUI is the GUI that you can use while building in-game. It contains 6 children for various actions: Particle GUI, Floor GUI, Time GUI, Rain (not a GUI), Fly Speed GUI and the Head GUI. You can open it by clicking on the emerald inside your inventory.

You can customize the slot the emerald appears on and if it should appear at all. You can find these settings in the config.yml, listed as `gui` > `slot` and `gui` > `enable`.

### Particle GUI

Here you can choose to place particles on the plot and remove all particles if you want to. To prevent overloading the server with particles you can set a limit in the config.yml, listed as `max-particles`. Set this to the maximum amount of particles.

You can change the particles themselves as well by changing their amount and their offset on all three axes. Go into the config.yml and look for `particles`. There you can find the `amount` setting and the `offset` setting with the `x`, `y` and `z` axes listed.

The icon for the particle can be changed in the config.yml, listed as `gui` > `particles` > `id`. You can also disable the category completely by changing `gui` > `particles` > `enable`.

### Floor GUI

This is a two in one item. By clicking on it with a block you will immediately replace the entire floor with the block you have in your cursor. The second option is clicking on it with an empty cursor. This will lead you to a GUI with all blocks listed.

You can however limit the blocks that will be shown / can be used in the config.yml. Go to `gui` > `floor` > `excluded-blocks` and add/remove blocks there. Those blocks won't show in the GUI anymore and can't be used with the first option either. You blocks listed under `blocks` > `blocked` in the config.yml will also be respected.

If you want to prevent the floor from changing too often you can set a cooldown in the config.yml as well. Go to `gui` > `floor` > `cooldown`. The value is in seconds, but the value can hold a value as precise to 1 ms.

You can also change the item shown in the GUI and disable the category completely by going to `gui` > `floor` in the config.yml. There you can find `id` and `enable` for these settings.

### Time GUI

Here you can change the time that will be displayed on your plot. This will only affect the time for players on that specific plot and won't change anything for the others.

You can change the item shown in the GUI and disable the category in the config.yml. Go to `gui` > `time`, and then to `id` and `enable`.

### Rain

This isn't a GUI, but is worth mentioning. With this you can toggle whether it rains or not on your plot.

You can change the item shown in the GUI and disable the category in the config.yml. Go to `gui` > `rain`, and then to `id` and `enable`.

### Fly speed GUI

With this GUI you can change the speed with which you fly. You can set it to 1 (default), 2, 3, 4 or 5, where each one is the amount of times faster than normal.

WIP