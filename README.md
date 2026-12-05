
Group # 12
Name
	Roll No	Modules
Aania Noor	25F-3027	
Module 1, Module 3, Module 4 (shared), Module 12 (shared), Module 13 (shared), Module 15
Maheen Waheed	25F-3040
Module 2, Module 4 (shared), Module 5, Module 7, Module 8, Module 13 (shared)
Uswa Fatima	25F-3073	
Module 4 (shared), Module 6, Module 9, Module 10, Module 11, Module 12 (shared), Module 14
Repo Link: https://github.com/Aania-Noor/Coal_Project_BSE-3A_25F-3040_25F-3073_25F-3027.git 

Declaration
We, Aania Noor , Maheen Waheed and Uswa Fatima, hereby declare that the project titled "Super Mario Engine" submitted for the course EL2003 – Computer Organization and Assembly Language is our original work. 
Table of Contents
1. Introduction	3
1.1 Objectives	4
1.2 Tools and Technologies	4
1.3 Controls	5
2. Game Overview and Scope	5
2.1 Main Game Elements	6
2.2 Game Screens / States	6
2.3 Initial Game Conditions	6
3. Technical Specifications	6
4. Team contributions	7
4.4 Integration and Shared Testing	8
5. Implementation Overview	9
5.1 Program Setup and Video Mode	9
5.2 Graphics and Level Map	9
5.3 Sprites and Frame Buffer	9
5.4 Keyboard and Timer	9
5.5 Movement and Physics	9
5.6 Collision Detection	9
5.7 Enemies and Collectibles	10
5.8 Score, Health and HUD	10
5.9 Game States and Reset	10
6. Rules Verification	10
7. Output Screenshots	11
Figure 1 – Title screen	11
Figure 2 – Gameplay with full HUD	12
Figure 3 – Scrolling at first camera position	13
Figure 4 – Scrolling at a second camera position	14
Figure 5 – Small Mario and Super Mario	14
Figure 6 –Question block	15
Figure 7 – Brick interaction	17
Figure 8 – Goomba stomp and points	18
Figure 9 – Koopa shell and shell kill	19
Figure 10 – Mario hurt as Super	19
Figure 11 – Enemy death and Life-lost	20
Figure 12 – Pit death	20
Figure 13 – Flag pole and Level Complete	21
Figure 14 – Pause and Game Over	21
Figure 15 – Clean exit to DOS	22
Figure 16 – GitHub repository and commits	22
8. Learning Outcomes	22
8.1 Aania Noor	22
8.2 Maheen Waheed	23
8.3 Uswa Fatima	23
9. Limitations and Future Improvements	23
10. Source Code	23
12. References	144

1. Introduction
Super Mario Engine is a single-player, side-scrolling platform game developed as the EL2003 Computer Organization and Assembly Language semester project. The player controls Mario, moves through a level, jumps over obstacles, interacts with enemies, collects coins and power-ups, and attempts to reach the flag pole.
The project focuses on low-level programming concepts rather than using a ready-made game engine. The assigned technical environment is 16-bit x86 real mode, NASM assembler, the .COM executable format and DOSBox. The project specification describes VGA Mode 13h (320 × 200 pixels, 256 colours), direct video-memory access, interrupt-based keyboard and timer handling, fixed-point movement calculations, and reusable assembly procedures.
The main purpose of the project is to apply assembly-language concepts in a complete interactive program. These include registers, memory addressing, arithmetic and bitwise operations, conditional branching, loops, procedures, stack parameters, software interrupts, hardware interrupts and string instructions.
Rules:
•	Mario starts with 3 lives, as Small Mario (HP = 1), with 300 seconds on the clock.
•	Points are earned by collecting coins (+200), stomping enemies (100–8000), kicking shells (+400), killing enemies with a sliding shell (+500), collecting mushrooms (+1000), breaking bricks as Super Mario (+50), touching the flagpole (100–5000), and time-left bonus (+50/second).
•	Health is lost when touched by an enemy: Super Mario shrinks to Small; Small Mario dies.
•	A life is lost instantly by falling into a pit or when the clock reaches 0.
•	The level is won by touching the flagpole. Game over occurs when the last life is lost.
1.1 Objectives
Create a playable platform-game structure in 16-bit x86 assembly.
Display a colourful game screen and a level containing platforms, obstacles and game objects.
Read player input and update movement and game activity.
Apply game rules for collisions, scoring, health, lives, time and level completion.
Organize the implementation into modules and document individual contributions.
Test the game in DOSBox and provide evidence through screenshots and a public GitHub repository.

