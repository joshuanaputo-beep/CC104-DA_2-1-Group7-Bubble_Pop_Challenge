# Bubble Pop Challenge

**A Real-Time Bubble Popping Game**

Final Project Documentation
**CC104 – Data Structures and Algorithms**

| | |
|---|---|
| **University** | Pangasinan State University – Bayambang Campus |
| **Program** | Bachelor of Science in Information Technology |
| **Class** | BSIT DA 2-1 \| Group 7 |
| **Submitted to** | Jackson S. Soriano |
| **Date** | December 10, 2026 |

**Submitted by (Group Members):**

* Mark Joshua N. Solano
* Jake B. Rivas
* Rommel F. Iran
* Johnlery R. De Vera

---

## Table of Contents

1. [Introduction and Game Overview](#1-introduction-and-game-overview)
2. [Gameplay Instructions](#2-gameplay-instructions)
3. [Data Structures Used](#3-data-structures-used)
4. [Algorithms Used](#4-algorithms-used)
5. [Project Structure and Key Functions](#5-project-structure-and-key-functions)
6. [Launch Instructions](#6-launch-instructions)
7. [Testing and Development Challenges](#7-testing-and-development-challenges)
8. [Game Screenshots](#8-game-screenshots)
9. [Conclusion](#9-conclusion)

---

## 1. Introduction and Game Overview

### 1.1 Introduction

The **Bubble Pop Challenge** is an interactive, browser-based game developed as a term project for **CC104 – Data Structures and Algorithms**. Bubbles appear at random positions on the screen and keep growing in size. The player must click or tap each bubble to pop it before it reaches its maximum size and bursts. The game demonstrates the practical use of dynamic data structures, array traversal, searching, filtering, recursion, and real-time state management using vanilla JavaScript (with jQuery), HTML5, and CSS3.

### 1.2 Objective

The goal of the player is to score as many points as possible and reach the highest level before losing all three lives. Every time a normal bubble grows too big and bursts, the player loses one life. The game is over when no lives remain.

### 1.3 Main Features

* **Growing bubbles:** each bubble starts small (24 px) and keeps growing until it bursts at 90 px.
* **Five bubble types:** Normal, Golden, Freeze, Chain, and Bomb, each with its own effect.
* **Combo system:** popping bubbles quickly builds a score multiplier of up to x5.
* **Five levels:** the game gets faster and the color theme changes as the score increases.
* **Lives and best score:** three heart icons show the remaining lives; the highest score is saved in the browser.
* **Sound and visual effects:** pop and wrong-bubble sounds, floating score text, screen shake, and a freeze glow.
* **Works on mouse and touch screens** using pointer events.

### 1.4 Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure, game area, score board, and start / game-over screen |
| CSS3 and Bootstrap 5.3.3 | Layout, themes, bubble appearance, and animations |
| JavaScript (ES6) and jQuery 3.7.1 | Game logic, data structures, algorithms, and DOM updates |
| HTML5 Audio | Pop and wrong-bubble sound effects |
| Browser localStorage | Saving the best score |

---

## 2. Gameplay Instructions

### 2.1 How to Play

1. Open `index.html` in a web browser and read the start screen.
2. Click **START GAME**. The first bubble appears and new bubbles keep appearing.
3. Click or tap a bubble to pop it. Pop it while it is still small to earn more points.
4. Pop bubbles one after another quickly to build a combo and multiply your score.
5. Use the special bubbles wisely and avoid popping the black Bomb bubbles.
6. Do not let normal bubbles reach the maximum size. Each burst costs one life.
7. When all three lives are gone, the Game Over screen shows your level, bubbles popped, and score. Click **Play Again** to try again.

**Reset:** the **Reset** button at the top right clears the board and returns to the start screen at any time.

### 2.2 Scoring and Combo

* Points per pop = `(10 + round((90 − size) / 10)) × combo multiplier`. A small bubble gives up to 17 base points; a nearly full-size bubble gives 10.
* Popping bubbles within **0.9 seconds** of each other increases the combo. The multiplier goes up to **x5**.
* A bubble that bursts, or popping a Bomb, resets the combo.
* The current combo is shown in floating text such as `+34 (x2)`.

### 2.3 Special Bubbles

| Bubble | Color | Chance | Effect |
|--------|-------|--------|--------|
| **Normal** | Cyan, turns red as it grows | 67% | Gives points. If it bursts, the player loses 1 life. |
| **Golden** | Gold (pulsing) | 8% | Restores 1 life (maximum 3) and gives +20 bonus points. |
| **Freeze** | Blue | 8% | Slows the growth of all bubbles by 70% for 4 seconds. |
| **Chain** | Purple | 8% | Pops every bubble within 140 px of it ("BOOM!"). |
| **Bomb** | Black with red glow | 9% | Popping it costs 1 life and resets the combo. If it bursts on its own, no life is lost. |

### 2.4 Levels

The level increases automatically when the player's score reaches a threshold. Each level changes the color theme, makes bubbles grow faster, and makes new bubbles appear more often.

| Level | Score Needed | Growth per 50 ms | New Bubble Every | Approx. Time to Burst | Theme |
|-------|--------------|------------------|------------------|-----------------------|-------|
| 1 | 0 | 0.8 px | 1.10 s | 4.1 s | Ocean Blue |
| 2 | 150 | 1.0 px | 0.95 s | 3.3 s | Neon Purple |
| 3 | 400 | 1.2 px | 0.80 s | 2.8 s | Toxic Green |
| 4 | 800 | 1.4 px | 0.65 s | 2.4 s | Volcanic Orange |
| 5 | 1300 | 1.6 px | 0.50 s | 2.1 s | Electric Blue |

**Other rules:** no more than 10 bubbles can be on the screen at the same time, and the best score is stored in the browser so it remains after refreshing the page.

---

## 3. Data Structures Used

The game keeps all of its information in a small number of data structures. The main data structure is an array of objects that stores every bubble currently on the screen. The screen is always drawn from this data, so the data structure is the "source of truth" of the game.

### 3.1 Array of Objects – bubbles

Active bubbles are stored in a dynamic JavaScript array named `bubbles`. Each element is an object that holds the attributes of one bubble. Bubbles are added when they spawn and removed when they are popped or burst, so the array grows and shrinks while the game runs.

```javascript
let bubbles = [
  { id: 1, type: "normal", size: 24,
    x: 320, y: 180, vx: 0.45, vy: -0.31 },
  { id: 2, type: "golden", size: 51,
    x: 140, y: 260, vx: -0.20, vy: 0.60 }
];
```

| Property | Description |
|----------|-------------|
| `id` | Unique number given to every bubble (`nextId++`). Used for searching and for matching the bubble to its screen element. |
| `type` | Bubble type: normal, golden, bomb, freeze, or chain. |
| `size` | Current diameter in pixels. Starts at 24 and bursts at 90. |
| `x, y` | Center position of the bubble inside the game area. |
| `vx, vy` | Horizontal and vertical movement per tick (random value between −0.8 and 0.8). |

| Operation | How it is done in the code |
|-----------|----------------------------|
| Insert | `bubbles.push({...})` in `spawnBubble()` |
| Search | Loop through the array in `findBubbleById()` |
| Traverse | `bubbles.forEach(...)` in `tick()` and `render()` |
| Delete | `bubbles = bubbles.filter(...)` in `tick()` and `popBubble()` |

### 3.2 Array of Configuration Objects – LEVELS

The level settings are kept in a constant array. Each object stores the score needed, the CSS theme class, the growth speed, and the spawn interval of a level. Using a table of settings means the difficulty can be changed without changing the game logic.

```javascript
const LEVELS = [
  { level: 1, minScore: 0,    theme: "theme-lvl-1", growth: 0.8, spawnMs: 1100 },
  { level: 2, minScore: 150,  theme: "theme-lvl-2", growth: 1.0, spawnMs: 950  },
  { level: 3, minScore: 400,  theme: "theme-lvl-3", growth: 1.2, spawnMs: 800  },
  { level: 4, minScore: 800,  theme: "theme-lvl-4", growth: 1.4, spawnMs: 650  },
  { level: 5, minScore: 1300, theme: "theme-lvl-5", growth: 1.6, spawnMs: 500  }
];
```

### 3.3 Object as a Constant Map – TYPES

`TYPES` is a key-value object that gives a name to each bubble type. Using `TYPES.BOMB` instead of typing the text "bomb" everywhere avoids spelling mistakes.

```javascript
const TYPES = { NORMAL: "normal", GOLDEN: "golden", BOMB: "bomb",
                FREEZE: "freeze", CHAIN: "chain" };
```

### 3.4 Set – liveIds

Inside `render()`, a Set of the ids of all bubbles in the array is created. The function uses it to quickly check (O(1)) whether a bubble on the screen still exists in the data, and removes the screen element if it does not.

```javascript
const liveIds = new Set(bubbles.map(b => b.id));
```

### 3.5 Temporary Arrays – burst and nearby

The `filter()` method creates new arrays that hold a selection of bubbles: `burst` holds the bubbles that reached the maximum size in the current tick, and `nearby` holds the bubbles within 140 px of a popped Chain bubble.

### 3.6 Key-Value Storage – localStorage

The best score is saved in the browser's localStorage under the key `bubbleBestScore` and is read again when the game loads, so it is not lost when the page is refreshed.

### 3.7 Game State Variables

| Variable | Purpose |
|----------|---------|
| `score` | Current score |
| `popped` | Number of bubbles popped by the player |
| `lives` | Remaining lives (0 to 3) |
| `currentLevel` | Current level (1 to 5) |
| `comboCount, lastPopTime` | Current combo and the time of the last pop (for the 0.9-second rule) |
| `freezeTimerMs` | Remaining freeze time in milliseconds |
| `running` | true while a game is in progress |
| `tickTimer, spawnTimer` | Timer IDs of the game loop and the bubble spawner |
| `bestScore` | Highest score, loaded from localStorage |

---

## 4. Algorithms Used

The algorithms below work on the data structures from Section 3. In the time complexities, n is the number of bubbles on the screen (at most 10).

### 4.1 Linear Search – findBubbleById()

When the player clicks a bubble, the game only knows the bubble's id. The function checks the array one element at a time until it finds a matching id, or returns null if there is none.

```
FOR each bubble in bubbles
    IF bubble.id equals id THEN RETURN bubble
RETURN null
```

**Time complexity:** O(n)

### 4.2 Array Traversal – tick()

Every 50 ms the game loop visits every bubble in the array once. It makes the bubble bigger, moves it, and reverses its direction when it touches a wall of the game area (bounce). When the Freeze effect is active, the growth is multiplied by 0.3.

```
FOR each bubble in bubbles
    bubble.size = bubble.size + activeGrowth
    bubble.x = bubble.x + bubble.vx
    bubble.y = bubble.y + bubble.vy
    IF bubble touches left/right wall THEN bubble.vx = -bubble.vx
    IF bubble touches top/bottom wall THEN bubble.vy = -bubble.vy
```

**Time complexity:** O(n)

### 4.3 Filtering (Removal) – burst detection and popping

To find the bubbles that burst, the array is filtered twice: once to collect the bubbles with size of 90 or more, and once to keep only the smaller ones. Popping a bubble removes it in the same way by keeping every bubble whose id is different. For each burst bubble that is not a Bomb, one life is subtracted and the combo is reset.

```
burst   = bubbles WHERE size >= MAX_SIZE
bubbles = bubbles WHERE size <  MAX_SIZE
FOR each bubble in burst
    IF bubble.type is not BOMB THEN lives = lives - 1
```

**Time complexity:** O(n)

### 4.4 Proximity Search – Chain bubble

When a Chain bubble is popped, the game searches the array for all bubbles that are close to it. The distance between two bubbles is computed with the Euclidean distance formula in `getDistance()`. Bubbles closer than 140 px are collected in the `nearby` array.

```
distance = sqrt( (x1 - x2)^2 + (y1 - y2)^2 )

nearby = bubbles WHERE distance(chainBubble, bubble) < 140
```

**Time complexity:** O(n)

### 4.5 Recursion – Chain reaction

Each bubble in the `nearby` array is popped by calling `popBubble()` again from inside `popBubble()`. If one of those bubbles is also a Chain bubble, it triggers its own search, so the explosion can spread. The recursion always stops because a bubble is removed from the array before its neighbors are searched, so it can never be popped twice. The parameter `isChainTrigger` is set to true for these calls so that chain pops do not increase the combo.

```
FUNCTION popBubble(id, isChainTrigger)
    remove bubble from bubbles
    IF bubble.type is CHAIN THEN
        nearby = bubbles within 140 px
        FOR each target in nearby
            popBubble(target.id, true)      <-- recursive call
```

**Time complexity:** O(n) for each chain level, and at most n bubbles can be popped in total.

### 4.6 Weighted Random Selection – getRandomType()

A random number between 0 and 1 is compared with cumulative probability limits to choose the type of each new bubble. Special bubbles are rarer than normal bubbles.

```
roll = random number from 0 to 1
IF roll < 0.08 THEN GOLDEN      (8%)
ELSE IF roll < 0.17 THEN BOMB   (9%)
ELSE IF roll < 0.25 THEN FREEZE (8%)
ELSE IF roll < 0.33 THEN CHAIN  (8%)
ELSE NORMAL                     (67%)
```

**Time complexity:** O(1)

### 4.7 Level Determination – updateLevelAndTheme()

The `LEVELS` array is scanned from the highest level to the lowest. The first level whose minimum score is less than or equal to the current score is the player's level. If this is a new level, the body theme class is changed and the spawn timer is restarted with the new interval.

```
FOR i from LEVELS.length - 1 DOWN TO 0
    IF score >= LEVELS[i].minScore THEN
        targetLevel = LEVELS[i]  and  STOP
IF targetLevel is different from currentLevel THEN
    change theme, restart spawn timer, show level-up
```

**Time complexity:** O(L), where L = 5 levels (constant)

### 4.8 Combo and Score Computation – popBubble()

If the new pop happens less than 900 ms after the previous pop, the combo is increased by one; otherwise it starts again at 1. The multiplier is the combo limited to 5, and smaller bubbles are worth more points.

```
IF (now - lastPopTime) < 900 THEN combo = combo + 1  ELSE combo = 1
multiplier = MIN(combo, 5)
basePoints = 10 + ROUND((MAX_SIZE - bubble.size) / 10)
points     = basePoints * multiplier
IF bubble is GOLDEN THEN points = points + 20
```

**Time complexity:** O(1)

### 4.9 Array-to-Screen Synchronization – render()

After every change, `render()` makes the screen match the array in three steps: (1) remove screen elements whose id is no longer in the Set of live ids, (2) create an element for every new bubble and update the size, position, and color of the existing ones, and (3) update the score, level, combo, and hearts. The bubble color is computed from how close it is to bursting, from cyan to red.

```
liveIds = Set of all bubble ids
FOR each bubble element on screen
    IF its id is not in liveIds THEN remove the element
FOR each bubble in bubbles
    IF it has no element THEN create one
    update its width, height, left, top, and color
```

**Time complexity:** O(n)

### 4.10 Summary

| Algorithm | Function | Complexity |
|-----------|----------|------------|
| Linear search | `findBubbleById()` | O(n) |
| Array traversal | `tick()` | O(n) |
| Filtering / removal | `tick()`, `popBubble()` | O(n) |
| Proximity search | `popBubble()`, `getDistance()` | O(n) |
| Recursion | `popBubble()` (Chain) | O(n) per level |
| Weighted random selection | `getRandomType()` | O(1) |
| Level determination | `updateLevelAndTheme()` | O(L) |
| Combo and score computation | `popBubble()` | O(1) |
| Array-to-screen synchronization | `render()` | O(n) |

---

## 5. Project Structure and Key Functions

### 5.1 Project Structure

```
CC104-DA_2-1-Group7-Bubble_Pop_Challenge/
|-- index.html            Page layout and game screens
|-- README.md             Project documentation
|-- css/
|   `-- style.css         Styling, level themes, bubbles, animations
|-- js/
|   `-- game.js           Game logic (data structures and algorithms)
|-- assets/
|   |-- Bubble-Popping.mp3
|   `-- WrongBubble-Sounds.mp3
`-- screenshots/          Images used in the README
```

| File | Responsibility |
|------|----------------|
| `index.html` | Holds the header and buttons, the score board (score, popped, lives, best score, level), the game area, and the start / game-over overlay. Loads Bootstrap, jQuery, style.css, and game.js. |
| `css/style.css` | Defines the color themes of the five levels, the bubble styles for each type, the heart icons, the overlay, and the animations (shake, float-up, pulse). |
| `js/game.js` | Contains all game logic. It is divided into Settings, Game state, Helpers, Core operations, Game flow, Rendering, and Events. |
| `assets/` | Sound effects played when a bubble is popped or when a wrong action happens. |

### 5.2 Key Functions

| Function | Description |
|----------|-------------|
| `randomInt(min, max)` | Returns a random whole number between min and max. Used for the starting position of bubbles. |
| `findBubbleById(id)` | Linear search that returns the bubble with the given id, or null. |
| `getDistance(b1, b2)` | Returns the distance between the centers of two bubbles. |
| `getRandomType()` | Chooses the type of a new bubble using probability ranges. |
| `playSound(sound)` | Stops and rewinds a sound, then plays it. Errors are caught so the game keeps running if the browser blocks audio. |
| `spawnBubble()` | Creates a bubble with a new id, random type, random position, and random direction, then adds it to the array. Does nothing if 10 bubbles are already on screen. |
| `tick()` | The main game loop (every 50 ms). Applies the freeze effect, grows and moves the bubbles, removes burst bubbles and subtracts lives, updates the level, redraws the screen, and ends the game when lives reach 0. |
| `popBubble(id, isChainTrigger)` | Finds and removes the bubble, plays a sound, updates combo, computes points, applies the effect of the bubble type (Bomb, Golden, Freeze, Chain), then updates the level and the screen. |
| `updateLevelAndTheme()` | Determines the level from the score. On a level change, it changes the theme class and restarts the spawn timer. |
| `startGame()` | Resets all game state, hides the overlay, spawns the first bubble, and starts the game-loop and spawn timers. |
| `endGame()` | Stops the timers, clears the screen, saves the best score if it was beaten, and shows the Game Over overlay. |
| `resetGame()` | Stops the game, clears the state, and shows the start screen again. |
| `render()` | Synchronizes the screen with the bubbles array and refreshes the score board and hearts. |
| `renderHearts()` | Draws the remaining and lost lives as heart icons. |
| `floatText(x, y, text, type)` | Shows a floating text effect (for example +17, BOOM!, FREEZE!) that disappears after 0.7 seconds. |
| `clearArea()` | Removes all bubble elements and floating texts from the game area. |

---

## 6. Launch Instructions

### 6.1 Requirements

* A modern web browser: Google Chrome, Microsoft Edge, or Mozilla Firefox.
* An internet connection when opening the game, because jQuery and Bootstrap are loaded from a CDN.
* No server, game engine, or installation is needed. The game runs locally.

### 6.2 Steps

1. Get the project from the public GitHub repository: clone it, or click **Code → Download ZIP**.

   ```bash
   git clone https://github.com/joshuanaputo-beep/CC104-DA_2-1-Group7-Bubble_Pop_Challenge.git
   ```

2. If you downloaded a ZIP file, right-click it and choose Extract All. Keep the folders (css, js, assets) inside the project folder exactly as shown in Section 5.1.
3. Open the project folder and double-click **index.html** (or right-click it and choose Open with → your browser).
4. The start screen appears. Click **START GAME** and begin popping bubbles.

**Optional:** in Visual Studio Code, you can also right-click `index.html` and choose "Open with Live Server" if the extension is installed.

### 6.3 Troubleshooting

| Problem | Solution |
|---------|----------|
| The game does not start or no bubbles appear | Check the internet connection. jQuery is loaded online; without it the game script cannot run. |
| The page has no styling | Make sure the folder is named css and contains style.css, and that index.html was not moved out of the project folder. |
| There is no sound | Make sure the assets folder contains Bubble-Popping.mp3 and WrongBubble-Sounds.mp3. Also check that the browser tab is not muted. |
| The best score is 0 after reopening | The browser may be blocking or clearing localStorage (for example in private mode). |

---

## 7. Testing and Development Challenges

### 7.1 Test Scenarios

The following scenarios were used to check that the game works as designed.

| No. | Test Scenario | Expected Result |
|-----|---------------|-----------------|
| 1 | Open index.html | The start screen shows the title, the special bubble guide, and the Start button. Score is 0, lives are 3, level is 1. |
| 2 | Click START GAME | The overlay closes, the first bubble appears, and new bubbles keep spawning. |
| 3 | Pop a normal bubble | The bubble disappears, a pop sound plays, floating points appear, and Score and Popped increase. |
| 4 | Pop several bubbles within 0.9 seconds | The combo multiplier increases up to x5 and the points are multiplied. |
| 5 | Let a normal bubble reach 90 px | The bubble bursts, 1 heart is lost, the combo resets, the wrong sound plays, and the game area shakes. |
| 6 | Pop a Golden bubble | 1 life is restored (never above 3) and 20 bonus points are added. |
| 7 | Pop a Bomb bubble | 1 life is lost and the combo resets. If a Bomb bursts on its own, no life is lost. |
| 8 | Pop a Freeze bubble | Bubbles grow 70% slower for 4 seconds and the game area shows a blue glow. |
| 9 | Pop a Chain bubble | All bubbles within 140 px are also popped. |
| 10 | Reach 150, 400, 800, and 1300 points | The level increases through Level 5, the color theme changes, and bubbles grow and spawn faster. |
| 11 | Lose all lives | The Game Over screen shows the level reached, bubbles popped, and score, with a Play Again button. |
| 12 | Refresh the page after a game | The Best Score is still shown. |
| 13 | Click Reset during a game | The board is cleared and the start screen is shown again. |
| 14 | Wait for many bubbles to spawn | There are never more than 10 bubbles on screen. |

### 7.2 Development Challenges and Solutions

| Challenge | How It Was Addressed |
|-----------|----------------------|
| Keeping the data and the screen consistent | The game is drawn only from the bubbles array. `render()` compares the array with the screen elements using a Set and adds, updates, or removes elements. |
| Chain reactions that could repeat forever | A bubble is removed from the array before its neighbors are searched, so it can never be popped twice. The `isChainTrigger` flag also stops chain pops from inflating the combo. |
| Sounds not playing or overlapping | `playSound()` pauses and rewinds the sound before playing it and catches errors, so a blocked sound does not stop the game. |
| Balancing the difficulty | All difficulty values are kept in the `LEVELS` array (growth speed and spawn interval), so they can be adjusted without changing the logic. |
| Restarting without leftover data | `startGame()` and `resetGame()` reset every state variable, and the timers are stopped with `stopTimers()` so old intervals do not pile up. |
| Making clicks work on both mouse and touch | The game uses the `pointerdown` event, which works for mouse, touch, and pen. |

---

## 8. Game Screenshots

![Start screen](screenshots/start-screen.png)

*Figure 1. Start screen*

![Gameplay at Level 1](screenshots/gameplay-level-1.png)

*Figure 2. Gameplay at Level 1*

![Special bubbles (Golden, Freeze, Chain, Bomb)](screenshots/special-bubbles.png)

*Figure 3. Special bubbles (Golden, Freeze, Chain, Bomb)*

![Level up with theme change (Level 2)](screenshots/level-up-level-2.png)

*Figure 4. Level up to Level 2 with theme change*

![Level up with theme change (Level 3)](screenshots/level-up-level-3.png)

*Figure 5. Level up to Level 3 with theme change*

![Game Over screen](screenshots/game-over.png)

*Figure 6. Game Over screen*

---

## 9. Conclusion

### 9.1 Conclusion

The Bubble Pop Challenge demonstrates how data structures and algorithms can be applied in a real-time game. Our project uses arrays, searching, filtering, recursion, and rendering to manage bubbles and keep the display synchronized. Through its development, the group gained a better understanding of how data structures affect program design and behavior.
