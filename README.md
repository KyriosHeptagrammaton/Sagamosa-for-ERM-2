# Sagamosa-for-ERM-2
Ports the Heroes 3 Wog mod Sagamosa to ERA 3

Note:

The game may run much much slower with debugging on. To turn it off:



Open heroes3.ini in your game folder (the one with h3era.exe).

Find these two lines and set both to 0:

Debug.TrackErm = 0

Debug.TrackErm.DumpCommands = 0

Save the file and restart the game.





I tried to stay faithful to the original mod, however this contains several changes from the original, key among them being a seperate Mithril acquisition system, experience system, and working without commanders if those wog options are turned off. The rest of the changes are as follows:

**Added**

Mithril income: only for human players, and only while WoG options 170 and 171 are both off.

Each town you own gives 1 mithril on the first day of each week, from week 2.

Each of your level 7 creatures that dies in battle gives 1 mithril.

Mithril display: right-clicking the Kingdom Overview button always shows your mithril. WoG only did this with its Mithril Display option on.


Experience without WoG stack experience: the original did nothing when that option was off. Now Sagamosa keeps its own stack experience but only for heroes with Training or Experience


Multiple Commanders without WoG commanders: a copy of the hero's strongest creature joins each battle. It has double attack, defense, damage, hit points and speed.

Channeling without commanders: it adds the spell power of the nearest hero on the same team instead.


Soulbinding: from level 16, each level lets the hero make one more artefact, going Helmet, Sword, Shield, Armor in turn. This was suggested by the text but not implimented.

Bombardier's look: his ballista is drawn as a bombard firing fireballs. It's only cosmetic.


**Balance/Gameplay Changes**

These will be the most controversial, but for one reason or another I found necissary.


Forestry: Grove Masters can now path through forests as if they aren't there rather than clicking on each square in turn. 


Spellbraiding: Learnt spells belong to the creature kind and its upgrade under that hero, not to the army slot. The spells now use the Hero's Spell Power rather than defaulting to 1 Spell Power. _It was almost pointless before, especially when compared to equivalent level abilities, and I suspect this or at least 3 Spell Power was intended_

A stack can't learn the same spell twice, or a spell costing more spell points than it has. _I feel this to be a bug fix more than anything_


Servant spells:

Luck and Wither cover the whole next attack: both strikes of a double attack, and every stack a breath or all-around attack hits. Retaliation against the stack no longer counts.

Spectral Helm also stops attacks aimed at a neighbour. _I feel this to be a bug fix more than anything_

Stone lasts until the stack is hit, instead of 1 round, and that hit does half damage. _Stone was far weaker than another other spell and I suspect this was intended behaviour based on the description_

Fanatic Attack needs a stack that hasn't acted this round._I feel this to be a bug fix more than anything_

Dispel Experience always has an effect. For the rest of the battle the stack loses its special abilities (flying, breath, double attack, shooting and so on) and its spells, and its attack and defense go back to the creature's base. In the original this just removes stack experience. _As stack experience is much rarer without the option on I made this change, this is probably my biggest deviation from source_


Herbalist:

Harpy Flight also gives flying. _It was suggested in the description_

Phoenix Life; always at least one rises and the 20% is determined at time of drinking _Mostly a side effect of working without stack experience_ 

You can hold at most 9 of each item. _This was a bug fix to prevent corruption_

War machines can't drink potions. _I feel this to be a bug fix more than anything_


Magic Pouch:

It holds different artefacts only.

It's opened by double-clicking it. _Ease of use_

A worn Pouch can't be handed to another hero on the meeting screen. _Other heroes couldn't use them anyway, prevents accidentally losing it_


Time Stop:

Every other player loses his next turn, including players who had already played that day. It stops the computer players too. _I'm pretty sure this was the intendid behaviour rather than only effecting human players who take a turn after you in the day_


Devil's Help: it needs free ground and a way in to the town, and the gate is placed where the spell was cast. _It was too easy to break everything otherwise_


Ambush: a single Ghost Dragon is no longer free. It costs half a mithril per dragon, rounded up. _Prevents spamming, bug fix more than anything_


Incantare: you cast the second spell by clicking the hero, because the game greys out the spellbook button. _Changed by necissity to stop it breaking_


Spellforge: Spells cost at least 1 spell point. Spells can be named.


**Small UX Fixes and Bug Fixes**


Bone Fusion: the first click on Skeletons selects them as usual, and the second click opens the window. 

Dark Ritual: the hero always keeps at least one stack.

Summoning: a hero can't give his last army stack to the summoned stack.

Revelations: it costs nothing when the map has none of what you picked.

Fly / Speaking to Dragons: the wings can't be traded away on the trade screen.

Speaking to Dragons: the Dragon leaves at the start of your next day, instead of when you click End Turn.

Nether Swap: it can't pick the swapping hero himself. _Clicking on your own hero would kill him and waste the mithril._

Unbreakable Loop: a human hero can't Teleport the looped stack out.

Amnesia: the forgotten spell also leaves the caster's spellbook until the battle ends. _Much easier to keep track of, UI change only_

Avenger: the unfinished Luring option for Avenger + Horsemaster heroes is removed. It charged 10 mithril and did nothing.

Map Rule 8 (Heroes start at level 5): No longer forced to be on

Horsemaster: the horse uses the hero's backpack directly, and there's a Horse button in the Advanced Levels window.



**Things that work differently because they were broken or didn't match their descriptions**

Note: Some of these problems may have been bugs/wog limitations in Sagamosa, some may have been a result of porting it over.


Many skills only ran on a human player's turn or after the first mouse move. They now work in every battle, including ones the computer starts against you:

Critical Hit, Fear, Sword Strike, Endure Pain, Guardian Angel and Soul Slaves;
the servants, the Summoning stack and the Squire bonus;
Incantare and Elemental Resistance.

