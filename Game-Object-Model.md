![](https://raw.githubusercontent.com/stormthebuilding/sixtyhours/master/Model%20Diagram.png)

# World
* String difficulty
* String userName
* int id
* static int nextId
* ArrayList<Object> objectCollection
* private instance
* public static instance()
* reset()
* getDifficulty()
* setDifficulty(String difficulty)
* getUserName()
* setUserName(String userName)
* getId()
* setId(int id)
* load()
* save()
 
# Player (! pending ! to merge into the world class)
* int clipCapacity
* int clipRest
* int point
* int score
* attack()
* getClipCapacity()
* setClipCapacity(int clipCapacity)
* getClipRest()
* setClipRest(int clipRest)
* getPoint()
* setPoint(int point)
* getScore()
* setScore(int score)
* serialize()
* deserialize()

# Stronghold (! pending ! to merge into the world class)'
* int health = 100
* breached(EnemyType type)
* getHealth()
* setHealth()
* serialize()
* deserialize()

# Enemy
* EnemyType type
* moveEnemy()
* movedestroyEnemy()
* attack()
* serialize()
* deserialize()

# HighScore
* int maxNumOfHighScoreEntries
* int maxScoresDisplayed
* List<Score> scoresList
* HighScore instance
* addHighScore(Score score)
* findIfScoreQualifiesAsHigh(Score score)
* loadScores(String fileName)
* saveScores(String fileName)
* setScoreList(List<Score> scoreList)
* getScoreList()
* setMaxNumOfHighScoreEntries(int maxNumOfHighScoreEntries)
* getMaxNumOfHighScoreEntries()
* setMaxScoresDisplayed(int maxScoresDisplayed)
* getMaxScoresDisplayed()
* getInstance()
* reset()
* serialize()
* deserialize()

# Score
* String name
* int score
* DifficultyType difficultyType
* setName(String name)
* getName()
* setScore(int score)
* getScore()
* setDifficultyType(DifficultyType difficultyType)
* getDifficultyType()
* toString()
* serialize()
* deserialize()

# Serializer
* serialize()
* deserialize(String data)
 
### Difficulty Enum
DifficultyType {NORMAL, HARD, INSANE}

### Enemy Enum 
EnemyType {BASIC, ADVANCED, BOSS} 

### Weapon Enum  
Weapon {PISTOL, RIFLE, SNIPER, GRENADE} 