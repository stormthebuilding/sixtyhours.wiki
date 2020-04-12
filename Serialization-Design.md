# Serialization Design

The save method will save all of the game's variables as a comma-delimited string in a text file. Each game object will start its own line with its name followed by a semicolon. All of its variables will follow it, each followed by a comma (except the last).
The load method will extract data from a text file and set the appropriate object's variables to the data.           
General format:       
      
PLAYER;CLIPSIZE,CLIPREST,POINTS,SCORE     
STRONGHOLD;HEALTH      
SCORE;NAME,SCORE,DIFFICULTY     
ENEMY;TYPE     
WEAPON;TYPE     
END;           
        
Note that more than one SCORE, ENEMY, or WEAPON could be possible. 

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




