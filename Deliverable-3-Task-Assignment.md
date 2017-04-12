## 	Functional Requirements					30	
### 	Character/map/campaign/item creation/editing					7
* Weapon enchantments implemented as a decorator pattern (see description below) 			🍐 <b>Arad & Ali</b> 	
				
	
### 	Play					21	
* The game is implemented using a turn-based mechanism. When the player characters enters a map, all characters (player and NPCs) are registered in a list using a d20 initiative roll to determine their order of play during a round.Each round, each character (player or NPC) is given a turn, during which it can (1) move 3 squares (2) attack once (3) interact with other adjacent game elements 🍎 <b>Chao </b> 			

* The player can interact with a hostile non-player character on the map. For each such interaction, an attack is done on the non-player character using the d20 combat rules, eventually resulting in the death of a character.    🍎 <b>Chao </b> 	 
						
* Melee and ranged weapon types used in combat. Attack bonus and damage bonus are correctly calculated according to the weapon type. Ranged weapons can attack within range (not beyond). Melee weapon can only attack in adjacent cells. Cells within range are highlighted during a character’s turn	 🍎 <b>Chao </b> 	 
				
* Save a game in progress to a file. Load a saved game and resume play in the same state it was before the save  🍎 <b>Chao </b> 	
					
* <strike>Logging window clearly showing that the d20 rules are followed during game play</strike>, including dice rolls, and all applicable values and <strike>modifiers used in the calculations</strike> 🍎 <b>Chao </b> 
						
*  Strategy pattern for character turn 🍎 <b>Chao </b> 
							
								
## 	Programming process						15	
*  Architectural design—short document including an architectural design diagram.  Short but complete and clear description of the design, which should break down the system into cohesive modules. The architectural design should be reflected in the implementation  of w ell-separated modules and/or folders.			
							
*  Proper usage of design patterns as described above in the functional requirements. Software versioning repository—well-populated history with many dozens of commits,	distributed evenly among team members,  as w ell as evenly distributed over the time allocated to the build. A tagged version should have been created for build 1 and build 
				
*  API documentation—completed for all	files, all classes and all methods.				3	
						
* Unit testing framework—at least 25 relevant test cases testing the most important aspects of the code.		Must include tests for: <br>
(7) the Builder pattern correctly assigns ability scores, 🍎 <b>Chao </b>  <br>
(8) the weapons’ special effects in combat using the Decorator pattern,  🍐 <b>Arad</b> <br>
(9) an attack roll is using all the correct attack modifiers,🍎 <b>Chao </b> 	
(10) an attack hits if the attack roll is greater than the armor class of the target, the damage inflicted is using the right damage modifiers, 🍎 <b>Chao </b> 	
(11) weapons are usable within their effective range, 🍎 <b>Chao </b> 	
(12) character actions are according to their adopted strategy. 🍎 <b>Chao </b>  <br>
There should be a 1-1 relationship between a test class and a tested class. All tests should be runnable using a unique test suite.					
						
* Coding standards —documented description of coding standard used. Consistent and proper use of code layout, naming conventions and comments, absence of “commented  out” code.				