1.2 Tools and Technologies

Tool / technology	Purpose
NASM	Assembler used to assemble x86 assembly source into a binary program.
DOSBox	DOS environment/emulator used to run the .COM game.
MARIO.COM	Uploaded executable supplied for this report preparation.
x86 Assembly	Low-level programming language and target instruction set.
Microsoft Word	Report preparation and formatting.
GitHub	Repository for source files, executable, README and commit history.

1.3 Controls
Control	Intended action (verify against your actual build)
Left Arrow	Move Mario left.
Right Arrow	Move Mario right.
Left Shift	Run / increase movement speed.
Space	Jump; holding may change jump height.
P	Pause or resume the game.
Up / Down + Enter	Navigate and select a title-menu option.
Esc	Return to title or exit according to the current screen.

2. Game Overview and Scope
The game is designed around a scrolling platform level. The project guideline requires at least 60 columns by 12 rows (at least 960 pixels wide), with ground, pits, bricks, question blocks, pipes, coins, stairs and a flag pole. The player is expected to move, jump, interact with objects and enemies, and reach the end of the level.
2.1 Main Game Elements
Element	Description from the project specification
Mario  	Playable character with Small and Super forms and health values of 1 and 2.
Goomba	Enemy that walks and can be defeated by a stomp.
Koopa Troopa	Enemy that can become a stationary shell and then a moving shell.
Coins	Collectibles that increase the score and coin counter.
Question blocks	Blocks that can release a coin or mushroom when hit from below.
Mushroom	Power-up that changes Small Mario into Super Mario.
Bricks	Can be broken by Super Mario when hit from below.
Flag pole	Touching it triggers the level-win sequence.

2.2 Game Screens / States
The specification identifies the following states: Title, Playing, Paused, Dying, Life Lost, Win Sequence, Level Complete, Game Over and Exit. The title screen provides the start and exit choices. During play, the game updates the player, world objects, collisions, score and display. Pausing freezes the gameplay and clock. Death and winning lead to their respective transition screens.
2.3 Initial Game Conditions
A new game begins with 3 lives, Small Mario (HP 1) and 300 seconds. The score and coin counter begin at zero. The required HUD displays score, coins, world, time, lives and health. Confirm these initial values in the actual executable before inserting the corresponding screenshot.
3. Technical Specifications
Specification	Required setting
Processor mode	16-bit x86, Real Mode
Assembler	NASM
Execution environment	DOSBox v0.74-3 or later
Executable	MARIO.COM, .COM format, entry point at ORG 100h
Graphics	VGA Mode 13h, 320 × 200, 256 colours
Video memory segment	A000h
Frame rate target	18–30 frames per second, timer-driven
Position / velocity representation	8.8 fixed-point format, as specified
Restrictions	No C libraries, game engines or DOS graphics extensions; no fixed delay loops for game timing.

