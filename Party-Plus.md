## AABS_PartyPlus.js

New features added for the party members, I'm planning to add more to it so feel free to suggest anything :)

## How to use  
This plugin is plug-and-play, there's no setup necessary, just make sure to place it beneath Alpha ABS and beneath AABS_FixPack (if your are using it) on the plugin manager's list.

## What new?

* **Behavior**  
New behaviors were added to party members:  
![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/PartyPlus/behavABS.png)

  * **Flee** -> After seeing an enemy the party member will start to panic, running preferably away from the enemy;

  * **Follow** -> This party member will just follow the player and will ignore the player;

  * **Spectate** -> No battle for this party member, it won't be shown on the UI, won't attack and can't be attacked;

  There are two ways to change a party member's behavior, you can define the starting mode by writting on an actor's note: `<behavABS:mode>`  
  Example: `<behavABS:flee>`  

  ![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/PartyPlus/ActorNotetagABS.png)

  The other way is to use a scriptcall: `$gameActors.actor(actorId).setBehavABS('mode');`  
  Example: `$gameActors.actor(1).setBehavABS('flee');`

* **Leader Swap**  
Adds scripts to easily change the party leader in battle.  
![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/PartyPlus/LeaderSwap.png)

  There are three scriptcalls you can use:

  * `$gameParty.swapLeaderToNextPM();` -> swaps the current leader to an actor with higher ID than the current one. For example, if your party has the actors 1, 2 and 3, and the actor 1 is the leader, calling this script will make the actor 2 the new leader, calling it again makes the actor 3 take leadership and using it one more time makes the actor 1 the leader again.

  * `$gameParty.swapLeaderToLastPM();` -> swaps the current leader to an actor with lower ID than the current one. It follows the same idea then the previous script, but backwards;

  * `$gameParty.swapLeader(actorId);` -> swaps the current leader to the determined actor;

  In order to become the leader, an actor must follow some rules:

  1. It must be alive;

  2. It must be an active follower;

  3. It's Behavior ABS can't be 'spectate';

  In case the leader dies in battle, you have the option to automatically swap the party leader instead of calling a game over.