###[Build 140](http://grid12.proboards.com/thread/465/build-140)
_April 29, 2015_<br>

* Add a test multi-level dungeon
* Add key item for access dungeon

Tim spent the week implementing multilevel dungeons. We didn't have time to produce an interesting dungeon, but we do have something that you can test out. You make the key from a couple of minerals. The layered dungeons have time limits; our goal with these is to eliminate the boring fight-retreat-heal loop that the non-time-limited dungeons all have. Also note: the new dungeon's level 2 has two exits, but they don't go to the same place! They go to two different copies of the same dungeon.

Tim's plan is to have an actual (non-test) multilevel dungeon ready for next week's push. I will probably continue to work on the anti-cheat code, which is completely invisible to players unless it's broken. Once I finish, we'll be able to remove the invite codes and move into open alpha.


###[Build 139](http://grid12.proboards.com/thread/463/build-139)
_April 22, 2015_<br>

* Make Motherships move around in a circle
* Fix "no wormholes" bug
* Prevent region bosses from spawning at region edge
* Add Doctor Ultrageddon dialogue

Tim spent the week working on the Maker; I spent the week working on anti-cheat auditing. But somehow we managed to get a few user-visible things done.

The fix to wormholes is going to do the job, we hope. The problem was that (due to poor programming by me) each game effectively "chose" a number of wormholes per region. The expected value was 1, but sometimes you'd get 2 or 0. This would be the same for every region in the game! So if you got an unlucky game, no wormholes for you! In production, I think we got a few unlucky games in a row. In testing here in the office, we got lucky games and plenty of wormholes. So anyway, it's fixed now so that each region chooses the number of wormholes it gets independently. (Remember that green regions do not spawn wormholes.)

Setting toe into the lore department, Doctor Ultrageddon will say something every two hours.

###[Build 138](http://grid12.proboards.com/thread/461/build-138)
_April 15, 2015_<br>

* Add motherships
* Eliminate "cut-off forts" debuff
* Nerf yellow and orange patrol loot somewhat

Motherships have a chance to appear in regions (well, not the Origin region) in the interval between 25% and 75% completion. On average, you should expect two motherships per region. If one spawns, it'll show up somewhere in the middle 2/3rds of the region, possibly hovering over unkilled forts or even cities. You have five minutes to kill it before it disappears; if you kill it, it spawns eight smaller escape pods which flee in all directions. The mothership and the escape pods all drop the same loot, so you can get 9 loot bags if you kill them all.

I finally eliminated the debuff you apply to enemy forts by cutting them off from their neighbors. It was just a little too unobvious and a little too abusable.

###[Build 137](http://grid12.proboards.com/thread/460/build-137)
_April 8, 2015_<br>

* Add region patrols
* Rename the old patrols "strike forces"
* Save trigger cooldown fractions when leaving a game

The new patrols circle around endlessly in regions until killed. Like convoys, they don't appear on radar unless near a player or town. The patrols have more members (1, 3, 7, 13), and there are more patrols (1, 3, 5, 7), in tougher regions. Patrol members regenerate after a few minutes of no contact with players. You only get loot for fully eradicating a patrol, and the loot scales with region difficulty.

The old patrols don't really patrol; they ambush. They are now called Strike Forces, and they work the same way they used to.

Be careful when entering dungeons, as your trigger cooldowns are no longer refreshed when entering a game! Our intent with this change was to prevent the cheesy trigger refresh you could get by quickly entering the tutorial or HQ, or killing the Flash player or closing the tab. Please let us know whether we solved the problem.

###[Build 136](http://grid12.proboards.com/thread/458/build-136)
_March 25, 2015_<br>

* Add Gamma Processor
* Add Exploiter-class Doombase
* Add Intimidator-class Doombase
* Mostly standardize tossed-bomb graphics
* Add 1% chance of augment on small minion loot bags
* Add .1% chance of module on small fort loot bags

This week Tim was working on the Maker, our internal content-editing tool. I tested out his changes by building three new small forts. I also added a small chance of valuable loot to our wimpiest loot bags.

###[Build 135](http://grid12.proboards.com/thread/457/build-135)
_March 18, 2015_<br>

* Reduce installed items by one level on death
* Add cooldown to installable weapon and trigger item tooltips
* Rework the Vindicator
* Double loot for extra large fortresses
* Give Electrocutor its own droplist
* Terminate previous session when same user logs in again
* Fix Corsair Large Cannon Damage module property

When you die, instead of losing your power pods, weapon, 5th trigger and shields, they'll be leveled down by one. Our hope is that this will encourage people to level them up more before installing. Weapon and trigger items now have tooltips that show the cooldown benefit you'll get from leveling them up.

The Vindicator now has a four-segment shield, which recharges two segments when the shield refill trigger is popped. The blast maximizes its damage at 1/2 health. The guns swivel 360 now and the blink blast damage got a buff. Overall, the goal is to make it easier to use so that you don't skate on the absolute edge of death all the time. You should be able to do good damage and actively manage shields and health while waiting for triggers to recharge.

The big big forts (Crippler, Necrosis, Pathogen) got loot upgrades. They still aren't worth the trouble to kill without a map objective, but they should be slightly less insulting. The Electrocutor (the guy at the middle of the maze region) now drops loot like a region boss core.

###[Build 134](http://grid12.proboards.com/thread/455/build-134)
_March 11, 2015_<br>

* Trigger and weapon items

When you reach certain levels in a tank, your weapon and trigger slots open up. You may install one of each, and you lose them when you die (but see below). Weapons are currently invisible on your tank, but they automatically aim and fire just like a normal tank gun. The 5th trigger button shows up next to the others and has a remappable hotkey (default 5).

Weapons and triggers drop as items. The Decimator (in 2 dungeons both accessed via wormholes) drops weapons, while the Annihilator (accessed by crafted Lucent Chamber Gate items) drops triggers. Shield drops have been moved to the Contagion, which you access via warp gates.

We currently have three weapons and three triggers. The weapons are a Hornet-like sniper rifle (but with less damage and range), a Hurricane-like heal gun, and an anti-missile gun that covers the forward half-circle only. The triggers are a Silver-like atomic blast, a mine projector (single shot and hits buildings and minions like Viking's, but triggered by proximity like Kraken's), and a Corsair-like healburst. All of the weapons and triggers have fairly low rates of fire, but you can increase this by installing higher-level items. Each item level increases the rate of fire by 20% of the base rate. The cooldowns are not shown in the tooltips yet, but we hope to get to that.

Speaking of things we'd like to get to, we are considering having installable items (shields, powerpods, triggers, weapons) simply lose a level at death, rather than going poof. We thought this would give more incentive for people to meld up their items before installing. We are also wondering if modules ought to work the same way. And should there be more that one weapon slot? Should there be more extra trigger slots (maybe 4)?

###[Build 133](http://grid12.proboards.com/thread/451/build-133)
_February 25, 2015_<br>

* Revamp all the stim packs, neurodrips and implants
* Rearrange a few tank unlock levels
* Scale exploration XP rewards with level

Hey folks! We've got a smallish list this week because both Tim and I spent time working on things that won't get pushed for a week or two. Tim's doing the installable 5th trigger project, while I was working on lore. That's right, after all this time, Grid12 is finally getting a setting, story and villain.

But as for features that did get completed this week, I'll start with the timed buff items. We had nine poorly-named implants with seemingly random bonuses, plus one stim pack and one neurodrip. As promised last week, we deleted all existing items of these types. They have been replaced with 3 new items of each kind. The neurodrips buff either damage, rate of fire, or range and turret speed. The implants buff either shields, hull or "speed" (which includes turret and fire rate buffs). The stim packs buff either guns, defense or triggers. You can see all the stats in the buyoffer menu. Neurodrips are still crafted (only), but they have new recipes. Implants still drop in the same variety of places, and stim packs still drop when spawning subcommanders.

Hurricane is now a level 3 tank, bumping Wildfire to 4, bumping Vindicator down to 1. We'll see if anyone can make any use of the Vind down there before deciding what to do with it. I also switched Cutlass up to level 5, bringing Dragon down to level 4.

I added a difficulty scale to the xp rewards for finding towns, routes, minerals, wormholes and warp gates. The reward is unchanged in yellow regions, but it's about 40% of that value in green regions, doubled in orange and tripled in red.

###[Build 132](http://grid12.proboards.com/thread/448/build-132)
_February 18, 2015_<br>

* Add Power Pods
* Rename Power Cells as "Implants"
* Add augments and other stuff to the discovery rewards
* Add 25% change that augments won't match region

Power Pods are per-tank installable items that give a buff and last until death. They currently drop from convoy and region bosses. You'll need to unlock the power pod slots on your tank before you can use them.

Power Cells are now known as Implants. NEXT WEEK ALL IMPLANTS, STIM PACKS and NEURODRIPS WILL BE DELETED. We are going to revamp the stats on all of these items. Use them this week! Or lose them.

In response to player suggestions, we added more stuff to the rewards for discovering mineral deposits, convoy routes, towns, etc, with an emphasis on augments. We also relaxed the hard link between augment type and region type.

Tim's going to be working on the installable 5th triggers next. I think those are going to be really cool!

###[Build 131](http://grid12.proboards.com/thread/445/build-131)
_February 11, 2015_<br>

* Add 9D9 subcommander for green regions
* Require that shield slots be unlocked (levels 20 & 50)
* Somewhat reduce the hp bar redraw issues at tank switch
* Fix bug which dropped protomods
* Fix bug which was taking too many augment levels at death