Memory note: the guideline states that a full-screen 64,000-byte frame buffer cannot simply be placed beside the program in its .COM segment. The implementation must explain where its off-screen buffer is stored and how memory is reserved. The guideline also asks for an original map and a working map so that a reset can restore changed tiles.
The exact memory allocation method and the actual implementation details must be confirmed from the original .ASM source. They cannot be established from the supplied executable alone.
4. Team contributions
The project specification divides the work into 15 modules in five phases. The following is the proposed balanced allocation for the three group members. Update it if the actual GitHub history or work performed differs.
Member	Modules	Assigned work
Aania Noor (25F-2027)	1, 3, 4 (shared), 12 (shared), 13 (shared), 15	Program skeleton and build setup; level map and tile drawing; sprites; coin/block data; 32-bit scoring and popups; level/game reset and clean DOS exit.
Uswa Fatima (25F-3073)	2, 4 (shared), 5, 7, 8, 13 (shared)	Video mode and colours; sprite blitter; off-screen frame buffer and block operations; keyboard (INT 09h) and timer (INT 08h) handlers; ROM font and HUD rendering.
Maheen Waheed (25F-3040)	4 (shared), 6, 9, 10, 11, 12 (shared), 14	Entity/character rendering; camera and scrolling; 8.8 fixed-point physics; tile and entity collision detection; enemies and shells; interactive blocks and mushroom; game states and screens.

4.1 Aania Noor (25F-2027)
Aania handled the .COM program skeleton (ORG 100h, DOS memory setup, and clean exit in Module 1), the 60×12 level map, tile lookup, and rendering (Module 3), NES pixel-art sprite matrices (Module 4, shared), coin collection and 100-coin 1-UPs (Module 12, shared), 32-bit scoring and floating popups (Module 13, shared), and level/game reset routines using REP MOVSB (Module 15).
4.2 Uswa Fatima (25F-3073)
Uswa handled VGA Mode 13h initialization and clipped rectangle drawing (Module 2), the transparent mirrored sprite blitter (Module 4, shared), the 64 KB off-screen frame buffer using REP STOSW and REP MOVSW (Module 5), custom INT 09h multi-key input (Module 7), INT 08h PIT timer synchronization (Module 8), and ROM BIOS font, parallax scenery, and HUD rendering (Module 13, shared)..
4.3 Maheen Waheed (25F-3040)
Maheen handled character/entity rendering and invulnerability blinking (Module 4, shared), forward-scrolling camera tracking (Module 6), 8.8 fixed-point movement, sprinting, and variable jump physics (Module 9), tile, pit, flagpole, and AABB entity collisions (Module 10), Goomba/Koopa AI, shell kicks, and stomp combos (Module 11), interactive bricks, ? blocks, and Super Mushroom physics (Module 12, shared), and all 9 game states and UI screens (Module 14).

