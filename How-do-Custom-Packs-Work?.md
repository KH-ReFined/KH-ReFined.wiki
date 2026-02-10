# Overview
Custom Packs are mods that allow you to replace elements of Kingdom Hearts, such as Music and Visual elements (enemy appearance, Keyblades, and more), all selectable in-game in the Config menu.

# Music Packs
Music Packs are mods, installed via OpenKH, that allow you to have up to 3 custom playlists that replace the Vanilla songs in-game. This allows you to swap in real time without needing to relaunch the game each time. The Pack contains a bgm folder with the replacement tracks in it and installs like any normal mod, and Re:Fined will handle the rest.

- Notes: 
  - Currently Music Packs only replace bgm, so things like the Title screen, the End screen and Gummi Ship music cannot be altered in this way.
  - Replacing **Slot 0** will remove the Vanilla music from the Config menu, making it impossible to have the Vanilla tracks play. 
  - When a Music Pack(s) is installed, it will add a Config menu option in the associated slot allowing you to select that pack. 
  - Music Packs are tied to a Slot, so if you install two packs that target Slot 1, the top pack will take priority. 

> For more information and details, please see: [Creating Music Packs](https://github.com/KH-ReFined/KH-ReFined/wiki/Creating-Music-Packs)

# Audio Packs
...

# Resource Packs
Resource Packs, are mods, installed via OpenKH, that allow many elements of the game to be altered. This could be anything from visual changes to movesets to itempics. The Packs are separated into a max of 3 slots, allowing you to swap between installed Packs in real time without needing to relaunch the game. Simply install like any normal mod, and Re:Fined will handle the rest.

- Notes:
  - Resource packs are separated into up to 3 slots. This means that Packs targeting the same Slot will merge. The higher Pack in OpenKH will take priority if any files are touched by both Packs.
  - Resource Packs are limited and do not offer any custom code ability, but Re:Fined Modules are capable of checking if a Resource Pack is active before running, and as such, you could combine these to make something very powerful.
  - Resource Packs Will add a config option to the Config menu in-game to configure which slot is currently active.

> For more information and details, please see: [Creating Resource Packs](https://github.com/KH-ReFined/KH-ReFined/wiki/Creating-Resource-Packs)