###Build 21
_Sep 24, 2012_<br>
I just pushed build 21. Here are the changes:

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

###Build 20
_Sep 17, 2012_<br>
Tim and I just pushed build 20 live to grid12.com. Changes include:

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

###Build 19
_Sep 12, 2012_<br>
We just pushed build 19 live. We tried to save the account table, but unfortunately the world state was reset. Code changes include:

* New music track
* Add hud indicators for resonator bonuses
* Make icons for research level, resources and labs; move this display to right left side
* New collision code to fix badness in the tutorial
* Rename resonators "deflection", "absorption", etc, to match prisms
* Lens poofs now animate in a straight line
* Add display of how much XP is needed to level up
* Grab keyboard focus after first click

###Build 18
_Sep 7, 2012_<br>
I just pushed build 18 live. Changes include:

* Rearrange hud and add lots of tooltips
* Add victory point indicator
* Buff lower-level prisms; nerf higher-level prisms
* Add resonators: buildings that globally buff health, shields, speed, range, damage, and rate of fire
* Make gridshard deposit rate start slow but ramp up over time

[Collision with the tutorial walls is currently pretty bugged, but a fix should appear in the next build.]
###Build 17
_Sep 5, 2012_<br>
Tim and I just pushed build 17 live. Many of the changes came about as a result of your feedback. Thank you so much!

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

###Build 16
_Aug 30, 2012_<br>
I just pushed Build 16 to grid12.com/. The changes include:

* Fix bug with lab levels (especially refraction)
* Make tank drive forward while turning
* Do player collision based on convex hull of the object being hit
* Add Corsair class

###Build 15
_Aug 24, 2012_<br>
Build 15 "Family and Friends" is now live! 

Changes include:
* Enemies will now only drop one loot bag regardless of how they're killed.
* Enemy Armadas no longer receive buffs based on where they spawn.
* Miscellaneous bug/stability fixes.
Edit to add:
* Eliminate "swirly world" feature.
* Use 'C' key to swap between three different control schemes: non-swirly, swirly, and swirly-non-click-to-move

###Build 14
_Aug 23, 2012_<br>
Build 14 is now live!

Changes include:
* More server performance boosts (both IO and computational). 
* You can now level up by spending Gridshards- doing so will unlock new tanks. The '/classes' command will tell you what tanks you've unlocked so far.
* A new level 0 tank has been added- it shoots and is shielded in a full 360 degrees.
* Loot drops are now scaled to the relative difficulty of the enemy destroyed.
* Visuals for picking up Crystal Splinters have been added.
* Pick-up visuals no longer overlap.
* The visuals around enemy Fortresses now decay over time after the Fortress is destroyed.
* You can now toggle on/off the in-game music with the 'M' key.
* Miscellaneous bug/stability fixes. 

###Build 13
_Aug 17, 2012_<br>
Build 13 is now live. Changes include:

* Towns now display their resource levels visually as clusters of color-coded shapes around the socket. 
* Added visual indicators for picking up Prisms which are not upgrades and also for picking up Lenses.
* Non-upgrade Prisms now award Gridshards. 
* Deposited Gridshards now appear in a different color.
* Added visuals for enemy Fortresses. 
* Towns and Buildings will now decay and level down over time- depositing Gridshards counteracts this effect.
* Miscellaneous bug fixes.
* Server performance boosts. 

###Build 12
_Aug 10, 2012_<br>
Build 12 is now live. Changes include:

* New socket colors and shapes to distinguish towns, extractors and labs
* Removed grid holes near towns
* Added another experimental music track (it comes up first)
* Eliminated fast 140bpm tracks

###Build 11
_Aug 9, 2012_<br>
Build 11 is live. Changes include:

* Nerf tutorial enemy tanks
* Add visual effect to enemies receiving the "wilderness buff"
* Give town icons an informational popup
* Armadas no longer get stuck on tanks, buildings or holes
* Armadas spawn only when people are logged on
* Armadas attack most remote town of level 1 or above

###Build 10
_Aug 8, 2012_ <br>
I pushed build 10 live to the site. Some important changes:

* Fix (hopefully) zoom issues on both Mac and PC
* Make zoom interpolate instead of snap
* Add tutorial
* Add initial parts of lenses (loot at bottom of screen)
* Add many new possibilities to town name generator
* Add research system