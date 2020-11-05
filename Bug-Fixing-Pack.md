### SMO_FixPack.js

Many of these bugs were already fixed by KageDesu on the latest build of AABS, but those who use older builds (public builds) may still find some bugs on the plugin, that's why this plugin is focused on the build 1128, but you'll have no problem using it on later builds, in fact, it can even fix some recent bugs.

[Download Plugin](https://github.com/SMO-Valadorn/AABS-Mods/blob/main/Mods/AABS_FixPack.js) - Raw file (Use RMB and click on "Save as...")

### What does this plugin fix?

* **Game Crashes**

When loading a saved game you could come across one of the messages: "**Cannot read property 'concat' of undefined**" or "**Cannot read property 'inBattle' of undefined**". Loading a game save before the build 1190 on a build above 1190 would also crash the game.

* **FPS drop**

The spell panel used to cause a considerable drop of FPS on certain computers, and so did adding/removing party members on ABS maps.

* **Bush effect not working**

The bush effect disappeared from the build 1128 to the build 1164 (looks like nobody noticed it before b1164, that's why it wasn't fixed before lol).

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/BushEffect.png)

*  **Summoning's fixes**

If the summoning sees an enemy right before fading away it's balloon would be on screen until the scene was refreshed.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/PetBaloon.png)

Also, using the command "Recover All" while the player's summoning is on the map would make the summon state to disappear, but the summoning would still be on the map, so on the next time the player tries to summon it, it doesn't come back.

* **Firearm max ammo**

Firearms used to "unload" after transfering through ABS maps and reloading would cost part of your maximum ammo. Now the ammo on the magazine also counts when calculating the max number of items the player may have. E.G. If your maximum amount of ammo is 99 and you have 30 on the magazine, the maximum amount of this ammo you'll have on the inventory is 69 (30 on the magazine + 69 on the inventory = 99).

* **Preview target on deactivated enemies**

Dead and deactivated enemies were still edible to be shown as preview targets when hovered by mouse.

* **Player forever fast/slow**

If you have a game over map and the player dies with a <speed:x> state, even though the state fades away the player would still be affected by the speed change.

* **Skills' parameters don't refresh on old saved games**

Changes on database were not being applied to skills on old saved games.

* **Not being able to add party members in ABS maps on build 1190+**

The command "Change party member" was not working properly on some builds above 1174;

* **Motion X fixes**

Adding an offset to your motionX would also make animations receive an offset, making it appear far away from the player. Also, enemies with multiple motionX skills would cause a bug where it's motion image would be searched on img/characters instead of img/AMotion.