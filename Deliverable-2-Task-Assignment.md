<table style="width:100%">
<tr>Functional Requirements</tr>	30	
<tr>Character/map/campaign/item creation/editing</tr>	9	
	User-driven creation/editing  of a validated fighter character follow ing the d20 game rules: level, ability</tr>	
	scores, ability modifiers, hit points, armor class, attack bonus, damage bonus, multiple	attacks, ow ned items		1	
	(chosen from the items saved in the items file).</tr>		
</tr>			
<tr>Use of predefined fighter types in the creation of a character (see “Predefined Fighter	Types” below ) using			3	
	the builder pattern.</tr>
</tr>			
<tr>Item enhancement  mechanism:  w orn items have an effect on the character’s abilities.</tr>1	
</tr>		
<tr>User-driven creation/editing  of a validated map  of user-defined size by placing elements  such as entry/exit</tr>	
	door, w alls, chest (containing items  chosen from the items saved in the items file), and characters (friendly		2	
	or hostile, chosen from the characters saved in the characters file), saved in a file.</tr>		
</tr>		
<tr>User-driven creation/editing  of a validated campaign  that links the entry/exit doors of maps  (chosen from the			1	
	maps saved in the maps file) as a connected directed graph, saved in a file.</tr>
</tr>			
</tr>
<tr>User-driven creation/editing  of validated items (armor, ring, helmet, etc), saved in a file.			1	
</tr>	
<tr>Play</tr>	21	
<tr>Playing a game starts w ith the user choosing a character to play w ith (from any of the characters s aved in</tr>	
	the characters file), then choosing a campaign to play on (chosen from any of the campaigns  saved in the		1	
	campaigns  file).</tr>		
</tr>		
<tr>When a player character enters a new map, the map is adapted to its level. The level of any non-player</tr>	
	character (friendly or hostile) on the map is made equal to the level of the player character. Any item on the</tr>	
	map (in chests or ow ned by non-player characters) is adapter to the level of the player character (e.g. level		3	
	1-4, items are +1, level 5-8, items are +2, level 9-12, items  are +3, level 13-16, items are +4, level 17 and</tr>	
	up, items are +5).</tr>		
</tr>
<tr>The first map in the campaign  is displayed, w ith the character on the entry point of the map.			1	
</tr>	
<tr>The player character can move on the map.</tr>1	
</tr>		
<tr>The player character can interact w ith a chest on the map, w hich should loot the chest, i.e. the items in the			1	
<tr>chest are put in the character’s backpack</tr>
</tr>			
<tr>The player character can interact w ith a friendly non-player character, it allow s the user to exchange items</tr>	
	w ith the non-player character. For each item you give, you receive a random item from the non-player		3	
	character’s inventory.</tr>		
</tr>		
<tr>The player can interact w ith a hostile non-player character on the map. For each such interaction, an attack			1	
	is done on the non-player character, eventually resulting in the death of the non-player character.			
</tr>		
<tr>The player character can interact w ith a dead non-player character on the map w hich should loot the non-</tr>	
	player character, i.e. the items in the inventory (w orn and backpack) of the non-player character are put in		1	
	the character’s backpack.</tr>		
</tr>		
<tr>The player character can interact w ith the exit door on a map. If the objective of the map is fulfilled, the door			1	
	is used and the character is moved to the next map on the campaign.</tr>
</tr>			
<tr>The player character goes up a level w hen exiting a map.</tr>1	
</tr>		
<tr>The campaign ends w hen the player character exits the last map in the campaign, at w hich point the main			1	
	game options are show n again.</tr>
</tr>			
<tr>Character view implemented  using the observer pattern: At any point during the game,	the user can select</tr>	
	any character on the map (either the player character or any non-player character) to trigger a character		3	
	observer that show s the characteristics of this character, i.e. the character’s ability scores.</tr>	
</tr>			
<tr>Inventory view implemented  using the observer pattern: At any point during the game,	the user can trigger a</tr>	
	view of the inventory of the currently selected character (see character view above). The Inventory view</tr>	
	allow s the user to view the character’s w orn items slots (one of each: armor, ring, helmet, boots, belt, sw ord,</tr>	
	shield) and backpack. If the selected character is the player character, the inventory allow s the user to equip		3	
	or unequip items, i.e. move items  betw een w orn item slots and the backpack. This view should be separate</tr>	
	from the character view and should be only be show n on demand. The user should be given the option to</tr>	
	close the inventory view , at w hich point is should disappear.</tr>		
</tr>			
<tr>Programming process</tr>		15	
<tr>Architectural design—short document	including an architectural design diagram.  Short but complete and</tr>	
	clear description of the design, w hich should break dow n the system into cohesive modules. The			3	
	architectural design should be reflected in the implementation  of w ell-separated modules	and/or folders.			
</tr>			
<tr>Proper usage of design patterns as described above in the functional requirements.</tr>		
</tr>			
<tr>Softw are versioning repository—well-populated history w ith many dozens of commits,	distributed evenly</tr>	
	among team members,  as w ell as evenly distributed over the time allocated to the build. A tagged version		3	
	should have been created for build 1 and build 2.</tr>		
</tr>		
<tr>API documentation—completed for all	files, all classes and all methods.</tr>3	
</tr>		
<tr>Unit testing framework—at least 25 relevant test cases testing the most important aspects of the code.</tr>	
	Must include tests for: (1) w earing items	should correctly influence the character’s abilities; (2) map</tr>	
	validation; (3) character cannot w ear more than one item of each kind, (4) character movement  on a map,		3	
	(5) map loading, (6) looting a chest. There should be a 1-1 relationship betw een a test class and a tested</tr>	
	class. All tests should be runnable using a unique test suite.</tr>		
</tr>		
<tr>Coding standards —documented description of coding standard used. Consistent and proper use of code			3	
	layout, naming conventions and comments, absence of “commented  out” code.</tr>
</table>