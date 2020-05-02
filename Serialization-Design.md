# Serialization Design

The save method will save all of the game's variables as a comma-delimited string to a text file. Each game object will start its own line with its name followed by a semicolon. All of its variables will follow it, each followed by a comma. The last variable in each line will not be followed by a comma.        
The load method will extract data from a text file and set the appropriate object's variables to the data.        
          
### General format:            
Note that more than one ENEMY or WEAPON could be possible.     
      
PLAYER;POINTS,SCORE,CURRENTWEAPONTYPE              
STRONGHOLD;HEALTH      
WORLD;DIFFICULTY,NAME,ID,SCORE,COINS,CURRENTWAVE,NEXTID,CHEATMODE  
ENEMY;TYPE,ID,XPOS,YPOS,SPEED,HEALTH,DAMAGE,NEXTID     
WEAPON;TYPE,DAMAGE,MAGAZINE,MAGAZINEREST     
END;            

### Variables     
* POINTS - The number of points the player has accumulated 
* SCORE - The player's current score      
* CURRENTWEAPONTYPE - The type of weapon the player is currently using
* HEALTH - The number of hitpoints the stronghold currently has      
* DIFFICULTY - The level of difficulty 
* NAME - The name of the player the score belongs to    
* SCORE - The score   
* COINS - The current number of coins
* CURRENTWAVE - The current wave number
* CHEATMODE - Whether cheat mode is enabled or not
* TYPE - The type of the enemy      
* ID - The ID of the enemy
* XPOS - The position of the enemy in relation to the x-axis
* YPOS - The position of the enemy in relation to the y-axis
* SPEED - The speed of the enemy 
* HEALTH - The number of hitpoints the enemy currently has
* DAMAGE - The damage per hit of the enemy
* TYPE - The type of the weapon     
* DAMAGE - The damage per shot of the weapon   
* MAGAZINE - The magazine size of the weapon
* MAGAZINE REST - The remaining shots in the magazine of the weapon

### Source code files        
* [Serializer interface](https://github.com/stormthebuilding/sixtyhours/blob/master/src/main/java/Model/Serializer.java)
* [Load/Save methods](https://github.com/stormthebuilding/sixtyhours/blob/master/src/main/java/Model/World.java)
* [Unit tests](https://github.com/stormthebuilding/sixtyhours/blob/master/src/test/java/WorldTest.java)
* [Test save file](https://github.com/stormthebuilding/sixtyhours/blob/master/testSave.txt)
* [Test load file](https://github.com/stormthebuilding/sixtyhours/blob/master/testLoad.txt)







