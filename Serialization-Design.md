# Serialization Design

The save method from the World class will save all of the game's variables as a comma-delimited string in a text file.       
Example:       

PLAYER;CLIPSIZE,CLIPREST,POINTS,SCORE     
STRONGHOLD;HEALTH      
SCORE;NAME,SCORE,DIFFICULTY     
ENEMY;TYPE     
WEAPON;TYPE     
END;        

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




