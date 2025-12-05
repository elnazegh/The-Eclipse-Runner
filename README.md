THE ECLIPSE RUNNER - README

A top-down survival arena game built in Unity.

OVERVIEW
The Eclipse Runner is a fast-paced survival game where the player must defeat waves of enemies, manage health, shooting mechanics, and survive inside an arena. The project contains:
- Main Menu, Game, Win, Lose scenes
- Pause system
- Volume slider with save/load
- Sound effects and music
- Enemy AI and player damage
- Shooting system
- Saving progress for the Continue button

CONTROLS
- Move: WASD / Arrow Keys
- Shoot: Space or Left Mouse
- Pause: ESC
- Menu Navigation: Mouse

SCENES
- MainMenu
- Game
- Win
- Lose
- Settings
- Controls

AUDIO SYSTEM
Includes:
- Background music
- Shooting sound
- Enemy hit sound
- UI button clicks
Volume saved using PlayerPrefs.SetFloat("Volume", v)

SAVING & LOADING
The game saves:
- Volume settings
- Whether the user has played before (Continue button)
Using PlayerPrefs.

SCRIPTS INCLUDED
- PlayerHealth
- PlayerShooting
- EnemyDamage
- EnemySpawner
- VolumeController
- GameManager
- PauseMenu

EMERGENT GAMEPLAY
Enemies spawn in waves and chase the player, creating organic difficulty progression.

KNOWN ISSUES
- Enemies may overlap if spawned too close
- Audio balancing may require adjustment

BUILD INSTRUCTIONS
1. Open Unity
2. File → Build Settings
3. Add all scenes
4. Choose Windows build
5. Build into an empty folder
6. ZIP folder for submission



