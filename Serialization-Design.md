# Serialization Design

The save method will save all of the game's variables as a comma-delimited string to a text file. Each game object will start its own line with its name followed by a semicolon. All of its variables will follow it, each followed by a comma. The last variable in each line will not be followed by a comma.        
The load method will extract data from a text file and set the appropriate object's variables to the data. With the current serialization design, the game objects can be saved and loaded in any order.        
          
### General format:            
Note that more than one SCORE, ENEMY, or WEAPON could be possible.     
      
PLAYER;POINTS,SCORE,CURRENTWEAPONTYPE              
STRONGHOLD;HEALTH      
WORLD;DIFFICULTY,USERNAME,ID,SCORE,COINS,CURRENTWAVE,NEXTID,CHEATMODE  
ENEMY;TYPE,ID,XPOS,YPOS,SPEED,HEALTH,DAMAGE,NEXTID     
WEAPON;TYPE,DAMAGE,MAGAZINE,MAGAZINEREST     
END;            

### Variables
* CLIPSIZE - The number of shots the player's clip can hold      
* CLIPREST - The number of shots remaining in player's clip      
* POINTS - The number of points the player has accumulated 
* SCORE - The player's current score      
* CURRENTWTYPE - The type of weapon the player is currently using
* CURRENTWCOST - The cost of the weapon the player is currently using
* CURRENTWDAMAGE - The damage per shot of the weapon the player is currently using 
* HEALTH - The number of hitpoints the stronghold currently has      
* NAME - The name of the player the score belongs to    
* SCORE - The score     
* DIFFICULTY - The level of difficulty the score was achieved on      
* TYPE - The type of the enemy      
* XPOS - The position of the enemy in relation to the x-axis
* YPOS - The position of the enemy in relation to the y-axis
* SPEED - The speed of the enemy 
* HEALTH - The number of hitpoints the enemy currently has
* DAMAGE - The damage per hit of the enemy
* TYPE - The type of the weapon     
* COST - The cost of the weapon
* DAMAGE - The damage per shot of the weapon   

### Source code files        
* [Serializer interface](https://github.com/stormthebuilding/sixtyhours/blob/master/src/main/java/Model/Serializer.java)
* [Load/Save methods](https://github.com/stormthebuilding/sixtyhours/blob/master/src/main/java/Model/World.java)
* [Unit tests](https://github.com/stormthebuilding/sixtyhours/blob/master/src/test/java/WorldTest.java)
* [Test save file](https://github.com/stormthebuilding/sixtyhours/blob/master/testSave.txt)
* [Test load file](https://github.com/stormthebuilding/sixtyhours/blob/master/testLoad.txt)







