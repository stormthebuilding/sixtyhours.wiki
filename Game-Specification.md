# Storm the Stronghold Game Specification

# Project Overview

# Gameplay
The goal of the game is to keep the fortress from being destroyed until the final wave. Enemies will come in waves, each more difficult than the last. The player has two different actions: attack or shop, both are accessible at any time during the game. To attack, the player uses the mouse to click the spot to attack, if they clicked an enemy, health is taken from that enemy.  Each attack will decrease the amount of ammo in the players weapon, and the player must reload when that amount reaches zero.  The player can also use the shop to buy upgrades for a variety of different things. The game will continue until the final wave is complete or the fortress' health reaches zero, at which point the final score is added to the highscores menu. After the final wave is completed, the player will have the option to continue into 'endless mode'. If the player chooses to do so, the waves will continue until the player looses. The score will continue to increase as well.

# Enemies
The enemies that are attacking the fortress are robots. Different robots have different types of attacks, different amounts of health, and give different amounts of points for being destroyed. There are 4 different types of robots: basic, advanced, heavy, and boss. Basic are the weakest in attack and health. Advanced are the same as basic except they are stronger in attack and health than basic. Heavy has a very high amount of health and high damage but move very slowly. Boss is the strongest of all enemies, and usually spawns at distinct waves. For normal, the boss spawns on the final wave.

# Shop
At the shop the player can spend coins obtained from defeating enemies on equipment, upgrades, or structures. Equipment includes a variety of different types of weapons, buffs, and utilities that will make destroying enemies easier. Upgrades include upgrading current gear that the player has purchased or making structures more efficient. Structures include extra defenses that the enemies have to fight through as well as different types of turrets that will automatically fire at enemies passing by.

# Scoring
Scoring is determined in several different ways. The player can gain points by defeating enemies and upgrading equipment. Points will also be added based on survival time. At the start of the game, the total points starts at zero. Points will be added for each enemy defeated, the number of points gained will be determined by which type of enemy was defeated. Upgrading equipment and structures will also add points. The time is what adds the most points to the total, and is determined by difficulty. Easy: time fortress health >= 90% * 10, or time fortress health < 90% * 5. Normal: time fortress health >= 90% * 20, or time fortress health < 9% * 15. Hard: time fortress health >= 90% * 30, or time fortress health < 90% * 25.

# Difficulty Levels
There are three difficulty levels: normal, hard and insane. These levels will determine rates of spawning for the enemies, and how expensive items at the shop will be. On normal, spawning and prices are default. On hard, spawning and prices are increased by 5%. On insane, spawning and prices are increased by 10%. Difficulty will also decide how many waves must be completed in order for the player to win.

# Cheat Mode
Clicking an enemy will immediately kill it and the player will begin with a virtually unlimited amount of coins. Score is disabled for cheat mode.

# Title Screen
This is the first screen that is displayed. It will have an option for the player to go to the Help screen to look at the instructions for the game and an option to start playing the game., 

# Help Screen
This screen will give the player step by step instructions to play the game.

# About Screen
This screen will give credit to the programmers who worked on the game and list the game version.

# High Score Screen
This screen will display a list of the top 5 high scores and give the player options to play the game again or quit the game.

# Graphics & Images of Characters
see Graphics Assets folder in main repo

# Sound Effects
see Audio1, Audio2, Audio3, and Audio4 folders in main repo