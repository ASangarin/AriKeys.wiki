The default vanilla keybindings.  
You can make AriKeys listen for those keybinds by adding them to your config like this:
```YAML
minecraft_key: # This doesn't have to be named "minecraft_key", you can implement any name that you want.
  Id: "minecraft:swapoffhand" # You have to register any Minecraft keybinds you want to use here.
  # If you don't register a Minecraft keybind the AriKeys won't be able to listen to it.
  # You don't have to include Name, Category or DefaultKey as those fields won't be used.
  # You can still implement a RunCommand and or Mythic Mobs skill. (SkillPress / SkillRelease)
```
  
Here's a list of Minecraft keybinds:  
**REMEMBER TO PREFIX THEM WITH `minecraft:` !!!**
| Keybind | Description |
| --- | --- |
| sprint | Sprint |
| forward | Walk Forwards |
| left | Strafe Left |
| back | Walk Backwards |
| right | Strafe Right |
| jump | Jump |
| inventory | Open/Close Inventory |
| drop | Drop Selected Item |
| swapoffhand | Swap Item With Offhand |
| chat | Open Chat |
| sneak | Sneak |
| playerlist | List Players |
| attack | Attack/Destroy |
| use | Use Item/Place Block |
| pickitem | Pick Block |
| command | Open Command |
| socialinteractions | Social Interactions Screen |
| screenshot | Take Screenshot |
| toggleperspective | Toggle Perspective |
| smoothcamera | Toggle Cinematic Camera |
| fullscreen | Toggle Fullscreen |
| spectatoroutlines | Highlight Players (Spectators) |
| hotbar.1 | Hotbar Slot 1 |
| hotbar.2 | Hotbar Slot 2 |
| hotbar.3 | Hotbar Slot 3 |
| hotbar.4 | Hotbar Slot 4 |
| hotbar.5 | Hotbar Slot 5 |
| hotbar.6 | Hotbar Slot 6 |
| hotbar.7 | Hotbar Slot 7 |
| hotbar.8 | Hotbar Slot 8 |
| hotbar.9 | Hotbar Slot 9 |
| savetoolbaractivator | Save Hotbar Activator |
| loadtoolbaractivator | Load Hotbar Activator |
| advancements | Advancements |
