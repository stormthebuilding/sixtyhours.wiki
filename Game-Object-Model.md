![](https://raw.githubusercontent.com/stormthebuilding/sixtyhours/master/Model%20Diagram.png)

# World
* String difficulty
* String userName
* int id
* static int nextId
* ArrayList<Object> objectCollection

* private instance
* public static instance()
* getDifficulty()
* setDifficulty(String difficulty)
* getUserName()
* setUserName(String userName)
* getId()
* setId(int id)
 
# Player (! pending ! to merge into the world class)
* int clipCapacity;
* int clipRest;
* int point;
* int score;
* getClipCapacity()
* setClipCapacity(int clipCapacity)
* getClipRest()
* setClipRest(int clipRest)
* getPoint()
* setPoint(int point)
* getScore()
* setScore(int score) 

### Weapon Enum  
Weapon {PISTOL, RIFLE, SNIPER, GRENADE} 

# Stronghold (! pending ! to merge into the world class)'
* int health = 100
* getHealth()
* setHealth()
# Enemy
* EnemyType type
* moveEnemy()
* movedestroyEnemy()
* attack()
* EnemyType type
 
### Enermy Enum 
EnemyType {BASIC, ADVANCED, BOSS} 