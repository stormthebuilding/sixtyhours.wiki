# Serialization Design

The save method will save all of the game's variables as a comma-delimited string to a text file. Each game object will start its own line with its name followed by a semicolon. All of its variables will follow it, each followed by a comma. The last variable in each line will be followed by a comma.        
The load method will extract data from a text file and set the appropriate object's variables to the data. With the current serialization design, the game objects can be saved and loaded in any order.        
          
### General format:            
Note that more than one SCORE, ENEMY, or WEAPON could be possible.     
      
PLAYER;CLIPSIZE,CLIPREST,POINTS,SCORE     
STRONGHOLD;HEALTH      
SCORE;NAME,SCORE,DIFFICULTY     
ENEMY;TYPE     
WEAPON;TYPE     
END;            

### Variables
* CLIPSIZE - Number of shots the player's clip can hold      
* CLIPREST - Number of shots remaining in player's clip      
* POINTS - Number of points the player has accumulated 
* SCORE - The player's current score      
* HEALTH - Number of hitpoints the stronghold currently has      
* NAME - The name of the player the score belongs to    
* SCORE - The score     
* DIFFICULTY - The level of difficulty the score was achieved on      
* TYPE - The type of the enemy      
* TYPE - The type of the weapon             

### Source code files        
* [Unit tests](https://github.com/stormthebuilding/sixtyhours/blob/master/src/test/java/WorldTest.java)
* [Load/Save methods](https://github.com/stormthebuilding/sixtyhours/blob/master/src/main/java/Model/World.java)
* [Serializer interface](https://github.com/stormthebuilding/sixtyhours/blob/master/src/main/java/Model/Serializer.java)
* [Test load file](https://github.com/stormthebuilding/sixtyhours/blob/master/testLoad.txt)
* [Test save file](https://github.com/stormthebuilding/sixtyhours/blob/master/testSave.txt)