Critical Hit, Guardian Angel and Incantare also work for computer heroes. Advanced Levels itself stays human-only, as in the original.
Quick battles that aren't shown get the battle-start effects:
experience ranks, extra ballistas and commander copies;
the summoned stack;
the Huorns, the Shadow Minion's spell power and the Golem.


Armageddon still needs the battle on screen.


A refused quick combat starts every skill's battle over, and losses only count from the battle whose result you accept.


Combat Skills


Critical Hit: it triggers 4% of the time as described. The original's dice gave about 0.003%.

Strength in Numbers: it no longer boosts damage your own stack takes on a retaliation.

Impatience: it no longer wipes the stack's other flags.

Endure Pain: it follows its description: nothing dies until the stack can't keep every creature at 1 health.

Guardian Angel: it no longer stops updating after one battle, and a tie for strongest stack no longer disables it.

Soul Slaves: kills are counted exactly, including kills from double attacks and retaliation, and the raised Ghosts are undead.

Camaraderie: enemy stacks no longer count as friends; it covers summoned stacks and applies from the first round; commanders give and get nothing.

under 10,000 gold it gives +1, where it wrongly gave +2, even with no gold.

Irresistible Magic: it no longer takes away a real Orb of Vulnerability or the Ammo Cart.

Word of Command: it puts back exactly the stacks it changed, and it no longer treats Elementals or Diamond Golems as upgraded.

Channeling: both sides read the right commander value.


Star Magic:

Life Bond and Fate Link work one way. Fate Link passes on all damage your stack takes, from any source.

Pacifism ends when the stack is hit.

Missile Shield also stops area shots.

Dimension Swap that doesn't fit isn't cast.

Unbreakable Loop's area is right.

Elemental Resistance: it never worked before, and now it does.

Thunderstorm, Wood Warp and Tornado:

Thunderstorm hits Pikemen and the last stack of each side.

Wood Warp gives no shot to archers who are out of arrows.

Tornado takes the free hex closest to the edge.


Adventure Skills


Soothe: the 6-square range now applies. The original let you soothe any monster from anywhere.

Endurance: the saved movement points can't be given twice.

Congregation: the emissary offer comes at 10+ congregation, and the Emissary of Lore works in the 4th army slot.

Gating: a town loses only the gated creatures that died; stack experience goes with the stack;

Runestones and Towers: the map's own signs and Enchanted Towers are no longer deleted at game start; built Towers get an owner; the bonus is per hero and for battles only.

Time Spiral: movement points go back to the right hero; towns can build again; only your own towns are reset.

Channel Growth: the creatures come from the town's real dwellings, so Fortress, Conflux and crossbred dwellings are right; Tower's Gargoyle horde building works; a level can't be channelled into itself.

Breeding: it may never have run in the original, and now it runs at the start of each week.

Crossbreed: it puts the normal creatures back when you leave the crossbred town.

Urgash Call: it could never be used, because its window was missing. Its weekly bonus is now per town and per built dwelling.

Herald of Death: it can't set the Pikeman's price to 0; it works from the town screen too.

Squire: a defending master gets the bonus; a level 5 squire stays until he's above level 5; "Without artifacts" really leaves them out; a defeated master loses the bonus.

Bombardier: the defender's extra ballistas are found; a fire shot hits each stack once; he gets a ballista back after losing them all.

Multiple Commanders: a dead commander comes back for a new Multiple Commanders hero.

Summoning: stacks can hold more than 999 creatures; Pikemen can be summoned.


Servants:

Golem's rage no longer boosts enemy retaliation;

Huorns protect only stacks that really stand behind them.

Master of Fire: you can buy any number of Efreets you can afford.

Spellforge: the area uses the right hexes.

Dark Ritual: Cancel no longer loses the creatures, and "moved today" works for every hero.

Crystal Ball: the exact-number popup no longer slips a Rogue into your army that you could keep.

Planeswalker / Fly: it no longer takes away the hero's own Angel Wings or the Ammo Cart slot's artifact.

Speaking to Dragons: it covers every hero and gives back the Ammo Cart slot's artifact.

Life and Death Magic:

Confusion puts the level limit back to what it was, not to 80;

Haste uses the caster's power every day and can't be stacked;

Star Portal lands on the Star Axis wherever you click it;

the mithril is checked before you pick a target.


Herbalist:

the potions work without stack experience; Vitality takes Blood Moss; searching uses the clicked square; Dragon's Blood is found on dirt.

Spellbraiding: the spells never loaded in battle, and now they do; no mithril is taken when the stack can't learn the spell; Fire Wall can't be learnt; casting takes the stack's turn.

Magic Pouch: the Purse's +500 gold a day is really removed.

Soulbinding: the bonuses go with the artefact to whoever wears it, as its description says. The original gave each hero the bonuses from his own records.

Ring Lore: the bonus is counted from what everyone wears, so rings lost, sold or moved by the computer no longer stay counted; computer heroes' ring trails are shown.

Mithril Smelter: computer heroes can take smelters, and the hint shows the real owner.

Avenger: Pikemen can be chosen; an empty slot no longer counts as Pikemen; retaliation strikes get the bonus.



Advanced Levels


Hermit / Astral Wizard choice: Esc can't skip it.

Overlord / Warlock: the two class names were swapped, and now they're right.

Training: the hero's own specialty is put back, including a map's custom one; rank-10 Cavaliers or Champions are no longer offered an "upgrade" to Pikeman.

Magic ban for might heroes: a hero keeps a magic school level he already had; it catches WoG's enhanced Witch Huts; it refunds the gold paid there. Universities: they stay unbanned, as in the original. _Though I'm not sure this is the right call or not_

