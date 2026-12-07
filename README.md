**CC104-DA_2-1-Group7-Bubble_Pop_Challenge**

**Project Overview**

Bubble Pop Challenge is an interactive, browser-based game developed as a term project for CC104 – Data Structures and Algorithms (BSIT DA 2-1, Group 7) at Pangasinan State University – Bayambang Campus. Bubbles appear on the screen and keep growing; the player must pop them before they reach their maximum size and burst. The game demonstrates dynamic data structures, array traversal, searching, filtering, recursion, and real-time state management using vanilla JavaScript (with jQuery), HTML5, and CSS3.

**Creators / Group Members**
 * Mark Joshua N. Solano
 * Jake B. Rivas
 * Rommel F. Iran
 * Johnlery R. De Vera

**Gameplay Instructions**
 * Objective: Pop growing bubbles before they reach their maximum size (90 px) and burst. Score as many points as you can and reach the highest level.
 * Controls: Click (mouse) or tap (touch screen) a bubble to pop it.
 * Lives: You start with 3 lives (hearts). Each normal bubble that bursts costs 1 life. The game ends when all lives are lost.
 * Combo: Popping bubbles within 0.9 seconds of each other builds a combo multiplier, up to x5. A burst or a Bomb resets the combo.
 * Scoring: Each pop gives 10 + round((90 − bubble size) / 10) points, multiplied by the combo. Popping a bubble while it is still small earns more points.
 * Reset: Click the Reset button at any time to clear the board and return to the start screen. After a game ends, click Play Again to start a new session.
 * Best Score: Your highest score is saved in the browser (localStorage) and shown as Best Score.
Special Bubbles
| Bubble | Color | Effect |
|---|---|---|
| Normal | Cyan → red as it grows | Gives points. Burst = lose 1 life. |
| Golden | Gold | +1 life (up to 3) and +20 bonus points. |
| Freeze | Blue | Slows bubble growth by 70% for 4 seconds. |
| Chain | Purple | Pops every bubble within 140 px of it. |
| Bomb | Black | Popping it costs 1 life. Avoid it! (It does not cost a life if it bursts on its own.) |
Special bubbles appear randomly: Golden 8%, Bomb 9%, Freeze 8%, Chain 8%, Normal 67%.
Levels
| Level | Score Needed | Growth Speed (px / 50 ms) | New Bubble Every | Theme |
|---|---|---|---|---|
| 1 | 0 | 0.8 | 1.10 s | Ocean Blue |
| 2 | 150 | 1.0 | 0.95 s | Neon Purple |
| 3 | 400 | 1.2 | 0.80 s | Toxic Green |
| 4 | 800 | 1.4 | 0.65 s | Volcanic Orange |

**Data Structures and Algorithms (DSA) Implementation**
In accordance with the project specifications for Project 5 (Bubble Pop Challenge), the application implements the following data structures and algorithms.
Data Structures
1. Array of Objects – bubbles
Active bubbles are stored in a dynamic JavaScript array. Each element is an object describing one bubble:
let bubbles = [
  { id: 1, type: "normal", size: 24, x: 320, y: 180, vx: 0.45, vy: -0.31 }
];

| Property | Description |
|---|---|
| id | Unique number given to each bubble (used for searching and DOM matching) |
| type | normal, golden, bomb, freeze, or chain |
| size | Current diameter in pixels (starts at 24, bursts at 90) |
| x, y | Center position inside the game area |
| vx, vy | Horizontal and vertical movement per tick |
2. Array of Configuration Objects – LEVELS
Stores the score threshold, theme, growth speed, and spawn interval of each level.
3. Object as Constant Map – TYPES
A key-value object that names the five bubble types (NORMAL, GOLDEN, BOMB, FREEZE, CHAIN) to avoid typing mistakes.
4. Set – liveIds
Created inside render() for fast O(1) lookups of which bubbles still exist.
5. Temporary Arrays
burst and nearby are new arrays produced by filter() to hold bubbles that burst or are close to a chain bubble.
6. Key-Value Storage – localStorage
Saves the best score (bubbleBestScore) so it survives page refreshes.

**Algorithms**
| Algorithm | Where Used | Time Complexity |
|---|---|---|
| Linear Search | findBubbleById() looks for a bubble by its id | O(n) |
| Array Traversal | tick() grows and moves every bubble every 50 ms | O(n) |
| Filtering (Removal) | Removing burst bubbles in tick() and popped bubbles in popBubble() | O(n) |
| Proximity Search (Euclidean distance) | Chain bubble finds neighbors within 140 px using getDistance() | O(n) |
| Recursion | Chain reaction calls popBubble() for each nearby bubble | O(n) per chain level |
| Weighted Random Selection | getRandomType() picks a bubble type from probability ranges | O(1) |
| Reverse Linear Scan | updateLevelAndTheme() finds the highest level reached | O(L), L = 4 levels |
| Array-to-DOM Synchronization | render() adds, updates, and removes bubble elements using a Set | O(n) |
Distance formula (Chain bubble):
distance = Math.sqrt((x1 - x2) * 2 + (y1 - y2) * 2);   // pop if distance < 140

**Key Functions**
| Function | Purpose |
|---|---|
| randomInt(min, max) | Returns a random whole number in a range |
| findBubbleById(id) | Linear search for a bubble in the bubbles array |
| getDistance(b1, b2) | Computes the distance between two bubbles |
| getRandomType() | Randomly chooses the type of a new bubble |
| playSound(sound) | Rewinds and plays a sound effect safely |
| spawnBubble() | Creates a new bubble at a random position (max 10 on screen) |
| tick() | Main game loop (every 50 ms): grows, moves, and bursts bubbles |
| popBubble(id, isChainTrigger) | Pops a bubble, updates combo, score, lives, and special effects |
| updateLevelAndTheme() | Checks the score, changes level, theme, and spawn speed |
| startGame() | Resets the game state and starts the timers |
| endGame() | Stops timers, saves the best score, shows the Game Over screen |
| resetGame() | Returns the game to the start screen |
| render() | Draws the bubbles array, score, level, combo, and hearts on the screen |
| renderHearts() | Draws the lives as heart icons |
| floatText(x, y, text, type) | Shows a floating text effect (e.g., +17, BOOM!) |
| clearArea() | Removes all bubbles and floating text from the screen |
**Project Structure**
CC104-DA_2-1-Group7-Bubble_Pop_Challenge/
├── index.html          # Page layout and game screens
├── README.md           # Project documentation
├── css/
│   └── style.css       # Styling, themes, bubble types, animations
├── js/
│   └── game.js         # Game logic (data structures and algorithms)
├── assets/
│   ├── Bubble-Popping.mp3
│   └── WrongBubble-Sounds.mp3
└── screenshots/        # Images used in this README

**Launch Instructions**
Requirements: A modern web browser (Google Chrome, Microsoft Edge, or Mozilla Firefox) and an internet connection (jQuery and Bootstrap are loaded from a CDN). No server or installation is needed.
 * Clone the repository or download it as a ZIP file:
git clone https://github.com/<your-username>/CC104-DA_2-1-Group7-Bubble_Pop_Challenge.git

 * Extract the ZIP file (if downloaded) and keep the folder structure shown above.
 * Open the project folder and double-click index.html (or right-click → Open with → your browser).
 * Click START GAME and start popping bubbles!
Tip: If there is no sound, check that the assets folder contains both .mp3 files.

Technologies Used
 * HTML5, CSS3, JavaScript (ES6)
 * jQuery 3.7.1
 * Bootstrap 5.3.3
 * Browser localStorage and HTML5 Audio