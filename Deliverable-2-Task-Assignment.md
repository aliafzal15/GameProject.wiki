## 	Functional Requirements					30	
### 	Character/map/campaign/item creation/editing					9	
* <strike>User-driven creation/editing  of a validated fighter character following the d20 game rules: level, ability	scores, ability modifiers, hit points, armor class, attack bonus, damage bonus, multiple attacks, owned items	1 (chosen from the items saved in the items file).	</strike>				
							
* <strike>Use of predefined fighter types in the creation of a character (see “Predefined Fighter	Types” below ) using	the builder pattern.	 </strike>	🍎 <b>Chao </b> 	
							
					
* <strike>Item enhancement  mechanism:  worn items have an effect on the character’s abilities.1</strike>	
						
* <strike>User-driven creation/editing  of a validated map  of user-defined size by placing elements  such as entry/exit door, walls, chest (containing items  chosen from the items saved in the items file), and characters (friendly	or hostile, chosen from the characters saved in the characters file), saved in a file. </strike>				
						
* <strike>User-driven creation/editing  of a validated campaign  that links the entry/exit doors of maps  (chosen from the maps saved in the maps file) as a connected directed graph, saved in a file.		</strike>			
							
				
* <strike>User-driven creation/editing  of validated items (armor, ring, helmet, etc), saved in a file.	</strike>	
					
### 	Play					21	
* <strike>Playing a game starts with the user choosing a character to play with (from any of the characters saved in the characters file), then choosing a campaign to play on (chosen from any of the campaigns  saved in the campaigns file).</strike>	🍎 <b>Chao </b> 			
						
* <strike> When a player character enters a new map, the map is adapted to its level. The level of any non-player character (friendly or hostile) on the map is made equal to the level of the player character. Any item on the	map (in chests or owned by non-player characters) is adapter to the level of the player character (e.g. level 1-4, items are +1, level 5-8, items are +2, level 9-12, items  are +3, level 13-16, items are +4, level 17 and up, items are +5).</strike> 	🍎 <b>Chao </b> 
				
* <strike> The first map in the campaign  is displayed, with the character on the entry point of the map. </strike> 🍎 <b>Chao </b>
					
* <strike> The player character can move on the map.	 </strike>🍎 <b>Chao </b> 
						
* <strike> The player character can interact with a chest on the map, which should loot the chest, i.e. the items in the chest are put in the character’s backpack	  </strike>	🍎 <b>Chao
							
						
* <strike>   The player character can interact with a friendly non-player character, it allow s the user to exchange items	with the non-player character. For each item you give, you receive a random item from the non-player character’s inventory.		</strike> 🍎 <b>Chao </b>
						
* <strike>   The player can interact with a hostile non-player character on the map. For each such interaction, an attack	is done on the non-player character, eventually resulting in the death of the non-player character.	</strike> 🍎 <b>Chao </b> Need Battle system, maybe in next build
					
* <strike>  The player character can interact with a dead non-player character on the map which should loot the non-player character, i.e. the items in the inventory (worn and backpack) of the non-player character are put in the character’s backpack.	</strike> 🍎 <b>Chao </b> 
						
*  <strike> The player character can interact with the exit door on a map. If the objective of the map is fulfilled, the door is used and <strike> the character is moved to the next map on the campaign. 🍎 <b>Chao </b> 
					
*  <strike> The player character goes up a level when exiting a map.</strike> 	🍎 <b>Chao </b> 
						
* <strike> The campaign ends when the player character exits the last map in the campaign, at which point the main game options are shown again.</strike>	🍎 <b>Chao </b> 
							
*  <strike> Character view implemented using the observer pattern: At any point during the game,the user can select any character on the map (either the player character or any non-player character) to trigger a character observer that shows the characteristics of this character, i.e. the character’s ability scores.	</strike>	🍎 <b>Chao </b> 				
							
*  <strike> Inventory view implemented  using the observer pattern: At any point during the game, the user can trigger a	view of the inventory of the currently selected character (see character view above). The Inventory view allow s the user to view the character’s worn items slots (one of each: armor, ring, helmet, boots, belt,sword,	shield) and backpack. If the selected character is the player character, the inventory allow s the user to equip or unequip items, i.e. move items  between worn item slots and the backpack. This view should be separate from the character view and should be only be show n on demand. The user should be given the option to close the inventory view , at which point is should disappear.</strike>	🍎 <b>Chao </b> 						
							
								
## 	Programming process						15	
*  Architectural design—short document including an architectural design diagram.  Short but complete and clear description of the design, which should break down the system into cohesive modules. The architectural design should be reflected in the implementation  of w ell-separated modules and/or folders.			
							
*  Proper usage of design patterns as described above in the functional requirements. Software versioning repository—well-populated history with many dozens of commits,	distributed evenly among team members,  as w ell as evenly distributed over the time allocated to the build. A tagged version should have been created for build 1 and build 
				
*  API documentation—completed for all	files, all classes and all methods.				3	
						
* Unit testing framework—at least 25 relevant test cases testing the most important aspects of the code.		Must include tests for: <br>
1. wearing items should correctly influence the character’s abilities; <br>
2. map validation; <br>
3. character cannot wear more than one item of each kind,<br>
4. character movement on a map,<br>
5. map loading, <br>
6. looting a chest. <br>	
There should be a 1-1 relationship between a test class and a tested class. All tests should be runnable using a unique test suite.			<br>			
						
* Coding standards —documented description of coding standard used. Consistent and proper use of code layout, naming conventions and comments, absence of “commented  out” code.				