4.4 Integration and Shared Testing
All three members should jointly test the integrated game, review the source code, verify the required game rules, prepare the README and confirm that each member can explain the complete program during the viva. Each member should make at least four to five meaningful commits from their own GitHub account, as required by the project guideline.
5. Implementation Overview
This section describes the intended role of each module based on the instructor's specification. Replace or supplement the descriptions with the exact procedure names and implementation details found in the group's original NASM source file. Do not claim that a feature passed testing unless the team has tested it.
5.1 Program Setup and Video Mode
The program begins as a .COM executable. The setup routine initializes the required display mode and data structures. On exit, the program should restore text mode and return control to DOS.
5.2 Graphics and Level Map
The graphics subsystem draws the level using tiles and sprites. A tile map represents the environment. Tile lookup supports collision and block interactions. The guideline specifies original and working copies of the map.
5.3 Sprites and Frame Buffer
Sprite drawing places the hero, enemies and objects on the screen. The frame-buffer approach draws a complete frame away from visible video memory and copies it to the display to reduce flicker.
5.4 Keyboard and Timer
Keyboard input is intended to be handled through a key-state table so multiple keys can be held. A timer interrupt or timer hook provides regular game updates and timekeeping.
5.5 Movement and Physics
Mario's movement is intended to use horizontal acceleration, friction, running speed, gravity and jumping. The guideline specifies 8.8 fixed-point position and velocity values and variable jump height.
5.6 Collision Detection
Collision logic checks Mario against solid map tiles, enemies, shells, coins, mushrooms and the flag. The specification distinguishes stomping an enemy from touching it at the side or bottom.
5.7 Enemies and Collectibles
Goombas and Koopas have different behaviour. A stomped Koopa becomes a shell. Coins and power-ups update the game state and score according to the project rules.
5.8 Score, Health and HUD
The HUD displays score, coins, world, time, lives and health. The specification requires a 32-bit score and defines the point values for coins, mushrooms, bricks, enemies and the flag.
5.9 Game States and Reset
The state machine manages the title, gameplay, pause, death, life-lost, win, level-complete and game-over screens. Reset logic restores the level and player state as required.
6. Rules Verification
Complete this table after testing the actual game. The guideline requires one row per rule, the test performed, a pass/fail result and the screenshot figure number. The table below covers the main checks from the game-rule and viva checklists. Mark only observed results.
Rule / feature	Test procedure	Evidence
Start / title menu	Use Up/Down and Enter to start; choose Exit.	Figure 1
Walk, run and jump	Walk both directions; run; tap and hold Space; try a mid-air jump.	Figure 2
Camera scrolling	Walk past screen centre, walk back, then continue to level end.	Figures 3–4
Map coin / coin block	Collect a map coin and hit a coin question block.	Figure 5
Mushroom power-up	Hit mushroom block and collect the mushroom.	Figure 6
Brick behaviour	Hit a brick as Small Mario and as Super Mario.	Figure 7
Goomba stomp / chain	Stomp one Goomba, then two enemies in one jump if possible.	Figure 8
Koopa shell	Stomp Koopa, kick shell into a Goomba, observe shell collision.	Figure 9
Damage as Super Mario	Touch an enemy from the side and observe shrinking/blinking.	Figure 10
Death by enemy	Touch an enemy as Small Mario; observe death and life-lost sequence.	Figure 11
Death by pit / timeout	Fall into a pit; test timer reaching zero if supported.	Figure 12
Flag scoring / win	Touch flag near top and near bottom; observe level-complete bonus.	Figure 13
Pause / Game Over	Press P to pause/resume; reach Game Over if possible.	Figure 14
Clean exit	Exit to DOS and confirm keyboard accepts typing.	Figure 15
Repository / commits	Show public repository and commit history for all members.	Figure 16


7. Learning Outcomes
7.1 Aania Noor
Through the assigned foundation and graphics modules, Aania should explain how a .COM program is organized, how video mode is selected, how drawing coordinates are converted into video-memory offsets, how a tile map is stored, and how sprite and frame-buffer routines work. Replace this paragraph with the learning outcomes she can personally demonstrate.
7.2 Maheen Waheed
Through the assigned scrolling, interrupt, movement and collision modules, Maheen should explain world and screen coordinates, keyboard scan codes, timer ticks, fixed-point movement, gravity, jumping and collision checks. Replace this paragraph with the learning outcomes she can personally demonstrate.
7.3 Uswa Fatima
Through the assigned enemy, item, HUD and integration modules, Uswa should explain entity records, shell states, scoring, health and lives, game-state transitions, reset logic and clean exit. Replace this paragraph with the learning outcomes she can personally demonstrate.
8. Limitations and Future Improvements
1.	Single-Player Mode Only: The game is currently designed for one player at a time, which can be expanded in the future by adding a two-player alternating turn mode.
2.	Classic World 1-1 Campaign: The current version focuses on completing the classic World 1-1 stage, which can be extended by adding bonus underground or castle stages for longer gameplay.
3.	16-Bit VGA Hardware Constraints: To ensure smooth, flicker-free 30 FPS performance in DOSBox Real Mode, the engine uses a 256-color 320x200 palette and fixed-size sprite tables, which could be upgraded to higher resolutions using VESA graphics modes.
Session-Based High Score: Scores are tracked within each active game session, and in a future