A pretty self-explanatory week! Tim's working on a new installable loot item for next week, which we are tentatively calling "Booster Units". You'll click these into slots on your tank (once you've unlocked them), and they'll give you bonuses. You lose them at death, like shields.

###[Build 130](http://grid12.proboards.com/thread/443/build-130)
_February 4, 2015_<br>

* Add Stim Packs and Neurodrips
* Rename some power cells
* Show correct powercell bonuses for item level > 1
* Buff Corsair's DPS & rear shield
* Add new laser sounds for player guns
* Increase spawn rate of war materiel quests
* Rework the guts of changing tank class

This week we added two more powercell-like buff items. Stim Packs last for one hour, while Neurodrips last for a week. Otherwise they function just like Power Cells do. Currently there are just one of each; the Atomic Surge Stim Pack drops when you spawn subcommanders in yellow (10%), orange (20%) and red (50%) regions, while you must construct the Cyboxalane Neurodrip from minerals.

I renamed the powercells that had been named after minerals, but I'm not super happy with the results and so I'll likely make another run at them in the future.

I mention that we did some internal work on changing tanks only because there is currently an annoying visual artifact with the health bars when you switch. We plan to address this in the next build.

Plans for next week include gating the shield slots: you'll need to achieve certain levels before they unlock. This will be similar to how module slots work. I'm also hoping to get a new green-region subcommander built. Farther in the future, we plan to introduce more per-tank installable equipment.

###[Build 129](http://grid12.proboards.com/thread/441/build-129)
_January 28, 2015_<br>

* Buff loot drops from quests
* Nerf loot drops from random forts
* Add signal beacon quests
* Buff Avenger

The biggest change this week has to do with loot. We are de-emphasizing the loot you get from killing random forts. Instead, we want you to get the majority of your loot from on-map quest objectives, such as building up towns, clearing out convoy routes, getting the supply caches, etc. Convoys, subcommanders, wormholes and region bosses will continue to be an important source of loot.

It's important that quest loot scale with region difficulty, and we've attempted to make that happen in this week's update. But we probably didn't get it all right, so we plan to make adjustments next week. Let us know which quests you think need more loot. For example, "leveling a town in an orange region doesn't give enough reward, so I don't bother to do it". (On the other hand, maybe the loot is fine but you just need a bigger group? That's what makes this tricky.)

Five of the new signal beacon quests are created in a region once the first few forts in the region are dispatched. Connect them to origin to get a loot prize.

Avenger seemed underpowered to me, so I buffed its main turret turn rate and the recharge rate of its first 2 triggers. I also edited its graphics a bit. Let me know what you think the crappiest tank in the game is; maybe it'll get some love next week.

###[Build 128](http://grid12.proboards.com/thread/438/build-128)
_January 21, 2015_<br>

* Redo the way augments work
* Fix shield damage timer reset bug
* Add Necrosis-class Terrorbase
* Add range buff to Hurricane's first trigger
* Show compass pointers to nearby convoys and patrols only

The biggest change this week is the revamp of augments. They are no longer items, but will instead auto-equip to whatever tank you are driving. You can have up to 15 augments of each type on each tank, and you lose level / 2 + 1 augments when you die. At 1 augment, you get a 4% bonus. At 3 augs you get 8%; 7 give 12% and 15 give 16%. This formula requires exactly the same number of augment drops as the previous item-based system. The downside is that you can't farm augs for one tank while using another, while the upside is that you don't have to manually fiddle with a bunch of inventory-hogging augment items.

We fixed a serious bug with shields, where a hit to one counted as a hit to all for purposes of regen timers. Thanks to those who pointed it out.

The Necrosis is a difficulty 3 triangular fort which you should only see in red regions. Hurricane's target limit trigger now also buffs the range of the gun. Compass pointers to big enemies now only show up when the enemy in question is less than a region's width away.

###[Build 127](http://grid12.proboards.com/thread/437/build-127)
_January 14, 2015_<br>

* Add an on-screen notification when you get nerfed by a gun hit
* Fix buggy enemy icon drawing in red regions
* Have lua-scripted targeting respect cloak
* Change appearance of item text
* Add Pathogen-class Brutality Center to red regions
* Better position "war materiel" quests

It's a hodgepodge of little things this week. Bug fixes and little tweaks. It's tweak week, here at Jetbolt! Plus Tim spent a lot of time tinkering on non-user-facing stuff.

Due to how much I hate having to manually meld and apply augments all the time, we are considering making another big change to them. This time, we plan to have them auto-equip onto your current tank, the way prisms do. In fact, you could consider them to be somewhat like per-tank prisms. Each augment you collect increases your augment level of that stat (rate of fire, hull, speed, etc) by one. You get a 4% bonus to that stat at augment levels 1, 3, 7 and 15, with 15 being the max. You'll lose half your augment levels at death. This system is pretty similar to the current one with three exceptions: augments are auto-applied to the current tank (no saving them for other tanks); you can no longer buy/sell augments; and you don't have to go through the bother of manually applying augments all the time. I'm interested in any feedback you have on this plan.

###[Build 126](http://grid12.proboards.com/thread/436/build-126)
_January 8, 2015_<br>

* Swap unlock levels of Mustang and Hurricane
* Fix broken tutorial
* Switch to new HP infrastructure
* Add additional chances for supply caches to appear
* Increase rewards for "war materiel"
* Add difficulty 3 fortresses
* Add Crippler-class Fearstation
* Have T.60 Barriers heal the T.60
* Add more enemies to the wormhole dungeons
* Add /hq and /speedrun to /shelp
* Make /swho work across games

Mustang was by far the most popular level 1 tank, but rather than nerf it I decided to bump it up a level, bringing the not-very-popular Hurricane down a level. I think this balancing technique might be useful in the future as well.

The game keeps track of hit points in a different way now; there should be a lot less of the full-empty-full HP bar whipsawing, and dead enemies should blow up every time rather than sometimes just shriveling away. If you notice an HP desync (such as your tank never healing all the way up), let us know.

I made some balance changes based on the idea that killing random forts shouldn't be the most highly rewarded activity in the overworld; achieving on-map objectives should be. Toward that end, supply caches can now appear when the kill fraction for a region is between .25 and .5; previously supply caches didn't show up until a region was 50% clear. Additionally, the maze region's "war materiel" objective now gives at least one and possibly up to 5 modules, plus storage space. I'll taking this even farther in the future: increasing objective loot while reducing random-kill loot.

Red regions seemed too easy, especially for groups, so I've started adding stronger enemies to these areas. The first is the Crippler, a square fort, but I'm planning round and triangular ones as well.

The changes to the T.60 and the wormhole dungeons are responses to how easy it was to blast through these guys. Hopefully it should take a little longer now.

###[Build 125](http://grid12.proboards.com/thread/431/build-125)
_December 18, 2014_<br>

* Add craftable wormhole opening items
* Add 'Lucent Chamber' wormhole and its portal opening item
* Make item-opened wormholes last 15 seconds
* Make warp gate wormholes last 30 seconds
* Add core healing script for region boss redoubts
* Increase average fortress difficulty for yellow, orange, red regions
* Make green tiles drop from MX:10 and Q7

For 2 Omnium and 2 Polymatter you can now open a wormhole to the Lucent Chamber, which is a room crammed full of Drill Stations, Butchers and the bosses from the other wormhole dungeons. You must be outside of town and not standing on other players in order to open the Lucent Chamber.

###[Build 124](http://grid12.proboards.com/thread/430/build-124)
_December 11, 2014_<br>

* Add Omega Complex
* Reduce loot on Excluder
* Increase loot on Isolator

The Omega Complex is a new region boss for red threat level regions. Unlike most enemies, the Omega has no guns. Instead, it features bullet-hell style projectile waves, circling exploders, debuff-on-hit missiles, and bomblet dispersal when taking damage.

The loot changes for the maze region are the removal of augments from the door forts and the addition of a 20% chance of a tank unlock to the wall units.

Tim's project to upgrade the hitpoint system has turned out to hairier than we expected, but we should have that ready for the next push. After that our plan is to have him build a system that lets you craft wormhole-opening devices. Or warp gate activation matrices. Or spacetime tunnel actuators. Or dimensional portal instantiators. Or dungeon keys.

###[Build 123](http://grid12.proboards.com/thread/429/build-123)
_December 4, 2014_<br>

* Add MX:10 Subcommander for red regions
* Better position supply caches and subcommanders
* Add support for variable gun recoil

This week I built a new subcommander for red regions. He features some flying plane-like things that launch missiles. The planes use a new movement system which I built in Lua. Re-using this system should be pretty easy to do.

The square quest regions had previously been placed at a random non-empty location. Now the system tries multiple times to place the quest, taking the spot with the most forts in it.

Guns have always had 8 pixels of recoil, but this was hardly noticeable on large guns. I made it so that each gun can have its recoil specified separately. You can see the new recoil on (for instance) Drill Stations.

Tim is working on a revamp of the system we use to keep track of hit points. You have probably noticed that in combat, your hitpoints can swing wildly up and down. This is due to the technology we use to track hit points. The new system should eliminate this, and we plan to roll it out in next week's push.

###[Build 122](http://grid12.proboards.com/thread/426/build-122)
_November 25, 2014_<br>

* Add warp gates
* Add Contagion-class Despoilment Annex dungeon boss
* Add Q7 Subcommander

Warp gates are like a combination of wormholes and mineral deposits. They can be scouted, then later connected to the cleared area. When connected, the warp gate opens and leads to a dungeon. The Contagion waits inside.

The Q7 is a new subcommander for orange and red regions. It does a lot of self-healing, and as such will require a lot of DPS to deal with -- bring friends!

###[Build 121](http://grid12.proboards.com/thread/425/build-121)
_November 19, 2014_<br>

* New orange and red threat level regions
* Add region indicator to HUD
* Have GCT toss bombs at up to three targets
* Increase loot for Delta, Drill and Nova

The new region types are pretty much just like the old ones, just with fewer little forts and more big ones. We upped the rewards for scouting, minerals, supply caches etc, but we haven't made new region bosses or subcommanders yet. We do hope to get to that one of these days.

The loot buffs on Delta and Drill are due to those forts' recently increased difficulty. They each have a 10% chance to drop a tank (up from 1%). The Nova Power Unit now drops the same stuff that the Nova Cannons drop.

I've been working hard on our content tool (the "Maker") in the background, and I'm hoping that the changes will make it easier to make new bosses. We obviously need a few for the new region types, and I've been thinking that we've gone a long time without a new convoy or patrol. So maybe I'll get some new content like that out soon.

Tim's new project is to build wormholes that you discover and connect like minerals; with luck we'll push that next week.

###[Build 120](http://grid12.proboards.com/thread/424/build-120)
_November 12, 2014_<br>

* Classify regions by threat level: green, yellow, orange
* Add green regions
* Add missile firing script to Delta redoubts
* Refine graphics and numbers for minions of Drill, Alpha and Beta
* Buff Silver's shield regen delay
* Add Vela and Corvus shields
* Double the tracking range for blue ally arrows

The biggest change this week is the addition of the new green threat level regions. They should contain almost all small forts, with a few mediums. We added these because the difficulty of the "normal" regions has increased a lot over recent months with the introduction of all the flying missiles and bombs we've been putting in. It's now at the point where even veteran players can have trouble soloing, and new players are hit with a wall of frustration.

The new green regions are meant to be a place for new players, or solo vets. We've reduced the rewards you get for leveling towns, connecting minerals, clearing routes, etc in these regions. So if you have a group, we are hoping that you'll find it more rewarding to fight in the yellow regions. We are currently working on new orange and red threat level regions as well. The maze regions are still around and have been classified orange.

I spent a fair amount of time updating some of the oldest enemies in the game, the minions of the drill station and the alpha and beta processors. They got some combat upgrades, but they are still not very dangerous. I cleaned up the graphics as well -- they are less muddy and fuzzy and more clearly defined.

The new shield items are not all-around shields like the Pyxis is. We debated whether this was a pro or a con. The con argument is: they cover less of you! The pro argument is: they can recharge in combat because they have holes in them. So we made them the same strength as the Pyxis. The two new shields drop from the Annihilation-class Warp Relay in one of the wormhole dungeons.

###[Build 119](http://grid12.proboards.com/thread/423/build-119)
_November 5, 2014_<br>

* Drop storagespace and augment items at level 1 only
* Award 4% bonus per augment level
* Cap augments to level 4
* Lose one level of augment at death
* Reduce the level of storage items needed to unlock more space
* Delete all existing storage/augment items
* Delete all applied augments
* Revamp droplists for leveling towns
* Add Sinistron-class Robot Factory

This week the goal was to have all item drops be level one. We've decided that we like unmeld, but we also decided that unmeld and high-level drops don't work together.

Applied augments are now capped at level 4, which yields a 16% bonus for each stat. But your augments are decremented by one level at death (just for that tank, not all tanks). When maxed, the death penalty is 8x6=48 augment items, whereas a newbie with no augments loses nothing at death.

Storage items have new mechanics as well. The first four long-term storage slots require level 1 storage items to unlock. The next four require level 2 items, etc. You don't lose storage on death, and we still give you the first two storage slots for free. We are thinking that as we expand the types of collectible items, people will be needing more storage. Our calculations show that it should be easier to get storage under these rules, but we could be wrong so we plan to watch the storage situation carefully.

We didn't mess with droplists much. Eliminating high level drops means that big boss drops are not as generous as they had been; we felt that they were (a) too generous and (b) not generally recognized as such. That is, a level 12 item drop is about 1000 times better than a level 2 drop, but we didn't feel that people were getting 1000 times as much enjoyment from those drops.

One droplist we did rework is the one for towns. Expect to see more tanks dropping from towns, and less storage. However, not every town levelup will yield an item; you may get a prism instead.

Next week we plan to roll out an 'easy region': a region contain almost all small fortresses, with reduced rewards for things like town leveling, exploring and minerals. The idea is to give newbies or soloers a place to play. As we've increased the difficulty of the 'normal' region with Butcher missiles and Nova energy rings, it's become too hard to reliably find a fun place to play without a group. We hope the new region will help with that problem.

###[Build 118](http://grid12.proboards.com/thread/422/build-118)
_October 29, 2014_<br>

* Add Lua scripting system
* Add scripts for Drill Annex, Nova Power Unit, T.60
* Add new wormhole dungeon: Warp Relay Station
* Add Annihilation-class Warp Relay

This week we added a new enemy behavior scripting system. This system should make it a lot easier for us to add interesting behaviors to enemies. We celebrated by adding some scripts for a few old enemies, and we made a new wormhole boss. The Annihilation makes exploding bombs for 10 seconds, then rests for 4 seconds, then shoots missiles for 10 seconds, then rests another 4 seconds. But when his health goes below 25% he makes both bombs and missiles. This sort of thing would have been a big pain to do before the scripting system, so we are hoping to be able to add many more complex behaviors like this.

Next week we are planning to revamp the way both augments and storage space items work. Next push, WE WILL DELETE ALL AUGMENT AND STORAGE SPACE ITEMS. We will also reset everyone's augment levels to zero. The current plan is to drop both augments and storage at level 1 only. We'll give a 4% bonus for each augment level you have installed, with a level cap of 4. So, fully maxed, you'll see a 16% bonus from augments. But you'll lose an augment level on death, meaning that after a death you'll need to find 8 more augment items (for each of the 6 stats) before you can re-max. For storage, we'll require a level 1 storage item to unlock each of the first 4 slots. A level 2 storage item will be required for each of the next 4 slots, etc.

###[Build 117](http://grid12.proboards.com/thread/421/build-117)
_October 23, 2014_<br>

* Expanded death screen to show what you lose when you die
* Removed Runaways + Runaway Spawns

We removed Runaways because they were so infrequently found, and when they were, they were hard to capitalize on. We think dungeon mouths replace them as something discovered that you must act on quickly. The death screen has also gained a lot of information - it now shows you items, equipment, and prisms that you lost when you died. We plan on adding more information in the future, so if you have any ideas or things you'd like to be shown, let us know!

###[Build 116](http://grid12.proboards.com/thread/420/build-116)
_October 15, 2014_<br>

* Add death screen
* Chat death notification to all players
* Save chat across death and dungeon warp

###[Build 115](http://grid12.proboards.com/thread/419/build-115)
_October 8, 2014_<br>

* Make power cells drop
* Remove power cell recipes
* Add wormholes
* Add Decimator-class Annihilation Center and his Domain

Belatedly realizing that people are unlikely to work hard to gather materials to construct a 24-hour buff, we removed the power cell recipes and replaced them with drops.

Wormholes are a new way to get into a dungeon. While exploring, you may come across a wormhole. If you see one, you've got one minute to kill the fortress on top of it and go through by parking on the wormhole for 2 seconds. The wormhole leads to a new mini-dungeon: the Decimator Domain. Wormholes appear in non-maze regions, at the rate of approximately one per region: 1 in 900 forts sits on top of a wormhole.

###[Build 114](http://grid12.proboards.com/thread/418/build-114)
_October 1, 2014_<br>

* Fix bug concerning Thunderbolts and extra shields
* Add snap zoom
* Remove town arrows
* Show player arrows more often

Snap zoom (space key by default) zooms out 4 zoom levels, then zooms back in when you release the key. It's meant to help laptop users get a good look around without having to mess with Q/E or trackpad zoom. If you already had space bound (to say, teleport to origin) you won't have snap zoom until you bind a key using the wrench menu.

We got rid of town arrows to see if anyone would miss them. Instead we now show up to four blue arrows pointing to nearby players. The players have to be not on your screen, but within three fortresses. We can easily change the number of arrows and the range at which they work, so I'm interested in feedback on this feature. Player names are not shown. But do we really need them?

###[Build 113](http://grid12.proboards.com/thread/416/build-113)
_September 24, 2014_<br>

* Removed unused housing, generator, and regulator items.
* Display installed shields on the stats screen, for yourself and other players.
* Fixed Tank item name display.
* Allow you to choose which tank you install a shield on when you use it. (The tank must be unlocked)
* Add a 2nd slot to install shields into, the inner slot.

There was also a lot of refactoring behind the scenes this week, but these are the visible changes. Rob is continuing to work on anti-cheat code, while I'm moving on to work on some new discoverable dungeons that can be found in the overworld. We also plan to add some more options for extra shields you can install, now that the system has received some live testing.

###[Build 112](http://grid12.proboards.com/thread/415/build-112)
_September 17, 2014_<br>

* Add tooltips to items
* Remove item info panes from inventory and crafting screens
* Add installable shield item: Pyxis shield
* Drop tank unlocks on some city levelups
* Reduce convoy boss tank item drops
* Rename "Tank Class Unlock" items to "Tank" items
* Rename "Health Augment" to "Hull Augment"
* Rename "Cooldown Augment" to "RoF Augment"

Our first installable shield drops from subcommanders. Right now you can have only one extra shield installed at a time, and it goes on the outside of all your other shields. The Pyxis has strength of 50, but the strength gets multiplied by the item level, so you can get thick shields if you meld enough. Extra shields are per tank class, and you lose your extra shield when you die. Right now your installed extra shield isn't shown on your tank stats screen, but we plan to add that.

We added some tank drops for leveling cities, to give a way for intermediate solo players to get tanks. To compensate, we reduced drop rates on convoy bosses. As for newbies, I'm hoping that a combination of super easy tutorial dungeons plus open-world player trains should help them stay alive enough. But we'll worry about that later.

I continue to work on adding more anti-cheat code. If you get kicked from the server for no reason, you've probably found a bug in my anti-cheat code. I'd appreciate help finding these (such as last week's Dragon bug--thanks, Renenutet).

###[Build 111](http://grid12.proboards.com/thread/413/build-111)
_September 9, 2014_<br>

* Reduce unlock levels for (almost) all tanks
* Delete all tank unlock items
* Delete tank unlock buy offers
* Change all tank unlock droprates
* Only allow augment & module installs on unlocked tanks

The new tank unlock levels are:

0: Silver
1: Valkyrie, Predator, Phantom, Avenger, Trailblazer, Mustang, Spectre
2: Fury, Wolverine, Hercules, Hornet, Hurricane, Viking
3: Guardian, Minotaur, Paladin, Wildfire, Corsair
4: Cutlass, Kraken, Vindicator, Scorpion
5: Dragon, Thunderbolt

The new tank unlock item drop rates are approximately .5% from medium and small forts, 1% from GCT, Drill and Delta, 50-60% from convoy bosses and 100% from subcommanders. Region bosses always drop one tank unlock and they have a 50% chance for a second; region boss redoubts drop at 10-20%. As with modules, all tank unlock items drop at level 1.

We expect to make changes to both the unlock levels of the tanks and the drop rates as we get experience playing with the new system. Corsair in particular got moved up pretty high due to its boss-killing powers and history of suicide cheese, and we're not sure if it belongs there or would be fine with some buffs or what.

Tim's been hard at work on installable shields; we are hoping to launch them next week.

I've been working on cheat detection. I turned on some kicking of cheaters; but I'm worried that it may sometimes kick non-cheaters. If you get kicked for no reason, please let me know what you were doing at the time so that I can make adjustments. Also please note that the cheat detection system isn't finished, and cheating is still easy to do, and it's still not allowed. (I banned some cheaters this week.)

###[Build 110](http://grid12.proboards.com/thread/408/build-110)
_August 27, 2014_<br>

* Make module properties selected at install time instead of randomized
* Re-lock tank classes on death
* Reduce required level of several classes

As discussed in previous threads, we are moving to a re-lock-on-death system for tanks. Today was the first step. In about two weeks we'll revamp the unlock item drop tables so that only level 1 unlocks are dropped, and we'll further reduce the unlock item level requirement of most classes. At that time we'll also delete all the existing tank unlock items.

Today we also released a change we've been wanting to make to modules for a while. Instead of random properties, all modules are the same and you'll just choose the property when you install the module. As for why, the random properties turned out not to be as fun as we wanted, and this way seemed simpler.

###[Build 109](http://grid12.proboards.com/thread/405/build-109)
_August 20, 2014_<br>

* End trigger-based buffs when switching tanks
* Support non-square tiles in squadron HQs
* Make the white speedrun prize tile be a different shape
* Eliminate server hiccup when leaderboard is accessed

###[Build 108](http://grid12.proboards.com/thread/404/build-108)
_August 11, 2014_<br>

* Switch tiles in some dungeons to be fancier.
* Removed some deprecated messages when players join.

The new tiles are most visible in the Dimensional Octaweb, the new speedrun which rotated in this morning. It's a slightly different type of design, so please let us know how you like it. We're preparing to add more detailed tiles than the current empty squares to squadron HQs as well.

###[Build 107](http://grid12.proboards.com/thread/403/build-107)
_August 7, 2014_<br>

* Add two new speedrun maps
* Rotate speedrun maps and clear speedrun stats on Monday mornings
* Award a white tile to the speedrun champ each week
* Reduce cyan, red & green tile drop rates by about 50%
* Add icon graphics to tile placement buttons
* Show leader in /swho and /slist output
* Add burst graphics when certain duration triggers are active (overdrives, mainly)
* Fix tutorial hp glitch

We should now have a working squadron speedrun competition. The prize is a white tile. Display them proudly! We decided to wipe all the old speedrun data, so the first white tile should go out Monday. We'd like to display historic speedrun data, but it's going to be a larger project for sometime in the future.

###[Build 106](http://grid12.proboards.com/thread/398/build-106)
_July 30, 2014_<br>

* Add chat notification on entering an HQ
* Add red, green and yellow HQ tiles, plus drops and recipes
* Change drop rate of cyan tiles to 5%
* Add ability to remove tiles from HQ
* Add on-screen UI for HQ tile management
* Nerf Mustang total DPS from 84 to 73.3
* Add 1 second cooldown to /drive
* Reimplement overdrives for Mustang, Spectre, Wolverine, Avenger, Fury, Wildfire, Cutlass, Thunderbolt

This week Tim got some great new HQ tile features working. We now support multiple colors and there is a UI for placing and removing them. The UI still needs a little work -- the P/R buttons need icons. Red tiles from from convoy bosses (15%); greens drop from subcommanders (20%) and yellows drop from region bosses (20%). You can also craft reds and greens (but not yellows).

The overdrive work was not meant to change balance, but it undoubtedly has. Please let me know if you feel that any of them are over or underpowered.

###[Build 105](http://grid12.proboards.com/thread/396/build-105)
_July 23, 2014_<br>

* Add squadron HQs
* Add ability to place tiles in HQs
* Add HQ tile items
* Drop tile items from certain forts
* Add recipe to craft tile items

Use "/hq" to enter your squadron's HQ; use "/hq qq" to enter the HQ of squadron QQ. In the HQ, you can use "/private 10" to kick all nonmembers out for 10 minutes, and "/public" to re-open the HQ. A member can use "/pt" (place tile) to put down a tile in front of his/her tank, provided there is a tile in squadron storage. Use "/tileqty" to see how many tiles are in storage (this only works in the HQ for now). To add tiles to storage, use tile items, which you can craft from Omnium, or which drop from Aggressors, Butchers and Fatalities. When you use a tile item, the new tile goes into your squadron's storage, which any member can then place. Level N tile items yield 2^(N-1) tiles, so there is no penalty for melding.

Sorry about all the text commands; we hope to clean them up in favor of a better UI soon. We are planning to support picking up HQ tiles, as well as multiple colors and shapes for tiles. We are also going to give out special HQ tiles for winning the speedrun.

###[Build 104](http://grid12.proboards.com/thread/394/build-104)
_July 15, 2014_<br>

* Add squadron speedrun
* Change some overdrive triggers to use a new mechanism
* Make /schat work across multiple games (tutorials, speedruns, overworld, etc)

Speedrun is a squadon vs squadon competition: a dungeon which a five-player team tries to complete as quickly as possible. To start a speedrun, use "/speedrun". Up to four other squadmates may join you by typing "/speedrun" as well. The timer starts when someone drives out of the "starting plus", after which nobody else can join and no tank changes are allowed. Hitting Z or dying sends you back to the overworld; you can't come back to that same speedrun. The run is over when all of the fortresses are destroyed (not redoubts or minions). Successful runs are recorded on the leaderboard. Eventually, we hope to award prizes for speedruns. Maybe we'll switch out the map and give prizes once a week.

We noticed a strange bug in the speedrun: some scorpion missiles weren't hitting the drill station just to the east of the starting plus. If you notice this behavior, let us know.

Overdrives for Guardian, Paladin, Trailblazer, Phantom, Viking and Hornet were reimplemented, and will be slightly different than before. Please let me know if you spot anything egregiously out of balance.

###[Build 103](http://grid12.proboards.com/thread/389/build-103)
_July 3, 2014_<br>

* Add a bunch of stuff to /testdungeon

That's right, just one bullet again. Tim's been working on the dungeon editor, which allows us to draw dungeons and populate them with fortresses. Yesterday he spent an hour or two trying out some dungeon layouts and combining forts in ways you don't see in the overworld. There is no boss or big prize, but the test dungeon should at least be a little more interesting now.

###[Build 102](http://grid12.proboards.com/thread/386/build-102)
_June 24, 2014_<br>

* Create new dungeon infrastructure with limited driving surface
* Replace tutorial walls with limited tiles
* Add "/testdungeon" command to test new dungeon stuff

We are building this new stuff so that we can support squadron HQs, personal garages, dungeon crawls, "time-trial" challenges, clan-v-clan battle arenas and other fun features.

###[Build 101](http://grid12.proboards.com/thread/384/build-101)
_June 4, 2014_<br>

* Let Hornet lightning hit up to 5 enemies
* Reconfigure Mustang shields
* Change Mustang double shotgun from 200 to 300 damage
* Change Mustang flank lasers from 10 to 12 damage
* Change Valkyrie lasers from 14 to 13 damage
* Change Fury gun damage from 14 to 15
* Change Paladin DPS from 30 to 36 per gun
* Change Cutlass central gun damage from 60 to 70
* Change Kraken anti-minion gun damage from 30 to 35
* Change Kraken anti-everything gun damage from 60 to 65
* Change Vindicator gun damage from 15 to 20
* Change all small fortress hp to 450 (from 300-400 before)
* Change Wolverine shield refill trigger cooldown to 15 from 20
* Change Thunderbolt overdrive duration to 3 from 5
* Change Mustang turret rotation speeds to 1200 from 900
* Change Hercules turret rotation speed to 1800 from 900
* Buff shield thickness and/or delay on Mustang, Avenger, Hurricane, Hercules, Spectre, Paladin, Vindicator, Wolverine, Cutlass
* Change Thunderbolt shield recharge rate to 300 and 200 from 750 and 500
* Add Fatality-class Oppression Center (medium round fort)
* Fix bug when dragging control knob into center circle

The new fortress has a fairly dangerous short range gun. Stay back for best results.

###[Build 100](http://grid12.proboards.com/thread/383/build-100)
_May 28, 2014_<br>

* Add new sounds for player guns
* Add some new sounds for Nova complexes
* Display player info on mouseover
* Fix issues with large chats (such as /shelp)
* Nerf Thunderbolt sniper gun to 60 dps (from 70)

The user-visible stuff is not so amazing this week, but we made some big changes under the hood. We spent a lot of time working on the anti-cheat system, which will eventually allow us to remove the invite codes and open the game up to a wider audience. I'd estimate that we are about one-third finished with it.

###[Build 99](http://grid12.proboards.com/thread/382/build-99)
_May 21, 2014_<br>

* Show squadron tags on players
* Show squadron tags and names in stats page
* Display name and hp of moused-over enemies
* Rewrite pane system
* Fix bug where some armada boss kills weren't credited

To see mouseover info for enemies, you'll need to enable it on the options screen. Do we want this info for players too?

I spent a lot of time rewriting the floor pane system. It uses significantly less CPU and memory and as a result, pane fade is now permanently enabled. The system should be less sloppy about letting you get off of the center of your pane circle too. To make this work, I had to ditch the Starcraft-like creep pane decay, and replace it with an all-at-once system. I've noticed (but can't reliably reproduce) a bug that occasionally draws a normal (non-creep, non-town) pane in white. Let me know if you see it.

###[Build 98](http://grid12.proboards.com/thread/377/build-98)
_May 14, 2014_<br>

* Squadrons

That's right, just one bullet for the whole week. Squadrons are Grid12's clans and for now they are managed with chat commands. You can use "/shelp" to get a list of the commands. Each squadron has a name (alphanumeric + spaces) and a two-character tag (upper-case, alpha only). These must be unique among all squadrons. Anyone can make a squadron using "/smake". For now the creator is the sole leader and everyone else is a member. The leader can "/sinvite" others, at which point the invitee can "/sjoin" the squadron. The leader can "/skick" people out and any member can "/sleave". If the leader leaves, the squadron is disbanded.

Right now the only feature is a chat channel ("/sc hi guys"). But we hope to get more stuff working over time, including a graphical interface for managing squadrons, display of squadron tags on tanks, squadron leaderboards, squadron garages, squadron crafting projects, inter-squadron competitions, etc. But later.

###[Build 97](http://grid12.proboards.com/thread/376/build-97)
_May 7, 2014_<br>

* Fix ugly tank pictures in stats menu
* Show description for items being crafted
* Draw region icons in the shapes of the panes
* Randomize region buffs
* Make potion bonuses line wrap nicely
* Remove tooltips for vehicles and buildings
* Separate trigger duration and cooldown
* Show duration on trigger buttons
* Reduce cooldown bonuses on power cells

The biggest gameplay change this week was a change to the way trigger cooldown works. Previously, cooldown started as soon as you pressed the button. Now it starts after the duration (if any) of the trigger is done. This makes cooldown buffs easier to work with because there is no danger of "perma trigger". It also lets us graphically indicate the duration of a buff in the trigger button itself. We subtracted the duration from the cooldown, so there should be no change in overall unbuffed trigger fire rate. Cooldown mods and power cells will be less effective, but in my opinion they were too effective before.

###[Build 96](http://grid12.proboards.com/thread/375/build-96)
_April 30, 2014_<br>

* Rework the Vindicator
* Automeld newly crafted items if automeld is on
* Add info on material deposits to region tooltips
* Set all powercell/module bonuses to use multipliers greater than 1
* Fix bug that boosted trigger recharge on tank switch
* Kill off cloak and heal-over-time effects when switching tanks
* Add decorative shards when big enemies die (>5khp)
* Redo coin indicator text formatting

The Vindicator now uses fraction of hitpoints remaining to boost its burst. The minimum damage is 100, going to 500 when the Vindicator has zero hit points. The shield is a Herc-style one-piece, but can be recharged every 15 seconds. The HoT is now a healburst that affects nearby friends too. The lasers now do 60 dps total, up from 36. We would like feedback on the new Vind! During some of my tests, it seemed like it would be an OP scout, so I nerfed the shield refresh cooldown to 15 seconds from 10. [Edit: Also vindicators can't be healed by other players.]

Other than the shards (which you should see on voys, subcommanders and region bosses), the rest of the stuff is mainly bug fixes.

###[Build 95](http://grid12.proboards.com/thread/374/build-95)
_April 23, 2014_<br>

* Add power cell items and recipes
* Reduce common material requirement to level 5 in module recipes
* Sort crafting menu by item type
* Add information pane to crafting menu
* Add anti-homing-missile gun to Hurricane
* Reduce Thunderbolt laser module bonus to 1.05
* Slide player icons around

Tim's project this week was getting power cells into the game. You use a power cell to grant yourself a 24-hour buff. Each power cell has a different set of buffs and is constructed from a different recipe. If you meld power cells, the buffs get better by 1/3 of the base bonus per level. Using a second power cell clobbers any existing power cells you already had.

Power cells that reduce things (like a cooldown) currently have a hard limit of reduction by half. We hope to fix this next week. For example, we can cast a cooldown reduction as a rate-of-fire increase.

Power cells are meant to give you something to do every day, as well as giving crafting more meaning and adding value for the material items. We are thinking it might be fun later to introduce new kinds of timed buffs, say one-week buffs and 2-hour buffs. These would work like power cells, but they'd have different names (Fuel packs? Energy pods?) and you could have all three types active at once.

Hurricane gets to test out the anti-homing missile gun this week. It shoots the closest homing missile every 3 seconds. It won't hit straight rockets, Froot Loops or Batmen.

I hope everyone can agree that the Bolt nerf was needed. We left the lightning buff at 1.09.

###[Build 94](http://grid12.proboards.com/thread/370/build-94)
_April 16, 2014_<br>

* Remove crystal splinters and power crystals
* Remove some outdated /help info
* Remove total fortress kills leaderboard
* Lower minimum item price to .00001 coins
* Restrict prices to maximum 3 significant digits
* Replace all module recipes with simpler versions
* Remove recipes for housings, generators, regulators
* Rename cosmolyte to masstek
* Rename metacrux to betadyne
* Add new icons for uncommon and elite materials
* Sort items more logically in inventory and store screen

We finally ditched crystal splinters; the crafting system will supplant them. Tim's working on some interesting new craftable consumables for next week.

We haven't recorded the total fortress kills info for a few months, which is why the leaderboard wasn't updating. We decided to just throw it out.

I spent a little time today cleaning up prices, limiting them to 3 significant digits. You'll no longer be able to type in prices like 1.0000001. If you want to outbid a 1.0 buy offer, you'll need to offer 1.01.

We decided that the module recipes were way too complex and required too much space. The new recipes are build directly from materials (no housings or modulators) and each requires only 2 different types (one common, one noncommon). Module recipes now require 7 to 10 slots total. In an attempt to help with clarity I also renamed a couple of materials and changed some icons to reinforce the rarity relationships.

###[Build 93](http://grid12.proboards.com/thread/367/build-93)
_April 10, 2014_<br>
* Add crafting ("synthesis")
* Add 12 raw material item types
* Add 18 component item types: 6 housings, 6 generators, 6 regulators
* Add 43 formulas for synthesizing components and modules
* Add star-shaped smoke bursts

The big deal this week is of course the new synthesis system, which makes it possible to construct modules for your favorite tank class.

There are 12 raw materials. 6 of them are the "common materials": protogen, antitron, hypermetal, transgas, photonite and nanocyte. These are guaranteed to drop from mineral deposits according to the pane shape of the region (there is also an approximately 50% chance of a second common drop). The other 6 materials are the "noncommon materials", and they are divided into 3 groups: uncommons (alphadyne, metacrux), rares (enertek, cosmolyte) and elites (polymatter, omnium). Each group is about half as common as the preceding group. These also drop from mineral deposits, but at a much lower rate (about a 25% chance or getting a noncommon). However, each of the noncommon materials has a pane shape associated with it, and drops at double the rate in those regions.

A module is synthesized from a housing, a generator and a regulator; there are 6 of each for a total of 18 components. Each component requires one noncommon material item plus several more common materials. We've set up the module formulas so that the housing, generator and regulator require a total of one elite, one rare and one uncommon material, so that the total work required to build each module should be about the same.

The synthesis UI is bare-bones for now. It doesn't show you the total requirements for a module by chasing down all the requirements for sub-components; you have to do that manually and I guess write it down and add it up yourself. The UI should also help you buy, meld and unmeld the stuff you need, automatically liquidating the leftover bits that won't fit in long-term storage.

We realize that set of formulas and materials and components are complex and that it might more efficient to just farm modules from region bosses. After we get experience with the system we'll adjust the formulas. Also, we plan to add whole new classes of stuff to synthesize (fuel, weapons, ammo ..) which might make protogen and enertek worth collecting even if not for modules.

###[Build 92](http://grid12.proboards.com/thread/365/build-92)
_April 2, 2014_<br>

* Randomly assign each region one of six pane shapes
* Replace explosion texture with glowy-vector square
* Give flares random speed
* Make Valkyrie shotgun brighter
* Buff Valkyrie's front shield thickness, regen delay and regen speed
* Make death explosions be the color of what died

Tim spent the week doing invisible prep work for our new crafting system, which we hope to roll out next week. I spent most of my time working on visuals. The idea behind the changes is that Grid12 is "made of vectors" and so everything in the world (as opposed to UI) should be drawn with them. At this point, pretty much the only thing that isn't drawn that way is the laser beams.

I gave Valk another little buff, but I think it's going to need more love later on.

As for crafting, the current plan calls for mineral deposits to drop basic crafting materials instead of storage space. The exact list of what drops will depend on the pane shape of the region. From these basic materials you can build intermediate components, and from these you can craft modules. All of this stuff can be bought and sold on the market as well. We figured this would be a quick and easy way to get the crafting system started. The UI is going to something of a pain at first, as it won't auto-buy or auto-unmeld the materials you need. But we figure we can improve it later. If the system works well, we hope to add many other things to craft, such as equipment, fuel, ammunition, etc. Also, we'll get rid of crystal splinters sometime.


###[Build 91] (http://grid12.proboards.com/thread/363/build-91)
_Mar 26, 2014_ <br>

* Add unmeld
* Make Juggernaut shoot missiles in 4-shot salvos
* Add flares in towns
* Add rudimentary support for window resizing
* Add unlock level to tank menu tooltips
* Recolor Kraken's aux laser
* Show chat menu on pagedown even if already at bottom

Unmeld has no cost and just requires that you have enough long-term space to hold the results. We decided to disallow it for modules, so that players wouldn't feel obligated to unmeld and remeld endlessly until the right stats came up. We've decided to (someday) implement module stat choosing at install time, and when we do that, we'll turn on unmeld for modules.

We can now resize the game in Flash Player and it works pretty well. One thing that doesn't work is enemy tooltips. This is still experimental so we don't expect it to work in all cases and we definitely expect there to be weird bugs. Also we didn't enable resizing on the grid12.com website, so you'll need to use your own projector or whatever to make resizing happen for now. We'd appreciate feedback on this.

[Using Chrome, you can zoom with Ctrl-mousewheel before clicking "Play" and hopefully get decent zooming.]

"Flares" are little lifeforms that show up in towns. They have no game consequence and are just meant to be decorations.

###[Build 90] (http://grid12.proboards.com/thread/359/build-90)
_Mar 12, 2014_ <br>
* Buff Valkyrie's two front lasers
* Buff Fury's shields and mine damage
* Buff Kraken's general purpose laser
* Nerf Thunderbolt's sniper laser
* Nerf Guardian's laser
* Nerf Scorpion's salvo and homing missile damage
* Totally reimplement chatbox
* Reimplement supply caches and subcommanders

DC prep occupied a lot of my time this week, but I made a few balance tweaks. Fury got significant changes that should make it more Phantom-like: tough with subpar laser DPS but with some decent damage triggers. Valkyrie doubles its laser DPS but it may still be underpowered after the tweak. Kraken is in a good place now I hope. Thunderbolt lost 6.6% laser DPS in sniper mode; Guardian lost 10%. Scorp homing missiles lost 20% damage and salvo missiles lost 16.6%. As always, the goal of these adjustments is to increase the number of viable tanks by buffing the UP ones and nerfing the OP ones. We'd appreciate feedback on the changes. (Also for those who saw "buff Spectre" on the roadmap, I always get Spectre's and Valkyrie's names mixed up in my mind for some reason. I don't plan to tweak Spectre soon.)

I refactored supply caches and subcommanders to use the rectangular target area code I built last week. The only changes you should notice are that caches and subcommanders should always be fully inside their region, and that the "center" fort need not be alive.

Tim spent much of his time this week redoing the chatbox. It now fades out chat-by-chat and should be much less intrusive when new chats appear. He also implemented Home and End.
<i>Around the time of this update, the developers took a trip to GDC, which is why build 91 was postponed for a week.</i>

###[Build 89](http://grid12.proboards.com/thread/358)
_Mar 6, 2014_<br>
* Add new keyboard-remapping facility
* Add new "war materiel" quests in maze regions
* Increase required convoy boss kills to 250
* Fix bug where some missiles were not flying

Tim worked long and hard on the keyboard remapping stuff. Let's reward him by finding bugs in it! (We are already aware that unbinding a primary key will cause the secondary key to "move over" into the primary slot.)

I added 3x5 quests to the maze regions. They will start to appear after a maze is 20% cleared, at a 5% chance per fortress kill. I'm hoping (after some refactoring to have supply caches and subcommanders use the same new code) to add some more map-based minigames to the maze region.

###[Build 88](http://grid12.proboards.com/thread/354)
_Feb 26, 2013_<br>
* Eliminate item loot for mineral discovery
* Show store sales in red in price plots
* Fix paleobug #1: server-freezing socket descriptor leak
* Fix paleobug #2: city won't level up
* Nerf Exterminators
* Make Excluders physically block movement
* Reduce level of Isolator wall "big drops" from 12 to 11
* Reduce "convoy waypoint" module drop rate to 1%

Not much visible this week, due to illness and also the large amount of refactoring and prep work for new features. Tim spent almost the whole week building the underpinning for keyboard control remapping. I threw away a ton of old code relating to VPs and kill credits and gridshards. I also spent a lot of time hunting down ancient bugs.

Price plots now show "store" sales in red, and "liquidates" in black. I'm hoping this will help people understand pricing a little better.

I reduced some loot drops that were out of balance. I also made changes to maze regions to encourage people to fight their way to the middle, rather than cheese their way in. I am hoping to introduce some subcommander/supplycache style features in the maze region soon.

###[Build 87](http://grid12.proboards.com/thread/351)
_Feb 19, 2013_<br>
* Add more zoom levels and remove the 100ms wait between zooms
* Make X35 exploder more visible
* Make Omicron Gunship faster and have it do AOE damage
* Add whisper command
* Give prizes when clearing forts near convoy routes, sometimes
* Give items when discovering routes and towns
* Add Oblivion-class Doom Fortress
* Add options screen

In the latest installment of the zoom saga, I re-added more zoom levels but removed the delay between zooms. The result of this is that you can zoom much faster and with more control using a mouse wheel on a Win 7 PC. But keyboard zoom, Mac zoom, and trackpad zoom are possibly made worse. Please post your opinions along with your setup.

You can now do private tells with "/w Rob you are the best!". It should also work if you give a unique prefix of the recipient's name. We didn't implement /ignore yet. I'm hoping that since this is an invite-only private alpha, it won't be needed for a while.

I wanted to explicitly reward the clearing of convoy routes, so there is now a reward you can get when you kill a fortress within one fort-space of a route. 10% of the time, you'll get an augment; 3% of the time you get a module.

The new Doom Fortress fills the middle of the maze regions and occasionally takes up wall space. It has an X35-like AoE attack which I'm hoping will somewhat mitigate the advantages of large groups.

Tim started on an options screen. Right now it replaces all the keyboard options. He's hoping to get key remapping in there soon. We can also potentially use it for zoom-control setup someday.

I made a behind-the-scenes change to how the server handles cross-domain policy files. This topic is incredibly boring, so I won't go into it. But if you have any new trouble connecting to the server, please let me know.

###[Build 86](http://grid12.proboards.com/thread/337)
_Feb 12, 2013_<br>
* Add 'L' key switch to disable a lot of lasers and effects
* Add smoke bursts when buildings are destroyed
* Fix bug where new players couldn't see other player icons until they moved

I built a new zoom system too, but when we deployed it we realized that it didn't work. We were going to add back a bunch of zoom levels and let you skip a lot of them when shift-scrolling, but it turns out that Chrome was not letting shift-scroll events get to the Flash program. So we'll need to re-think this.

###[Build 85](http://grid12.proboards.com/thread/333)
_Feb 6, 2013_<br>
* Tone down pane colors
* Add lifeforms in cleared regions
* Add smoke (use 'B' to toggle this)
* Wink game objects in and out
* Add new patrol: Brimstone-class Doomvessel

This week Tim continued working on our content-building tool. He made an armada editor, which he then used to create the Brimstone-class Doomvessel. We also renamed the other patrol; it's now the Dreadfang-class Doomvessel.

I darkened the background colors a bit because, hey, they're BACKGROUND colors. Let me know if you still think they are too bright.

The little lifeforms are meant to indicate that a region has been restored to health. They don't have any gameplay value.

Smoke is still a little experimental. I'm pretty sure it impacts performance for a number of people, and I'm not sure the little vector squares are what it should look like. Although Tim recommends letting people find items that change the smoke into tiny diamonds or hearts or skulls...

The winking is something I've wanted to do for a while, to emphasize that the Grid is a weird place, where things don't really exist until you get next to them. Performance impact should be negligible except for those using the software renderer.

###[Build 84](http://grid12.proboards.com/thread/328)
_Jan 29, 2013_<br>
* Replace all ground tiles with new "glowy vector" substitues.
* Change a few enemy colors to improve visibility on new backgrounds
* Kill off starfield background
* Make Spectre a little smaller

Tim continued working on our tools this week while I made a pass over the ground tiles. The goal was to draw more of the world in the vector style, as opposed to the whatever-it-was style we were using for the tiles before. We'll probably make a few more cosmetic changes like this next week.

###[Build 83](http://grid12.proboards.com/thread/327)
_Jan 22, 2013_<br>
* Remove subcommanders and supply caches from maze regions
* Remove escape flotillas from "normal" regions
* Put 3 towns in each maze region, in the hallways
* Add Exterminator-class Missile Station for the maze halls
* Stop GCT minions from vanishing when GCT dies
* Reduce Trailblazer gun to 70 dps
* Add Desolation-class Security Post (medium square)

This week we again spend most of our time on internal work. Tim continued sprucing up the Maker, which helped me to get a couple of new fortresses done this week. I made the changes in subcommanders, flotillas and towns largely because it was now possible to do so, due to some internal refactoring I worked on this week.

I changed Blazer mainly because of the unexpected utility it had against convoys. If scouting becomes too hard, we can try to come up with a different buff that won't affect combat.

###[Build 82](http://grid12.proboards.com/thread/325/build-82?page=1&scrollTo=4115)
_Jan 15, 2013_<br>
* Add new Excluder-class Barrier Unit to the Maze Region
* Make homing missile red and orange
* Increase size of Butcher's missile
* Fix longstanding bug which temporarily disappeared crystals at game victory

This week Tim worked a lot on the Maker, our internal content creation tool. This work, while not visible to users, should streamline or ability to create new enemies, tanks, etc. I spent a lot of time this week refactoring the internals of the game server. This work was also invisible to users, but still critical.

The new Excluder sits in the "doorways" between the corridors of the maze region. Look for it!

###[Build 81](http://grid12.proboards.com/thread/323/build-81?page=1&scrollTo=4098)
_Jan 8, 2013_<br>
* Add Aggressor-class Dronebase
* Add Butcher-class Missile Station
* Fix bug which disconnected users who used triggers exactly when they finished cooling down

We are planning to spend the coming week improving our content editor, which should make it easier to provide more tanks, enemies, etc in the future.

###[Build 80](http://grid12.proboards.com/thread/320/build-80)
_Dec 19, 2013_<br>
* /who now displays the number of users logged on.
* Sped up and reduced lag caused by opening the leaderboards.
* Juggernaut now shoots homing missiles.
* Added a new Level 17 player tank, the Scorpion.
* Added the Tormentor-class Missile Station, a new long-range fortress that spawns on the map.

This week, we've redesigned and re-released the Scorpion. It has a variety of explosive missile triggers, and an invisibility trigger for defensive purposes. We also have made a new fortress, which can shoot long ranged projectiles at players even if they're a fortress away. We're hoping this makes for some interesting and exciting situations on the standard map.

###[Build 79](http://grid12.proboards.com/thread/316/)
_Dec 11, 2013_<br>
* Make missile collision use the convex hull of both the player and the missile
* Make patrol icons and compass indicators orange
* Attempt to smooth out missile jitter
* Draw player icons in black if they can't be teleported to
* Add weapons, redoubts and loot for Electrocutor
* Slightly buff DPS of Mustang, Wolverine, Wildfire, Viking, Fury
* Slightly nerf DPS of Trailblazer
* Replace Viking leap with a bomb

We spent some time working on missiles this week: improving the collision detection, making them less jittery, and putting more of them into the game. The Electrocutor has a lot of them now, but it's still really easy to kill. We'll probably work on him more later.

We added an indicator for the teleport restrictions. Let us know it it's making sense. The other option is a red circle on the map which shows where you can't go.


###[Build 78](http://grid12.proboards.com/thread/313/build-78)
_Dec 4, 2013_<br>
* Fixed a visual bug when receiving coins as loot
* Improved missile collision algorithm and visual effects
* Changed how other players burst/shotgun triggers are shown to be more accurate
* Increased healing of Isolator Class Barrier Unit
* Added Missiles to Isolator Class Barrier Unit
* Increased lifetime of missiles fired by Juggernaut, Punisher, and Despoiler Outpost
* Prevent players from teleporting back to a location they recently teleported away from

This build has some small changes that should improve general visual accuracy, but the biggest change is the new teleportation rules. Here's how they work: when you teleport, for 20 seconds, you cannot teleport back to any player within 5 squares of where you teleported from. These rules attempt to prevent the cheesy strategy of teleporting out of a fight, healing, and teleporting back in (sometimes repeatedly). We never want you to be unable to teleport out from a fight to safety, so teleporting to a town can never be prevented by these rules. Right now, there is no visual indicator of these rules, but we're considering ideas like placing a large circle on the map showing where you teleported from (and thus can't teleport to), and/or recoloring the player icons that are in the prevented area. We're definitely looking for feedback on these rules, both in terms of how it changes encounters by doing what it's intended to, and in terms of cases where it prevents you from playing with your friends when you want to.

###[Build 77](http://grid12.proboards.com/post/3966)
_Nov 21, 2013_<br>
* Add level 16 tank: Dragon
* Add level 18 tank: Guardian
* Add new region map

This week we pushed a preview version of a new region map. One in ten regions uses the new map, which has impenetrable walls made of Isolator-class Barrier Units, except for a few pathways which contain normal forts. Bashing in to the center gives you access to the Electrocutor-class Power Unit. Kill that, and the walls become mortal again, killable for loot. We didn't have time this week to make new forts for the pathways, but we decided to launch the new map anyway. We hope to build new forts for this purpose later. We are interested to know whether this concept is fun -- should we invest more work into the idea, or try something else?

###[Build 76](http://grid12.proboards.com/thread/309)
_Nov 13, 2013_<br>
* Add Thunderbolt tank
* Fix stuttering movement under fire on some machines
* Add ability to see others' tank stats
* Change Bore Auger Patrol graphics

The Thunderbolt is a new level 20 tank. It has two modes: sharpshooter and brawler. We hope you'll enjoy it.

The other big project for the week was the addition of a way to see other players' stats. Click the magnifying glass button bring up the dialog, where you can click on others' names, or use the search box to find people that are not logged on.

We also fixed a very lame bug (sorry) that was causing performance problems for a lot of people. Please let us know if you see this again.

###[Build 75](http://grid12.proboards.com/thread/308)
_Nov 6, 2013_<br>
* Add Escape Flotilla
* Fix some bad module bonuses (thanks Zub)
* Update on-join message and /help

Each region has three escape flotilla warp zones, which players must discover. Each of these warp zones will spawn a flotilla sometime in the second half of the region's lifetime (50-95%). The flotillas try to fly away from Origin until they reach enemy territory. Kill them for loot.

Tim's working on a new level 20 tank for next week, the Thunderbolt. Although it might change, we want to share the current design. The tank has two different modes: long range sniper (Hornet-like) and short range brawler (Phantom-like). The first trigger switches between the modes. The other triggers (weapon overdrive, shield recharge, mine toss) act differently depending on the mode.

I continue to spend much of my time implementing user-invisible anti-cheat mechanisms in preparation for getting rid of invite codes. It's not fun but it has to be done.

###[Build 74](http://grid12.proboards.com/thread/306)
_Oct 30, 2013_<br>
* Reduce X35 minion spawn rate
* Increase ORB-13 minion spawn rate
* Redo T.60

###[Build 73](http://grid12.proboards.com/thread/303)
_Oct 23, 2013_<br>
* Add ORB-13 subcommander
* Add T.60 subcommander
* Reduce number of Dreadfang Fighters, but increase their strength
* Increase Dreadfang Carrier's hitpoints
* Have Dreadfang attack only when players are in combat
* Make patrols do a quarter circle (not a whole circle) before disappearing
* Buff Vindicator shieldburst and leapburst
* Have X35 regenerate more minions, instead of not

###[Build 72](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=300)
_Oct 16, 2013_<br>
* Add Dreadfang Carrier Patrol
* Fix buggy concentric supply caches & subcommanders
* Replace Trailblazer turret switch with blink
* Turn on Trailblazer gun all the time
* Reduce Phantom total dps from 90 to 80
* Increase Viking shield regen rate
* Nerf Minotaur's general purpose laser
* Buff Kraken's antivehicle gun

The new "patrol" mechanic spawns armadas randomly about once every 20 minutes. They target midlevel and higher players that are near wilderness areas. The first patrol is the Dreadfang Carrier, which has no guns, but launches lots of Dreadfang Fighters. This feature is new and pretty rough around the edges, and we'd like feedback.

###[Build 71](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=299)
_Oct 9, 2013_<br>
* Increase convoy tank unlock drops by one level
* Fix bug with swirly camera and supply cache icons
* De-specialize Cutlass and Kraken a little
* Add new miniboss: X35 Subcommander
* Spawn supply caches 3 at a time, randomly, as 3x3 boxes
* Cutlass and Kraken got their specialized anti-air and anti-minion guns nerfed, and their general-purpose guns buffed. Cutlass should be less useful against convoys now, but I'm hoping both tanks will be more useful in general situations.

The new miniboss spawns when a region is 75, 80, 85, 90, and 95% clear. It's a 5x5 box which you must clear to fight the boss. You get a tank unlock prize for clearing the box, and he drops loot like a convoy boss. The 75% regionboss was eliminated.

Supply caches are about 1/3rd of their previous size, and they spawn in threes. Once a region is half cleared, each fortress kill has a 2% chance of spawning a group of supply caches -- so expect 9 spawns per region. Our hope is that they'll overlap sometimes (even with subcommanders) to provide interesting combos.

In general, we're pleased with the new on-map minigames. We hope to add more over time. However, Tim is hoping to get a new "patrol" or "hunter-killer squad" feature working next.

###[Build 70](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=294)
_Oct 2, 2013_<br>
* Remove automeld from short term storage
* Sort long term storage by type/level
* Allow short term storage to sort by time left or type/level
* Add supply caches
* Add Vindicator class
* Increase Phantom outer shield delays by 1 second
* Let minions wander approximately twice as far from their home forts
* A supply cache appears when a region reaches 50% cleared. Another shows up at 55%, 60%, etc up to 95%. 

We'll probably play with these percentages over time. Clearing all the forts in the box yields a tank unlock item. We are hoping to add a version of this next week which spawns a boss when the box is cleared. (The box spins incorrectly in swirly-camera mode. We'll try to address this next week.)

The Vindicator is the first of the level 20 tanks. The plan is to add more of these over time. He's designed to be harder to use but with a bigger upside for those who can master him.

We increased the minion wander distance in order to make it more difficult to build long skinny paths through enemy territory, and to make it less viable to make a safe spot by killing a single small fort.

###[Build 69](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=290)
_Sep 25, 2013_<br>
* Complete 3 module properties per tank class
* Buff Quantum Carrier loot to Ion/Flux levels
* Give XP instead of items for exploration
* Give convoy final loot as a prize instead of a loot bag
* Stop showing personal stats in region tooltips
* Give minerals a game object
* Add a zoom level
* Give tank unlocks for leveling towns

###[Build 68](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=289)
_Sep 19, 2013_<br>
* Implement some module bonuses
* Add mineral deposits
* Give rewards for leveling towns
* Fix bug where some towns wouldn't level up

We did a larger than average amount of work under the hood this week. We expect that this will continue as we start implementing anti-cheat code and otherwise robustifying things in preparation for a wider release.

Tim implemented many but not all of the module bonuses. Any module that doesn't say "property A" or "property B" is working. Bonuses are typically 5% per +, with a cap of 10 pluses per property. So if you have +5 shield strength and +6 shield strength modules installed, you'll only get 10 pluses worth of benefit. We expect to have 2 properties defined per tank class by build 69. We plan to add 3rd, 4th, etc properties, but we are not sure if we'll do it in 69, 70, or much later.

Mineral deposits are little blue squares that scouts can discover. Connect them to civilization (like you would with a town) to get a reward. Currently they only show up as map icons, but we plan to add game objects for them soon.

Minerals are the first feature of a set of mechanics we are calling "map-based explicitly-rewarded minigames". The idea is to reduce the mindless lawnmowering of enemies in favor of map-based objectives. Other examples might be a square of 25 forts which you can clear out to summon a boss, or a fortress that a town wants you to kill for a reward, or a chain of forts (each leading to the next) which you kill in order to start some event. All of these objectives are marked on the map so that everyone can participate. The idea is that after they players have done enough of these objectives, the region can be easily finished off to bring on the zeta/omicron.

###[Build 67](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=281)
_Sep 11, 2013_<br>
* Enable installation of modules into tanks
* Re-randomize module properties at buy/sell
* Remove all but 6 of the 23 zoom levels
* Debuff groups of fortresses that are cut off from the main mass of enemies
* Eliminate gridshards
* Eliminate buildings & their sockets
* Eliminate town wealth display in tooltip
* Automatically level up cities to fit cleared radius
* Set max city level to 12
* Give maxed-out cities a new icon
* Color all cities blue except unconnected level 0 stubs

This week Tim pushed forward with the module project, building the UI and database components that allow you to install modules into your tanks. They still don't do anything, but he's hoping to get that part going in the next build.

I removed most of the zoom levels. I really like this change, but I'm wondering if people miss any of the levels or wish we had fewer still. Please let us know!

If you can clear a ring around a group of enemies, they take 50% hits to speed, turn rate, turret turn rate, minion creation rate, and max minions. Is this fun? Is it exploitable?

This week I also removed gridshards and buildings. You now level towns by clearing the surrounding area, and you debuff enemies by ringing them. There is not currently a prize for leveling a town, but we're thinking that perhaps we'll add one next week.

###[Build 66](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=277)
_Sep 4, 2013_<br>
* Fixed a display error with the minute display of short-term items
* Added a new Region Boss: Omicron Complex
* Spawn an additional region boss when region is 75% cleared
* Fixed some broken vehicle radii
* Changed Module Slot unlock levels to 15, 25, 40, 60
* Modules now generate with randomized properties
* Module properties display in the popup menu for an item in the inventory

This week, we have more changes to introduce module items. Modules now generate and display properties, and these can be viewed in the inventory menu, although right now, we just have placeholders in for each tank. We also rescaled the levels at which module slots unlock. This may mean that some previously unlocked slots are now locked.

This week also adds a new region boss, the Omicron Complex. This boss spawns as an alternative to the Zeta, and we hope you enjoy the challenge of figuring out how best to take down this enemy. Furthermore, we are now spawning a second region boss when regions are just 75% cleared, so this should give you more chances to get a crack at these bosses.

Next up for modules will be the ability to actually install them into your tank.

###[Build 65](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=271)
_Aug 28, 2013_<br>
* Buff Mustang side shields
* Buff Silver small gun DPS
* Buff Wolverine shield thickness and delay
* Buff Wolverine main gun a little
* Reduce Viking shield delay
* Allow reload to occur even if clip is not empty
* Give Viking a Hurricane-like shield refill
* Buff Hurricane DPS
* Add healgun to Hurricane
* Replace Hurricane immobilize with explosion
* Buff cooldown on Hurricane target limit trigger
* Change Phantom invincibility to cloak
* Change Phantom immobilize to gun overdrive
* Make Phantom shield refill do only outer shields
* Buff Phantom inner shield delay
* Buff Phantom shield thickness
* Buff Phantom hp
* Don't paint enemy region icon sprites for faraway regions
* Add module items
* Add leaderboards for most total xp and most tank xp
* Show module item slots on tank stats menu
* Add Quantum Carrier convoy

I did a lot of buffing this week to improve some of the poor, sad, underplayed tanks. I think it will be interesting to see whether they get played more now. [Silver and Mustang are still not up to the level of the others, but that's on purpose.]

Tim began work on module items. Module item drops should be about half as common as coin drops, and they'll always be level 1. You can meld and trade them as normal. He also added a display of unlocked item slots on the tank stats menu. Right now we have the slots unlocking at levels 5, 10, 15 and 20, but you should expect that to change and for xp to be wiped in the coming weeks. Eventually, each level N module item will have a random collection of N pluses(such as, +2 bomb cooldown, +1 healing for a level 3 Hercules module), and you'll be able to install them into the slots with the Use button. The random properties will reset when an item is bought or sold on the market.

###[Build 64](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=268)
_Aug 21, 2013_<br>
* Only show convoys on map when they are near a player or town
* Have convoy routes go away after 50 boss kills on the route
* Color convoy routes (yellow through orange to red) to show kill progress
* Put convoy route radius multiplier back to where it was in 62 (.5 of a region)
* Add a per-tank-class XP-like mechanism
* Add a small item drop chance to convoy minions and fortress redoubts
* Reduce item awards for discovering towns and routes to level 7+
* Added item awards for discovering a region, clearing a region and connecting a town
* Made all item awards "social" for everyone near the awardee
* Remove VP award notification at region clear
* Require a "skirt" of cleared land outside a town before it can level
* Make pizzas immune to immobilize
* Make GCT, drill station, delta and the 2 largest zeta buildings immune to disarm
* Add another .5 second to zeta bomb delay
* Allow rural tank switch, at cost of putting all triggers on cooldown

The big experiment this week is only showing convoys when they are near players or towns. The detection radius is about 3 fortress widths, measured from the player or edge of the town to the center of the convoy. I'm hoping that this will both reduce the convoy icon spam and increase the importance of leveling certain towns, while encouraging the playerbase to select strategic sections of the convoy route to turn into chasing lanes.

We are hoping that having the routes dry up and disappear will give a sense of completion, as well as eliminating the visual clutter associated with the mostly-useless inner routes in the late game. We are also hoping that the new route colors will help players identify which routes will most benefit from additional lane-building.

We've also started working on an XP-like system (or maybe it's like frequent-flyer miles?) where you get points on a per-tank-class basis. Currently you get 1% of any gridshard pickup in XP. We are thinking that the XP will someday unlock slots in the tanks into which you can socket items. We are also planning to do an XP reset in a few weeks, after we evaluate how the pickup and leveling formulas are working.

In response to feedback, we rescaled the scouting rewards and added more, and we made them go to everyone nearby in the same way loot does (one fortress width).

We are also experimenting with tank switching outside of town. We are considering adding the trigger cooldown penalty to in-town switches as well (feedback welcomed on this).

###[Build 63](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=258)
_Aug 14, 2013_<br>
* Added a new tank, the Kraken
* Reworked the old Augments Menu to disallow purchasing of augments with VP.
* Removed VP indicator from HUD
* Made convoy routes spawn convoys less often, but made them more common.
* Buffed Trailblazer gun
* Display Convoy Routes on the map
* Added an item reward and shoutout for discovering Convoy Routes and Towns

This week, we have another new tank, the Kraken. This tank specializes in killing smallish vehicles. Please let us know if you think it's too strong or too weak.

Based on your feedback, we've redone the Trailblazer gun to hopefully be more effective. Give it a try again and let us know.

As Convoy routes were spawning Convoys too often, we've increased the delay between spawns, but we have made more of them appear on the map in order to compensate. Because of this change, we've also had to declare victory on the current map, so this build will start a fresh map. This gives you a chance to try one of the other new features, item rewards for discovering convoy routes and towns. These are given to the first person to discover a route or town, and are pretty nice, so we hope they incentivize players to search these things out. Convoy routes also are displayed on the client now as red lines, to help you plan your clearing activities and see where a convoy will go.

Finally, this week we have removed the ability to purchase augments with Victory Points. Because of this, there is no longer any need to display your victory points on your screen, so the HUD has been updated accordingly. The new menu that replaces the augment menu is likely to be expanded to display more in-game tank stats later on.

###[Build 62](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=254)
_Aug 7, 2013_<br>
* Add Minotaur tank
* Add new icon for invincibility triggers
* Replace Trailblazer blink with gun activation trigger
* Change cross building and super tank in to the Nova fortress
* Increase triggering range (but not throw distance) for Zeta bombs; reduce bomb damage; increase bomb delay
* Show market plot even if you can't afford to buy an item
* Fix bug where automeld long-term wasn't melding with newly picked up items

The Minotaur is meant to be strong at clearing forts, but weak to flyers. Its effectiveness vs the Zeta is not really known. Please let us know if you think it's too strong or too weak.

The Trailblazer now has a gun! But it only affects minions, not buildings, and you can use it for 15 seconds with a one-minute cooldown. Best employed to keep pesky flyers away when trying to heal at a Watchtower. We'd appreciate feedback on this.

The old Super Tank and Cross Building were a mess of special case code. I cleaned all that out and reimplemented them using the fortress code we use for almost everything else (except Drill and GCT). It doesn't act completely the same, particularly the drones, but I hope it'll still be fun. The new "Nova Cannon Emplacements" are now buildings (not minions), so their numbers will not be reduced by facilities. The drones don't disappear when you take down the cannon. The Nova Power Unit now has 5x the hit points and a lot more healing power too.

I made some more Zeta changes. The idea is to reduce accusations of bomb-dragging by having the bombs tossed more frequently but with less accuracy and more delay. I also hope that these changes will also encourage tactics other than the "hornet's nest". Let me know if you think the encounter is improved or worsened.

###[Build 61](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=251)
_Aug 2, 2013_<br>
* Add convoy routes
* Fix bug where liquidate tried and failed to sell to yourself
* Increase lifetime of Zeta bombs from 1 to 1.5 seconds
* Fix bugs with teleport to people whose names are substrings of other players
* Convoys now spawn on fixed routes. Each route spawns a convoy every 5 minutes, plus one minute per convoy boss killed on that route. Clearing regions increases spawn rates as normal.

Routes are randomly generated for each map, and must be discovered by players. Routes do not spawn convoys until players have discovered them. The closest route to Origin is half a region away; the next closest route is one region away, etc. Routes are not shown on your map, but by watching where the convoys go, you should get a good idea of where they lie.

A newly discovered route spawns a lot of convoys quickly, but over time routes dry up.

The idea behind this change is to encourage exploration (more convoys!), get convoys away from Origin, and give players a chance to prepare the ground for convoy hunting by clearing forts along the convoy routes. We are very interested in feedback on this feature.

###[Build 60](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=242)
_Jul 25, 2013_<br>
* Added Automeld for short-term and long-term storage
* Added a confirmation dialog for purchasing items
* Added a market plot when listing items for sale

Again, vacation means there are less changes than usual, but what changes there are are pretty neat if I do say so myself. With this build, we've added automeld capabilities to both item storage areas. You can turn automeld on or off for each storage area using toggles in your inventory menu. While automeld is on, whenever you get a new item, the game will attempt to automatically meld that item if possible (and the same for any resulting item, and so on).

We hope this not only makes inventory management easier and less time-consuming, but also makes purchasing small items to meld up easier. You can purchase small items and not have to log back in to meld them up and make your buyoffer valid as well. We hope this will also help people who want to sell small items, as this should increase the demand for those items, and thus increase their value.

The other changes this week add market plots for users when they list an item for sale, and in the new purchase item confirmation dialog. These let you see what a reasonable price for this item might be, based on previous sales. The confirmation dialog also means that you can't accidentally buy something through a misclick. It should also make it clearer when you can't purchase an item due to lack of coins or storage space.

Update 7/26: We've pushed a hotfix that fixes the ghost items bug and changes some of the automeld logic. Now, here is the way the toggles work: If you have automeld longterm on only, you can automeld in combinations of long+long, long+short, short+long. If you have automeld shortterm on only, you can automeld in combinations of short+short If you have both on, you can automeld in combinations of long+long, long+short, short+long, short+short.

This hotfix should also should stop some of the problems causing recent server downtime.

###[Build 59](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=238)
_Jul 18, 2013_<br>
* Added Leaderboards (button is next to augment menu button)
* Items now attempt to liquidate automatically when they expire from the pocket.
* Fixed Cutlass shield regen delay to be uniformly 5 seconds.

There's only a couple of changes this week due to some company vacations. Leaderboards have been added as a fun and interesting way to see how you're doing compared to everyone else. We've added some leaderboards that we thought would be fun, but if you have ideas for new leaderboards, let us know!

###[Build 58](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=235)
_Jul 9, 2013_<br>
* Add Cutlass class
* Make Predator's two AoE attacks more pronounced in the enemies they affect (6:1 ratio)
* Simplify graphics for Hurricane, Silver, Phantom, Valkyrie, Mustang, Predator, Wildfire
* Replace many "overdrive" trigger icons with better ones
* Add new medium square fortress: Security Tower
* Improve rubberbanding on GCT/Zeta bombs
* Add random jitter to bomb cooldowns to reduce stacking
* Fix "player icon left behind" bug
* Draw tank menu in color again
* Sort buy offers by type and level
* Add graph of recent sale prices to buy offer menu
* Consolidate item delete and liquidate buttons
* Cutlass is the new level 17 class. It's an anti-air tank, meant for dealing with clouds of flying minions. Let me know if it's OP vs convoys, as that is not its intended role.

The Security Tower is not meant to be super dangerous, but it is meant to take up a lot of space. This is to make it harder to chase convoys through the wilderness. It should also make scouting tougher, as it occupies half the locations formerly taken by scout-friendly watchtowers.

I am hoping that the changes to the buy offer menu will help foster an efficient economy. I'm also starting to lean toward an auto-melder, which you can turn on to auto meld eligible items in your short or long term inventories (or both).

Let me reiterate that in the closed alpha, no botting or hacking of any kind is allowed. Thanks for helping us by respecting this rule.

###[Build 57](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=229)
_Jul 3, 2013_<br>
* Fix up tank menu visuals. These are still not awesome, but they are a little less bad
* Add big encounter (Zeta Complex) when a region is cleared
* Nerf Paladin healgun
* Add visual for Paladin disarm
* Attempt to execute a player's buy offers when he/she gains coins or storage space
* Double chat line length to 160 characters
* Let melding or other inventory actions prevent idle kick
* Show a poof (indicator) when unlocking a new tank class
* Make tossed GCT bombs more visible
* Paladins in even small groups were very overpowered, hence the nerf. People were chasing convoys into the wilderness with impunity. :P

###[Build 56](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=226)
_Jun 27, 2013_<br>
* Added Paladin, a new support tank class
* Added a new tank menu that supports an unlimited number of tanks.
* Removed the ability to purchase tanks with VP
* Buffed Predator main gun damage
* Buff Hornet gun damage

As you can see, there are less changes than usual this week due to vacations, but these changes are quite exciting! There is a brand new tank to play with, the Paladin, so let us know what you think of it. We've also made adjustments to a couple of the tanks that we felt were weaker than the rest, so give them a try and let us know how they feel now.

One of the major changes is the removal of the ability to purchase tanks with VP. This means that to play the new tank, you'll need a Tank Unlock item of the appropriate level, 16. We're hoping that this will be how all future tanks get unlocked. Your feedback on this idea in practice is welcomed, especially for the newer players who don't already have every tank unlocked.

###[Build 55](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=224)
_Jun 20, 2013_<br>
* Your own buy offers no longer show up when you try to liquidate an item
* Added basic sorting to Items For Sale menu
* Correctly remove tooltips when opening buyoffer / selloffer menus
* Tightened error conditions on numbers when editing buy offers
* Your own sell offers can no longer be seen in the Items For Sale menu
* Only tell players about the lowest priced item for sale for a given item type/level
* When making a buyoffer, autobuy items for sale if they would meet the conditions of the offer
* When listing an item for sale, autosell your item to an existing buyoffer if it would meet the conditions of the offer
* Notify seller of proceeds when selloffer triggers
* Removed "/10" from region conquer display
* Victory boss kills to 500 from 250
* Add loot drop for finishing convoy, fix "one armada member left" bug
* Have GCT drop no prisms, storage, or unlocks, but more augments & fewer splinters
* Have Drill station drop more storage and bigger unlocks
* Added new dialog for using augments on a different tank than your current one
* Added new dialog to confirm deletion of an item from storage
* Redesign Hercules Turret & Gun
* Hercules immobilize into disarm
* Add immobilization effect to Hercules and Fury proximity mines
* Drop proximity mine at Hercules location, not ahead
* Boost Hercules timebomb damage from 75 to 300

This week brought a lot of changes, some big, some small. We have pushed a number of improvements to the market system this week, and they should make buying and selling items quicker, easier, and cleaner. Items now autobuy and autosell when placing offers if there is one that could match your offer somewhere. When this happens, whoever placed the second offer gets the best deal. For example, if I list an item for sale at 2 coins, and a buy offer exists at 3 coins, I sell the item for 3 coins. If I put a buy offer in for 3 coins, and the item exists for sale at 2 coins, I buy the item at 2 coins.

In response to player feedback, we decided to increase the number of convoy kills required to end the game from 250 to 500. We also have done some rebalancing of loot to make killing drill stations more worthwhile.

A new dialog has been added to help make using augment items easier. This new dialog shows you a list of tanks you could use that augment on, and their current augment level of that items type. A dialog has also been added to confirm item deletion, just so no one deletes an item by accident.

Hercules has recieved some reworks and buffs, and he now can pack quite a punch while bringing along some strong disables. We'll probably continue to adjust him over the next couple of weeks, but give him a try this week and let us know what you think.

Rob and I are both taking some time off after this week, so while there will be a push next week, it will likely not be very large. One of the things we're going to be working on is a new tank menu, and the removal of purchasing tanks with victory points. Along with this will be a new tank, so start collecting those unlock items now, as this tank will need a level 16 item to unlock. We plan to start pushing new tanks more often after this next one.

Other stuff we're looking at for the future are ways to provide more rewards to players for exploring and building in the early-mid game, and some extremely difficult, but rewarding challenges for the endgame.

###[Build 54](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=216)
_Jun 12, 2013_<br>
* Increase convoy spawn rate by 5% per cleared region
* Added new victory condition: 250 convoy boss kills
* Adjusted convoy loot tables to drop more items at lower levels and always have a guaranteed drop
* Added Ion Freighter convoy
* Added the ability to list items from the inventory for sale and purchase items that have been listed for sale
* Added a different, special name color for server notifications
* Prohibited certain names from being chosen (names that impersonate the game)

This week, we added the ability to make and browse sell offers. You can put any item in short-term or long-term storage up for sale, though short-term items will still disappear eventually. Items for sale can be browsed in a new menu. By clicking items in this menu, you can purchase them into your long-term storage, if you have enough space.

We also made some more changes to convoys. Convoy kills are now the victory condition, instead of region clearing. Clearing regions now increases the rate at which convoys spawn. Also, based on your feedback, we've made it so convoys are guaranteed to drop at least some item.

Rob also added a new convoy this week, the Ion Freighter. This convoy protects its rear by leaving a steady stream of mines behind it.

Finally, we made some changes to the chat and name system to help prevent people impersonating the server/game. Server messages are now displayed in a special name color, so if a message has that color, you can be assured it's from the game, and not somebody else. I'd also like to take this chance to remind you that Rob and I will never ask you for your password in game, and you should not divulge that information to anyone, regardless of who they claim to be.

###[Build 53](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=210)
_Jun 5, 2013_<br>
* Coin Indicator no longer updates until poof hits
* Replaced buttons in various dialogues with new, shinier buttons.
* Make Convoys travel town-to-town
* Added a new Convoy: Flux Barge.
* Adjusted speeds of older convoys
* Adjusted Convoy drop tables.
* Moved Crystals to be behind Long-Term Storage when it is open.

This week we spent some time polishing up our UI tools, to clean up some of the slapped-together UI that was made last week to get buy offers out, and to prepare for new UI projects such as making and browsing Sell Offers.

Convoys now travel from town to town instead of in a straight line across the map. They still travel across the map, but they "visit" towns along the way, ostensibly to collect fuel from the sockets.

This week Rob also added a new Convoy, the Flux Barge, to test the new version of our tank creation tools. He also reduced drop rates of the normal convoys, and made this new, more difficult convoy drop at roughly the old rate. This is partly because Convoys should now be slightly easier to kill, as their town-to-town paths take them through more areas that are guaranteed to be cleared.

###[Build 52](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=209)
_May 30, 2013_<br>
* Add indication of current augment/storage level on the use button
* Give new colors to protomod, storagespace and tankunlock items
* Change victory region count to 10
* Add liquidate button to inventory menu
* Add buy offers

The big change this week is buy offers and liquidation. These allow players to buy and sell items to/from each other. There is no merchant or store run by Jetbolt. All transactions are player to player.

If you want to buy an item, put in a buy offer for it. You specify type, level, quantity and price. If you don't have enough coins to afford the item, it's ok; the offer will hang around (but ignored) until you have enough cash. Likewise you need a free long-term slot to hold the item you'll buy, but if your storage fills the offer will be ignored until you free up a slot.

You can sell (liquidate) an item for the current market price -- that is, the highest current buy offer. Remember that some offers will be ignored -- those where the buyer doesn't have enough cash or space. You can't liquidate items if there are no offers for it. You can currently sell to yourself; this may not be a good thing. :|

All transactions are taxed 10%. This is the same rate that eBay charges. We'll experiment later with Apple-like levels (30%) and EVE-like levels (1%).

Future plans in this area include putting items up for sale at a given price, as opposed to just liquidating for the current best buy offer. Also we are considering an auto-melder, which melds up items as you buy them to prevent your inventory filling overnight with bought items.

###[Build 51](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=200)
_May 22, 2013_<br>
* Add coins
* Reduce Spectre's Rotational Overcharge rate of fire bonus from 300% to 100%
* Subtract 12 hours from short term storage time remaining at death
* Show max prsim level and count on folded up display
* Add six new augment item types
* Eliminate protomod drops

Add new triggers for Valkyrie: Quasonic Fire, Petacharge Reservoir, Ionic Flame Ejection, Stasis Web
Coins will be used as currency to buy and sell items in the marketplace. There is no marketplace yet, but you can start collecting coins from convoy bosses. 1 in 5 of them will drop a coin. Once the marketplace is built, you'll be able to price things in fractional coins. Also, eventually (months from now) coins will no longer drop; you'll buy them for dollars from Jetbolt, or else you'll aquire them by selling items in the marketplace.

There's been plenty of discussion in other threads about the new death penalty and the new augment items. The new augment items will be about twice as common as tank unlockers.

And don't forget the data dump at http://grid12.com/grid12statisticdata.sql . It's got all the drop rates and combat stats. 

###[Build 50](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=191)
_May 15, 2013_<br>
* Reskin the town teleport and tank menu buttons
* Add storage space items
* Add tank unlock items
* Add item melding

Storage space items drop infrequently in the world. When you use one of these, it increases your number of long-term storage spaces by one. But, you can't use a storage space item unless its level is larger than the number of storage spaces you already have. Also, be careful not to use a level 7 storage item when you have only 2 spaces.

Tank unlock items also drop infrequently, but they are about twice as common as storage. Each one has a level which corresponds to one of the unlockable tank classes. Use these items to unlock classes. If you've already unlocked the class in question (with VP, maybe), you can't use the unlock item. But you may want to save it, to sell to another player (once we implement item selling, that is).

You can also "meld" two identical level N items to make a level N+1 item of the same type. One of the melded items must be in long-term storage, or else there must be a long-term storage slot free, because the resulting level N+1 item will land in long-term storage. If any of these conditions aren't met, the meld button will be greyed out.

I'm considering implementing augment items next, but maybe I should skip those and go right to the item marketplace. I'll have to think about that.

###[Build 49](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=185)
_May 8, 2013_<br>
* Buff Valkyrie, Spectre, Hurricane; nerf Fury, Wildfire, Avenger
* Have convoys properly recover from immobilization
* Support multimember convoys
* Add flanker and more tankers to antimatter convoy
* Add baryon transport convoy
* Start and end convoys a little bit off the map
* Don't start a convoy immediately on game start
* Fix a bug where the presence of multiple players could lead to multiple loot drops
* Improve server performance a little
* Cap Corsair gamma blast to 1500 hp of damage
* Fix "can't log in bug" which happened on 1 in 16 accounts
* Elliminate the pause to paint enemy icons on zoom out
* Implement long-term storage of items (2 slots per account)
* Allow protomods to be "used" to creat a fireworks display
* Make z and ESC teleport you to Origin, not the closest town
* Have GCTs toss a bomb every 3 seconds at the closest player
* Upgrade GCT minion bomb
* Make enemy AoE expolsions match the actual explosion radius (GCT, Watchtower)

Convoys are big and strong and deadly now. They don't drop much, but once we have better loot you can be sure they'll drop it.

We are making more progress on items. You can now "use" a protomod to make a little explosion, size depending on level. Long-term storage is now working; everyone gets 2 slots. Our first actual item will be a storage slot item -- use it to expand your long-term storage. Hopefully we'll have that by next week.

I made a new enemy bomb tossing behavior and added it to the GCT. I also buffed the GCT minions. The GCT is still not a very interesting enemy and I will probably dump it at some point.

###[Build 48](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=179)
_May 1, 2013_<br>
* Save items (eg. protomodules) in the database for up to 24 hours
* Add per-item popup menu with delete option
* Make each level of protomodule twice as rare as the level below it
* Reduce small fort protomod drop rate to 25%
* Add enemy convoy: antimatter tanker
* Revamp prism indicator
* Try some different colors for trigger buttons
* Lengthen chat fadeout time to 12.5 seconds
* Fix bug where new enemy icons were not displayed until after a zoom
* Fix bug where clicking an affordable but unpurchased tank outside of a town seemed to buy the tank
* Fix typos in Phantom and Hornet trigger tooltips
* Fix tank rendering in the tank menu
* Spawn up to four supertanks at each cross building

Tim is rapidly producing more parts of the item system. He is currently implementing long-term storage of items.

Small forts now have a 25% chance to drop a min level 1 protomodule. Half of these will be level 1; one quarter will be level 2; an eighth will be level 3, etc. The max is 10 levels above the base. Sometime soon we plan to implement combining items to level them up.

We relaunched armadas as convoys. Currently the only type of convoy is a single antimatter tanker. These cross the map every 20 minutes. Kill them if you dare -- they drop a nice prism and level 5 and higher protomods. We hope to have many types of multi-member convoys eventually. Also note that immobilize currently doesn't work correctly on convoys -- they snap to where they would have been once the immobilize wears off.

We continue to explore the new UI style. We'd appreciate feedback on the changes so far (item menu, prisms, chat, triggers).

We are considering ditching the VP system for buying tanks in favor of having tank unlocks drop as loot. The idea is that you can either use the unlock items or trade them to other players. We can do a similar thing with augments. Does this sound fun?

###[Build 47](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=172)
_Apr 24, 2013_<br>
* Improve resource (texture, memory) reclamation, especially at death
* Improve framerate by putting all lasers in a single nd2d cloud
* Add first type of item: protomodules
* Start on short-term item storage (no actual saving, just display)
* Add glassy background to chatbox & text input box
* Fade out chatbox after a period of idleness (pgdn to show it again)
* Make tank stop on menu open (we may undo this eventually)
* Revamp trigger UI to match item/protomodule UI style

As I've mentioned in other posts, protomodules don't and won't have any in-game effect; we are using them to implement collection, storage, trading and crafting. We'll be fleshing out these systems as fast as we can.

We are also trying out a new user interface style. Not that we really had an old one! It was just a hodgepodge of whatever we could get working quickly. The new style was suggested by Amit, and it's based on frameless translucent colored rectangles. Amit was inspired by the clean, see-through design of the player shield display that Craig Schwartz built last summer. We'll be slowly rolling out this new style to the rest of the UI elements over the coming weeks.

We gave out more invitations -- everyone who's played in the last 2 weeks should have at least 5 invites to give out. Please invite your friends to play!

###[Build 46](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=167)
_Apr 17, 2013_<br>
* Use batches to speed up vehicle drawing
* Don't draw enemy icons of far-away regions
* Use static per-region enemy icon textures when zoomed way out
* Don't draw the world when zoomed way out
* Have Drill Station drop only one big prism
* Buff Predator's main gun damage and shields
* Nerf Avenger main turret overdrive (rotation rate and cooldown)
* Buff Phantom damage and shields
* Remove "external poofs" when others pick up prisms

Framerate is much improved for our machines in the office due to the work we did this week. We'd be very interested to hear the client runs on other computers. When reporting this, let us know the driver info that's printed when you first join.

You'll notice a pause when zooming out to the region level; this only happens once per session when the region-level enemy icon textures are painted. We'll look into ways to hide this pause in the future.

Tim has begun work on a new loot system for items. "Items" are things that you'll have limited storage for, unlike crystal splinters or gridshards. We are planning to roll this system in by stages. Hopefully we'll have some part of it to show off next week.

###[Build 45](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=159)
_Apr 10, 2013_<br>
* Fix some broken disarm visuals
* Fix bug where some augments were not working when newly purchased
* Add new stats widget that shows Stage3d draw calls and triangles
* Batch ground panes into shared textures

Most of our time went into figuring out how to pack textures into spritesheets so that we can avoid sending textures to the video card so often. We were successful for ground panes (3 textures now instead of 48), and we hope next week to do the same for vehicles. We are shooting for one texture per vehicle type, rather than one texture for each individual hull, turret and gun on the screen.

###[Build 44](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=150)
_Apr 3, 2013_<br>
* A new test client produced by the Flash Builder 4.7 compiler (details below)
* Adjust Silver shields
* Buff Mustang shields
* Buff Corsair damage
* Reduce Wildfire lightning range while buffed; reduce rate of fire
* Increase Wolverine shield regen trigger cooldown; decrease DoT damage
* Attempt to improve server performance by ticking offscreen objects less frequently
* Adjust width and height of healthbars based on amount of health and minion vs building
* Remove lenses
* Recolor some loot bags
* Log Stage3D driver info to chat at startup

We also started experimenting with a new Flash compiler. To use the test client built with this new compiler, go tohttp://grid12.com/test1/. We are interested in any differences you notice, in terms of performance or bugs. Also, we've noticed that the test client sometimes displays a different Stage3D driver.

###[Build 43](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=143)
_Mar 21, 2013_<br>
* Add VP tank unlock system
* Remove Cobra, Scorpion, Pegasus & Peacekeeper
* Reset everyone's victory points and augments
* Remove XP indicator
* Rearrange HUD just a bit
* Reduce Hurricane's "infinite" target limit to 8
* Take target radius into account when deciding what target is closest
* Make shotguns work even if center of target is not hit

###[Build 42](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=123)
_Mar 13, 2013_<br>
* Add health bars (enable/disable them with 'J')
* Add Fury triggers: Micronova, Differential Grav Mine, Chronoton Hyperboost, Mass-Energy Transform
* Add Wildfire triggers: Mass Projection, Positive Target Lock, Dimensional Shift, Plasma Injection
* Fix bug giving Wildfire infinite lightning targets
* Add more info to region tooltips including personal stats
* Fix bug that was causing hangs in login/register screen
* Preserve HP & cooldowns, and deplete shields, on tank change
* Restrict /leave and /tutorial to tutorial and overworld respectively
* Fix turret spin bug, I hope
* Require that all /choosename names be alphanumeric
* Add cooldown on /choosename
* Add /help command
* Update title screen to reflect closed alpha status

We are getting close to done with the trigger work. We've decided to shelve Cobra, Scorpion, Pegasus and Peacekeeper until they can have a thorough redesign. Only Viking and Valkyrie remain.

Health bars may have performance problems. We'd appreciate it if you could report whether you have different frame rates with health bars on and off.

Next week we plan to revamp how tank classes are unlocked -- they'll be bought with VPs instead of unlocked with gridshard deposits.

I also started giving out invite codes. Bug Tarbomb and/or Linkshot if you want one.

###[Build 41](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=101)
_Mar 6, 2013_<br>
* Add invite codes, which are required to make an account; accounts are required to play
* Require 5 region conquers to win the map
* Record fortress kills and gridshard deposits by player and region
* Divide up 2000 VPs at region conquer, based on who killed fortresses and deposited gridshards there
* Award 100k gridshards to all the killers of the last fortress in a region
* Increase town connection bonus to 50k gridshards
* Remove blue dots and the 1k bonus for "conquering a gridpoint"
* Make regions differ more: some are all circle fortresses, others more square than circle, others with larger enemies
* Rewrite all trigger tooltips
* Add Avenger triggers: Positronic Overcharge, Tripolar Induction, Transfrictional Burst & Sigma Pulse
* Fix multi-loot-drop bug with Wolverine DoT
* Double cooldown on Wolverine shield refill

Please give us a few days to verify that the invite code system is working. Once it's confirmed, you'll be free to post any info, screenshots, movies, anything you like, about Grid 12. We'll then give you all some invite codes so you can invite friends.

We'll also put an announcement on the jetbolt.com blog introducing Grid 12. We're not looking for a huge amount of publicity; we just want to end the secrecy. I'm hoping that people who want to alpha test with us will post in these forums asking for invitations, and that the pre-alpha testers will help them out.

We continued shifting toward a more region-centric strategic game. The goal is now to conquer 5 regions, and conquering a region rewards those that did the work. "Killing a fortress" means being nearby when it dies -- if you are eligible for the loot, you get the kill credit. Right now there is no way to see your kills and deposits so far in a region, but we'll have that in build 42 most likely.

###[Build 40](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=97)
_Feb 27, 2013_<br>
* Define 5 facility trees, each with its own color
* Randomly choose 4 facility trees per town (duplicates allowed)
* Cap facility bonuses at max of 10x and min of .1x
* Fix building deposit rate bug
* Add ability to change account password
* Support flyer vs nonflyer and vehicle vs structure as facility effect categories
* Add triangular ("trilateral") enemy category and icon
* Add new large trilateral fortress: Delta Refinery
* Add triggers for Corsair: shield omnicharge (front shield invincible), (long, skinny) shotgun, gamma blast (removes 1/3rd of hp), repair burst (self and allies)

Tim spent a lot of time on the password stuff, which wasn't fun but was needed before we open up the game to more people. We are hoping to get an invite code system in place soon so that we'll all be able to invite others to play freely without worrying about undesirables hacking the game in its current fragile state. At that point we'll all be free to talk openly about the game as well.

There are currently 5 facility trees but only the orange one (top and bottom in Origin) has had much effort put into its design. The others are mostly cut/paste of the previous tree. I hope to work on the other trees a bit soon. I'd eventually like each tree to have a "personality"; currently the orange tree mostly affects small, square things, but this info isn't available to players anywhere.

Much work remains to tune the facility system so that bonuses don't run away and take the challenge of the game with them. Also, I'd like some facilities to affect others ("build this facility to get 10% off the price of other facilities in this town"). And we still need client-affecting facility effects such as hit points, damage and rate of fire.

###[Build 39](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=94)
_Feb 20, 2013_<br>
* Add Hercules triggers: bomb drop, immobilizing burst, self heal over time, mine toss
* Add Predator triggers: front shield refill, shotgun blast (2x building damage), artillery blast (2x vehicle damage), leap back & begin shield refill
* Add Wolverine triggers: explosing blast, main gun overdrive, refill least charged shield, give corner guns a DoT effect
* Make various disarm triggers visible to other players even if there are no enemies around
* Remove Hercules "poop bomb"
* Support new region-wide facility effects: max minions, minion creation rate, speed, turn rate, turret turn rate, gridshard drop rate
* Add tree of facilities out to level 6 (copied 4x per town)
* Add new Triangulum fortress & minions

This week Tim worked on a bunch of new triggers that include bombs and explosions. We wanted to put Herc's bomb on a trigger, and give him a tossed mine as well. The tossing animation didn't make it in this week; we'll figure out what to do with that later. We also added triggers that do more damage to certain enemy types, and new heal over time and damage over time effects. Please let us know what you think about these.

The other big change this week is the facility tech trees. As we add more region-wide facility effects, we'll flesh out the tech trees even more, and then move to having 4 different tech trees, and then to randomly-chosen sets of 4 trees in each town. As of now, the prices and performance of the facilities are almost certainly not well-chosen; I'd appreciate your feedback on that subject.

We now have a second triangular fortress. Soon I hope to add a third and then create a triangular enemy icon and a set of facilities that affect triangular enemies.

The next set of facility effects should include damage inflicted, damage received, rate of fire, hitpoints and perhaps range. These are slightly tougher because the client must be informed about them. We can also further stratify things by having facilities only affect small, medium or large fortresses (and their minions). We could also do vehicles vs buildings, or flyers vs drivers.

###[Build 38](http://grid12.proboards.com/index.cgi?board=general&action=display&thread=92)
_Feb 13, 2013_<br>
* Add triggers for Spectre: blink back, standard shotgun, refill left shield, gun buff
* Add triggers for Hurricane: remove target limit, 360 disarm, 360 immobilize, refill weakest shield
* Add triggers for Silver: 360 explosion, refill all shields, heal up, cloak
* Mustang disarm changed to narrow cone with no target limit
* Remove Hurricane reload
* Nerf Trailblazer HP, speed, shields
* Display Phantom triggers on other players' screens
* Create shockwave blast and use it for some graphical effects
* Fix lootbag alpha bug
* Fix Bore Auger's loot drop
* Introduce facilities, arranged in four trees per town; purely decorative for now

Facilities are embedded into the grid matrix, and thus can be driven on and can't be destroyed by enemies. They are incomplete in this build; they don't do anything except suck down 1000 of your gridshards. You need to build them in order from the center of the city outward. They will eventually be like a tech tree, with more valuable and expensive facilities at the edges of the cities. Also I'm hoping we'll have a lot of tech trees, with each city getting four random ones. The strategic gameplay will involve finding and building facility combos that maximize effectiveness given the foes in the region.

We continue to build out the triggers. Some of the abilities don't show up on other people's screens, but we'll get to that.

###[Build 37](http://grid12.proboards.com/thread/89)
_Feb 6, 2013_<br>
* Add Mustang triggers: double shotgun, disarm, main turret boost, instant flank shield refill & repair
* Add Trailblazer triggers: cloak, long blink, speed boost, shield regen start
* Add Phantom triggers: graviton implosion, immobilization blast, invincibility, instant shield refill
* Bring Predator's speed and rotation into line with other tanks
* Halve Corsair front shield delay
* Remove speed boost from default overdrive trigger
* Add new fortress: Bore Auger, and flying patrol minions
* Make enemy icon shapes match difficulty level
* Divide enemies into "circle" and "square" types; make icons match
* Generate per-region enemy fortress maps
* Show enemy icons on frontier fortresses
* Fix what appeared to be damage when receiving a hit point bonus
* Turn on pixel hinting for more precise small curves

We are continuing to build out the trigger sets, and we expect that this work will continue for a while. We'd appreciate feedback on these triggers and ideas for future sets.

I'm moving the strategic game toward a more region-based approach. The idea is to require that a certain number of regions be fully conquered before victory is awarded. Each region will have a different mix of enemy fortresses in it. Some regions may be harder than others. You'll be able to build facilities in the towns that will help you conquer regions, but you'll want to choose facilities based on what types of enemies are present.

I'm imagining something like this: scouts enter a new region and find a town. A path is cleared to the town. From there, scouts search for other towns in the region and reveal some of the enemy makeup in the region. The region looks promising (several towns, enemies not too difficult), so more scouting occurs, and some of the other towns are connected. Before large scale clearing begins, facilities go up -- those that will be most effective on the most common enemy types in the region. Soon the region is fully scouted, but a problem is discovered -- a Class X Titanic enemy fortress that will be impossible to destroy. However, a couple of the region's cities have a decent facility combo available, and with enough investment, the fortress can be debuffed and this region can be conquered. As conquest nears, no new facilities are built in the region; instead, gridshards acquired from the region are used to jumpstart the next region's infrastructure.

###[Build 36](http://grid12.proboards.com/thread/84)
_Jan 23, 2013_<br>
* Add region-based bonus: 50% to a single stat
* Add "lone wolf" bonus of 25% to all stats when only one person is logged in
* Fix disappearing icon bugs
* Don't kill off drill station outbuildings when drill dies
* Auto-teleport back to town when farther than one region width from civilization (that is, a level 1 town or Origin)
* Make ESC work when chatbox is up
* Add "/origin" command to teleport to origin
* Make panic button work when there are no level 1 towns
* Make a new map for each new game
* Add new enemy fortress: Despoiler
* Add new trigger set for Hornet

The region bonus is probably too high, but I wanted to experiment with ways to make regions be different from each other. In the future we'll probably pare down or eliminate this bonus as we add other region-based features. One thing we are currently kind of excited about is bringing back buildable structures in towns, which would provide bonuses throughout the region. We're also hoping to customize the enemy mix in each region, so that you'll build different structures in different regions to better confront the unique threats faced in each. Also, we're considering providing a bonus or reward of some sort for destroying all 900 enemy fortresses in a region.

Tim worked this week on refactoring the trigger system so that we could provide per-tank triggers. The first class to receive unique triggers is the Hornet. We wanted the triggers to make the Hornet more "Hornet-like", that is, a better pinpoint sniper. We gave it a temporary range & damage boost for taking down big targets. We gave it a hitpoint heal, due to Hornet's propensity to take damage even while its shields are at full strength, and a "blink backwards" trigger for getting away from the source of the damage. We also gave it a short-range rear lightning gun, for disposing of those annoying attackers that get in behind. Going forward, our plan for triggers is to trick out another class each week for a couple of weeks, then re-evaluate the whole trigger idea to see how things stand.

The new lone wolf bonus is meant to counter the "nobody else is on, I guess I'll check back later" problem while our tester count is low.

The new map generation code means I had to declare victory on the previous game. Everyone was awarded their earned VPs.

###[Build 35](http://grid12.proboards.com/thread/81)
_Jan 16, 2013_<br>
* Eliminate pane cracks
* Zooming via keyboard no longer erases click-to-move target
* Add triggers for shotgun, blink, overdrive and shield regen to all tanks
* Add regions to map (no gameplay effect yet)
* Add ESC as synonym for Z

The big change is the addition of triggers. Although they are currently all the same for each tank, we eventually want each tank to have different triggers, sort of like LoL and DotA heroes have different abilities. Currently they are all on cooldown. We haven't decided whether we want a mana system. We understand that the addition of triggers has upset balance; we figured you'd rather play them as is than wait longer.

The regions (zoom way way out to see them) don't do anything yet, but hopefully they'll give some bonuses within a week or two. We've already noticed some bugs with the region icons. We'd be interested if others spot them too.

###[Build 34](http://grid12.proboards.com/thread/76)
_Dec 21, 2012_<br>
* Add WASD controls as synonyms for arrow keys
* Add QE for zoom control
* Move power crystals to X, C, V; make K be key for changing 'kontrol' scheme
* Take prisms into account when capping max keyboard move speed
* Buff Trailblazer's shields, speed, hitpoints (this may be too much)
* Award 50k gridshards for discovering a town (this may be too much)
* Award 1K gridshards for clearing a blue dot
* Award 5K gridshards for connecting a town
* Make Alpha Proc aux gun more visible

The game should now be mostly playable with left hand on keyboard only. You'll still need the mouse to teleport or switch tanks, unless you like to type "/tele" a lot.

I want to encourage exploration. Perhaps there should be an award for putting red dots on the map?

###[Build 33](http://grid12.proboards.com/thread/75)
_Dec 19, 2012_<br>
* Add arrow key controls
* Add blue dots to show conquered territory
* Add red dots to show explored territory
* Don't deallocate objects as soon as players wander away
* Add Fury class
* Make Viking main lasers more visible
* Allow inner shields to heal even if outer shields are taking a beating
* Fix "inappropriate timing augments menu" bug
* Add extraction facility and minions
* Give loot drops to supply station
* Start watchtowers and control towers at a random facing

This week I added arrow key controls as an experiment. I'm very interested in whether they are better than mouse control. How can they be improved? They should work in both fixed- and swirly-camera click-to-move control modes (hit 'C' to switch controls).

The conquered territory dots go on any fortress location where the closest living fortress is 3 or more grid positions away. Currently there is no reward for them, but I'd very much like for there to be one. Maybe a bonus at the end of the map? Maybe some gridshard prizes just appear there every now and again?

The red dots are meant to help explorers know what has been scouted and what hasn't. Due to supply stations, exploring is very tough right now, even in the Trailblazer. I'd be interested in hearing any ideas about how to make Trailblazer a better explorer without making it useful in other situations (say, as a super damage soaking tank tank).

We are not deallocating game objects nearly as aggressively, so you can walk away from half-dead drills without fear of them regenerating for a while. This also means that super tanks won't just disappear if you walk away after you've killed the cross building. They will heal eventually, just not immediately.

Farther into the future, I'm considering adding invitation codes. This way, you can invite friends to play, but we can keep out any server-crushing mobs and also ban troublemakers. We are also thinking about adding new power crystals, such as shield regen, and other triggerable abilities as we move toward adding cooldown/mana-based per-tank-class abilities.

###[Build 32](http://grid12.proboards.com/thread/72)
_Dec 12, 2012_<br>
* Add Augments
* Lose one level of each prism at death
* Decrease time before HP starts to regen
* Decrease HP regen rate
* Remove HP meter when full
* Add "ammo clips" to Hurricane (3 rounds, 1.5sec reload) and Beta Processor (4 rounds, 5 sec reload)
* Make Watchtower eye asymmetrical
* Increase idle timeout to 10 minutes
* Add Viking class
* Add Supply Station and Supply Wardens
* Clean up Wildfire graphics
* Tone down bright green pane color
* Add A, S, & D as hotkeys for power crystals
* Reduce city-levelup award to 5% of earned but not awarded VPs (from 10%)

Augments are a big change this week. They are permanent, per-tank-class boosts that you buy with victory points. There are six types: speed, damage, range, hitpoints, shield and cooldown. Each augment level boosts the corresponding stat by half a percent. The first augment level (in a given stat, in a given tank) costs 1 VP; the next is 2 VP, the next is 4, then 8, etc. With this pricing scheme, it's really cheap to get a few augments on every stat in every class, but it costs an amazingly large amount to get a big boost.

The half-percent number is very likely to change; we also intend for each stat to have its own multiplier. For example, range has the ability to really break the game, so we may decide to nerf its multiplier. We can also view the stats to determine if one augment type is not getting bought, and we can boost its multiplier. We are also imagining that each tank would have different multipliers someday. For example, the Trailblazer might have 0% range, damage and cooldown mutipliers, but much higher multipliers for speed and shields.

We also made changes this week to hitpoint regen. We wanted the healing classes and the power crystals to be more relevant. Plus we wanted it to be more of a big deal to drop a shield. We may need to revise less-shielded classes like Cobra and Hornet in response.

Although I really want the game to be playable with mouse only, the power crystals are just too hard to click in a panic situation; hence the hotkeys.


Features we are considering for the future:

Having fortress minions range much farther from their home bases, meaning you can't just fight one fortress, then heal up, then fight the next. You get incoming aggro from all the neighbors too.
Triggerable abilities, such as AOE blasts, heals, buffs, debuffs. These won't be aimed, except maybe based on what direction your tank is facing. Or maybe at the nearest enemy. Perhaps these would be defined by tank, perhaps they are equipment..not sure.
Map-based stuff like territory conquer requirements for ending the game; debuffing enemies that are cut off from their supply lines; showing all explored territory on the map

###[Build 31](http://grid12.proboards.com/thread/70)
_Dec 4, 2012_<br>
* Add Account registry/login/logout
* Add panic button and hotkey to teleport to nearest town
* Don't let towns accept gridshards if there are nearby fortresses
* Stop shard deposit at exact town level boundaries
* Improve performance of frontier dots
* Don't show frontier points in tutorial
* Fix control circle being drawn on top of tank menu
* Add Wildfire class
* Double Trailblazer's shield recharge delays
* Reduce Hornet rate of fire
* Change scorpion color scheme
* Edit a few tank descriptions to reflect recent changes
* Add Alpha Processor fortress
* Rename Enemy Building to Beta Processor
* Juggle minions between the Processors
* Give enemy buildings a random facing

Please give the account registration stuff a workout. It's complicated and we'd like to make sure it's all working. We appreciate it!

This week Tim is working on "augments", which are somewhat like per-tank prisms. You'll buy them with victory points. We are hoping to get these out in 32, but of course I can't promise that!

###[Build 30](http://grid12.proboards.com/thread/69)
_Nov 27, 2012_<br>
* Buff Predator's rear turret rotation rate
* Add frontier to zoomed out map
* Require that towns be connected to Origin before they can be leveled
* Draw unconnected town icons with a magenta outline
* Have new towns be overrun with fortresses
* Add "/leave" as a synonym for "/leavetutorial"
* Add Trailblazer class
* Fix bug where VPs were not awarded at victory (but also we didn't go back and award them)
* Change victory conditions to 150 town levels

The big change this week is the frontier outline and the requirement that towns be connected to Origin before they can be leveled. We are experimenting with more strategic info in the zoomed-out map. Our hope is that it will help players find interesting things to do.

We are hoping to continue in this direction by requiring that the area around towns be cleared out before the town can be leveled. I think it would also be interesting if enemies on the frontier occasionally spawned a new enemy inside the adjacent conquered territory. This will incentive a more "round" conquest area and make the "finger" style of conquering a little less attractive. Also we need to add some objectives to the map for explorers to find and for people to want to go grab (or kill). Coming in the next few builds I hope.

###[Build 29](http://grid12.proboards.com/thread/61)
_Nov 20, 2012_<br>
* Fixed turret pointing bug.
* Increase range of Drill Stockade and Annex
* Fixed drift away bug (hopefully, feedback is appreciated)
* Removed Enemy Wilderness Buff
* Removed Enemy Fortress Respawning
* Removed Player Buildings
* Removed now unused HUD elements
* Change Enemy Building laser color
* Removed Resource Strength Indicators from Ground
* Fixed Lenses going to wrong place on pickup
* On Town Levelup, every player on server is awarded 10% of their current earned (but not awarded) Victory Points.
* Reduce player levelup requirements by a factor of 10 (Temporary for testing)
* Added the Hornet, a new class.
* Buffed loot drops from Watchtower, Grid Control Tower, and Super Tank

This is the first build taking steps in a new direction for Grid12, so there may be some seemingly drastic changes. One of the most noticeable is that we've wiped the state from our database, so it's a fresh start, even for your accounts. We understand that you've put work into these, but to test this new direction, we want to start over from scratch to get the most useful feedback. Over the next few weeks we'll be further working on the overall flow of gameplay, and adding back in some more complex features. Also, we will not be releasing a new build next week, due to the Thanksgiving holidays, but we will have something new the week after that, likely containing Login. Please feel free to post feedback on this build and on these changes.

###[Build 28](http://grid12.proboards.com/thread/59)
_Nov 14, 2012_<br>
* Add long-range cannon to Enemy ###Building.
* Increase range of Watchtower, Grid Control Tower and Super Tank. There should be no safe place to stand.
* Fix turret following bug which allowed near infinite circle strafing
* Scorpion missile range reduced; added gun; simplified graphics
* Make Silver's shields more interesting and useful
* Nerf Hurricane's gun dps 20%
* Make buildings level up in a single gridshard deposit
* Add Peacekeeper class

One theme of this week's changes is to have enemies outrange players. We wanted to eliminate the ability to fight enemies in complete safety. The idea is to create a more difficult, interesting gameplay based on moving in and out of range, shield & hitpoint management, kiting, etc, as opposed to sitting there waiting for the enemies to die. We also wanted to make it harder work to penetrate into enemy-held lands. We are planning to move Grid 12 away from its current emphasis on "spatial buffs" (buffs that that change as you move around) to a flatter playing field. We are not sure where this will lead, but we really appreciate your willingness to come along for the ride.

###[Build 27](http://grid12.proboards.com/thread/58)
_Nov 7, 2012_<br>
* Don't play the same sound effect more than once per frame
* Add Pegasus class, with healing gun
* Fix bug where AoE attacks affected the wrong shields
* Add 'f' key to toggle pane fade in/out
* Add craftable power crystals
* Disallow certain problematic characters in chats

Some people have been reporting freezes on teleporting. We can't reproduce this, but we're wondering if it's related to pane fade in/out. If you are noticing the problem, see if turning off fade fixes it, and let us know.

###[Build 26](http://grid12.proboards.com/thread/57)
_Oct 31, 2012_<br>
* Add Predator class
* Add some new minion tanks
* Extend pane highlighting behind player tanks
* New teleport animation
* Change victory condition to 100 total city levels
* Remove decay from buildings and towns
* Make enemy fortress respawn time depend on the number of times it's been killed (10 mins + 2 mins * killcount)
* Remove range resonator sockets from new cities
* Remove resonator range buff from display
* Shotgun damage falls off to 0 at max range
* Fix poof half-sliding bug
* Double avenger turret turn rate
* Trade one set of player-position-interpolation bugs for another (sorry bout that)
* Boot players that don't talk or move for 5 minutes

Our hope with the rule changes in this build is that people will discover and build up many towns, not just Origin. We are thinking that the area around Origin will eventually get "mined out" and people will move on to farm other towns.

###[Build 25](http://grid12.proboards.com/thread/50)
_Oct 24, 2012_<br>
* Color/width changes on Wolverine lasers
* Edit several player tank descriptions
* Ground Fortress revamped and renamed to Watchtower
* Hurricane lightning gun limited to 3 closest targets; damage buffed
* Tooltips added to buildings
* Pane fade in/out
* Nerf minion drops; buff fortress drops
* Add Valkyrie class
* Remove range buff from projectile blasts
* Add control scheme, sound, music, starfield to cookie prefs
* Increase nospawn zone around towns a bit

We hear the complaints about accounts (and now names) being lost to cookie deletion. We are in the planning stages for a login scheme, but we want to take our time due to the complexity of this project and the extreme consequences of getting it wrong. Hopefully we can get this done within a build or two. We'll probably wipe the accounts at that point.

We were mostly pleased with the transition to local resonator buffs. In fact we'd like to have enemy debuffs made local as well (local debuff buildings would replace labs & extractors). One unintended consequence of the switch to local is that it incents the players to build up a single supertown and farm the area around it with high efficiency, which gets boring fast and is also lame. One idea we're kicking around is to have the respawn rate of enemies decay over time based on the killcount. For example, each enemy fortress might respawn in 10 minutes multiplied by the number of times it's been killed. The idea is that the area around a built-up town eventually gets "mined out" of enemies to farm, slowly shifting the fighting to the expanding perimeter.

We are considering craftable consumables, somewhat along the lines of randomg's suggestion. But not in the next build.

Player tank range buffs are kind of breaking the game. We are considering eliminating them. Maybe cooldown buffs too. Maybe speed as well. Also building/town decay is not adding much, so we are thinking of getting rid of that as well.

We are also getting fed up with the "deposit" mechanism for leveling buildings. We are considering a menu -- click the building to get a list of the levels you are rich enough to bring the building to.

###[Build 24](http://grid12.proboards.com/thread/45)
_Oct 17, 2012_<br>
* New enemy fortress: Grid Control Tower
* New enemy fortress: Drill Station
* New class: Phantom
* Disallow same-account multiboxing
* Change color and nerf range of Wolverine corner lasers
* Add experimental driveover pane highlighting
* Have fortresses spawn with full minion hordes
* N key mutes pewpew sounds
* Cap building level at 10; cap town level at 20
* Introduce local resonator buffs (see formula below)
* Nerf global resonator buffs
* Change enemy minion wander AI
* Make town pane pattern circular
* Add chat notice when changing control schemes with C
* Turn off small town names when zoomed way out
* Remove edit button on splash screen
* Nerf tutorial drone range
* Make tutorial tanks handle like regular tanks
* Increase Juggernaut range
* Increase sight range on enemy tanks
* Set respawn cooldown of enemy fortresses to 10 minutes
* New lens award formula (see below)
* Many minor bug fixes

Local resonator buffs: each resonator gives a 10% buff in an area around its town. The radius of this buff depends on the level of the resonator. The radius is about 5 panes per resonator level beyond town boundaries. Local buffs from resonators are all added up. There is still a global resonator buff: the total of all resonator levels times .1%.

New lens formula: each shape or color pair gives one point; multiply by the square root of the average brightness (this is between 1 and 2); multiply by 1000 gridshards. Max award is for 5 matching shapes and 5 matching colors of brightness level 4: (10 + 10) * 2 * 1000 = 40000. Minimum award is 2 color matches at minimum brightness: 2 * 1 * 1000 = 2000.

About local buffs: We added this because the global buff made it so that people didn't want to end the game. The incentive was to buff everyone up so they could collect gridshards with maximum efficiency. Also it made it so that people were more effective on older servers. We wanted to eliminate this effect. We also wanted to make resonators feel more powerful, at least in the vicinity where you've built them. As with many things in Grid 12, this is an experiment that may work well or go horribly wrong.

###[Build 23](http://grid12.proboards.com/thread/34)
_Oct 3, 2012_<br>
* Make town arrow disappear at the right time
* Make player icon names display properly
* Fix ground fortress box at (0, 0); this fixes server crash too
* Fix bug where super tanks could crash the server on spawning
* Add new lens combo award formula
* Require a one second pause before looting a lens
* Make tank rotate in place if the desired turn is sufficiently sharp
* Increase positional and rotational acceleration for all player tanks
* Add Wolverine class
* Actually award gridshards for useless prisms
* Remove all enemy AOEs and replace with lasers (they were very broken)
* New town icons
* Click towns/players to tele/goto
* Add flavortext tooltips to tank menu
* Escape key dismisses tank menu
* Tooltips now resize to fit the text
* Better position tanks in tank menu
* Rejigger shields on Corsair, Mustang and Hurricane
* Make Corsair small gun lasers grey
* Eliminate empty lootbag tooltips
* Fix bug that corrupted town level in a server crash
* Announce people leaving
* Fix negative healthbar display
* Fix bug where it appeared other players were firing wildly at invisible ghosts
* Announce discovery of new towns

###[Build 22](http://grid12.proboards.com/thread/30)
_Sep 27, 2012_<br>
* Add icons for players that have left your immediate area (names are broken, unfortunately)
* Add town name to closest town arrow
* Resize closest town arrow with distance
* Add 'b' key to toggle starfield background
* More closely tie pane cracks to badlands buff
* Double loot bag duration to 30 seconds
* Maybe fix scroll wheel in chatbox
* Fix spurious building levelup bursts
* Level up buildings at 1K, 2.5K, 4.5K, 7K, 10K, 13.5K, 17.5K etc
* Add Avenger class
* Hopefully fix some weird mouse wheel bugs on certain browsers on Mac (not Safari, still broken)
* Add range bonus for badlands

I think I was able to save all the player and game state. First time!

###[Build 21](http://grid12.proboards.com/thread/26)
_Sep 24, 2012_<br>
* At each socket levelup, pause gridshard depositing for 1 second
* Add burst effect at building levelup
* Add building level markers underneath buildings
* Rename Homer, Tesla, Bluto and Ash to Scorpion, Hurricane, Hercules and Cobra.
* Adjust stats of Ash/Cobra and Tesla/Hurricane
* Add Spectre tank class
* Eliminate wilderness buff, pane cracks and most HUD elements from tutorial
* Autocall /who at server join
* Embed font
* Add error screen when build number is mismatched
* Highlight tank menu only within town borders
* Make town prefixes much less common
* Increase the socket density within towns
* Make town locations less streaky and more random-looking
* Add chatbox notification on research level change

###[Build 20](http://grid12.proboards.com/thread/24)
_Sep 17, 2012_<br>
* Disabled mouse wheel scroll in chatbox
* Revamped pane system to fix bugs with town/creep panes colliding and creep not decaying properly
* Smooth out movement of other players
* Fix other player "sliding away" bug
* Made HUD tooltips take precedence over ground object tooltips
* Accept apostrophes and semicolons in chat
* Wrap long town names
* Fix inaccurate building wealth in tooltips
* Fixed bug with extrnal useless prism poofs showing up in the wrong place
* Make server use nonblocking sends
* Cooldown bonus is now really a rate of fire bonus (100% bonus = double fire rate)
* Add 2000 additional town names
* Add facing arrow; change drag-to-orient arrow to match
* Make socket deposit rate scale with socket level instead of ramping (5 seconds of depositing to level up)
* Use prism poof code for lens and crystal splinter poofs
* Add menu of tanks
* Zoom player tank labels, up to a point

We decided to wipe the player table in order to get feedback on the tank unlock process and the new tank menu. As always, thank you so much for playing Grid 12. Please post bug reports, comments, suggestions, etc below. Most of the changes in this build were made as a result of player feedback.

###[Build 19](http://grid12.proboards.com/thread/19)
_Sep 12, 2012_<br>
* New music track
* Add hud indicators for resonator bonuses
* Make icons for research level, resources and labs; move this display to right left side
* New collision code to fix badness in the tutorial
* Rename resonators "deflection", "absorption", etc, to match prisms
* Lens poofs now animate in a straight line
* Add display of how much XP is needed to level up
* Grab keyboard focus after first click

###[Build 18](http://grid12.proboards.com/thread/18)
_Sep 7, 2012_<br>
* Rearrange hud and add lots of tooltips
* Add victory point indicator
* Buff lower-level prisms; nerf higher-level prisms
* Add resonators: buildings that globally buff health, shields, speed, range, damage, and rate of fire
* Make gridshard deposit rate start slow but ramp up over time

[Collision with the tutorial walls is currently pretty bugged, but a fix should appear in the next build.]

###[Build 17](http://grid12.proboards.com/thread/17)
_Sep 5, 2012_<br>
* Fix wrongly positioned prism poofs for other players
* Add "/who" to list all players logged on
* Add "/goto <player>" to teleport to another player
* Make /drive accept a case insensitive substring
* Remove North-pointing arrow in non-swirly world
* Eliminate holes
* Remove chat box border
* Have chat scroll up from the bottom
* Use page up/down to scroll chat
* Move gridshard and xp indicators to top of screen
* Decrease socket gridshard deposit radius (so you don't deposit on spawn)
* Add drag rotator: click self and drag to set tank facing
* Eliminate all but 1 extractor and 1 lab; make all sockets white
* Add tooltips to lenses, crystal splinters, gridshards, xp and resource/research indicators
* Rescale XP cost for each level; get levels at 10k, 30k, 60k, 100k, etc -- a triangular series

###[Build 16](http://grid12.proboards.com/thread/12)
_Aug 30, 2012_<br>
* Fix bug with lab levels (especially refraction)
* Make tank drive forward while turning
* Do player collision based on convex hull of the object being hit
* Add Corsair class

###[Build 15](http://grid12.proboards.com/thread/9)
_Aug 24, 2012_<br>
* Enemies will now only drop one loot bag regardless of how they're killed.
* Enemy Armadas no longer receive buffs based on where they spawn.
* Miscellaneous bug/stability fixes.
Edit to add:
* Eliminate "swirly world" feature.
* Use 'C' key to swap between three different control schemes: non-swirly, swirly, and swirly-non-click-to-move

###[Build 14](http://grid12.proboards.com/thread/8)
_Aug 23, 2012_<br>
* More server performance boosts (both IO and computational). 
* You can now level up by spending Gridshards- doing so will unlock new tanks. The '/classes' command will tell you what tanks you've unlocked so far.
* A new level 0 tank has been added- it shoots and is shielded in a full 360 degrees.
* Loot drops are now scaled to the relative difficulty of the enemy destroyed.
* Visuals for picking up Crystal Splinters have been added.
* Pick-up visuals no longer overlap.
* The visuals around enemy Fortresses now decay over time after the Fortress is destroyed.
* You can now toggle on/off the in-game music with the 'M' key.
* Miscellaneous bug/stability fixes. 

###[Build 13](http://grid12.proboards.com/thread/5)
_Aug 17, 2012_<br>
* Towns now display their resource levels visually as clusters of color-coded shapes around the socket. 
* Added visual indicators for picking up Prisms which are not upgrades and also for picking up Lenses.
* Non-upgrade Prisms now award Gridshards. 
* Deposited Gridshards now appear in a different color.
* Added visuals for enemy Fortresses. 
* Towns and Buildings will now decay and level down over time- depositing Gridshards counteracts this effect.
* Miscellaneous bug fixes.
* Server performance boosts. 

###[Build 12](http://grid12.proboards.com/thread/4)
_Aug 10, 2012_<br>
* New socket colors and shapes to distinguish towns, extractors and labs
* Removed grid holes near towns
* Added another experimental music track (it comes up first)
* Eliminated fast 140bpm tracks

###[Build 11](http://grid12.proboards.com/thread/3)
_Aug 9, 2012_<br>
* Nerf tutorial enemy tanks
* Add visual effect to enemies receiving the "wilderness buff"
* Give town icons an informational popup
* Armadas no longer get stuck on tanks, buildings or holes
* Armadas spawn only when people are logged on
* Armadas attack most remote town of level 1 or above

###[Build 10](http://grid12.proboards.com/thread/2)
_Aug 8, 2012_ <br>
* Fix (hopefully) zoom issues on both Mac and PC
* Make zoom interpolate instead of snap
* Add tutorial
* Add initial parts of lenses (loot at bottom of screen)
* Add many new possibilities to town name generator
* Add research system