> [!IMPORTANT]
> This functionality requires [Citizens](https://www.spigotmc.org/resources/citizens.13811/) to work

When placing NPCs with the Citizens plugin, you can turn these into NPCs that allow players to change the floor of their plot. If you place an NPC inside a plot, you will be asked if you want to turn that NPC in one that allows players to change their floor. Clicking on the message in chat, this will be automatically done for you. If you want to do this for already placed NPCs, NPCs that are placed outside the plot or NPCs that haven't been given this functionality prior, you can do so by utilizing Citizens's commands. The following command will add this floor changing capability to the NPC that is currently selected in Citizens.
```
/trait buildinggame:floorchange
```
If you have not yet selected the NPC you want to change, you can do so by running.
```
/npc select <name>
```
This functionality is only available if you have installed Citizens on your server.