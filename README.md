# 🎲 Pig Game — 2-Player Browser Dice Game

A classic, interactive two-player dice game built with **HTML5**, **CSS3**, and **Vanilla JavaScript**. This project focuses on DOM manipulation, game state management, and clean code refactoring.

## 🕹️ Game Rules & How to Play
1. **Roll Dice:** On your turn, click **🎲 Roll dice** to roll a die between `1` and `6`. Each roll adds to your **Current** round score.
2. **Beware of Rolling a `1`:** If you roll a `1`, you lose all unbanked points from your current round and your turn passes immediately to the other player.
3. **Hold Score:** Click **📥 Hold** to safely transfer your **Current** score into your **Total** score and pass the turn to your opponent.
4. **Winning the Game:** The first player to reach **100 points** wins! Click **🔄 New game** anytime to reset the board and play again.

## ✨ Key Features & Concepts Practiced
- **DOM Manipulation:** Dynamic element selection (`querySelector`, `getElementById`) and UI state updates via `classList` (`add`, `remove`, `toggle`).
- **State Management:** Using a `playing` boolean flag to lock game controls once a winner is declared.
- **DRY (Don't Repeat Yourself) Principle:** Extracting reusable `init()` and `switchPlayer()` functions to keep the codebase clean and maintainable.
- **Pure CSS Grid Dice:** Dynamically rendering all 6 dice faces using CSS Grid and JavaScript without relying on external image assets.

## 🚀 Getting Started
No build tools or dependencies are required. Simply clone the repository and open `index.html` in your browser:

```bash
git clone [https://github.com/PARSAengine/ js-pig-dice-game.git](https://github.com/PARSAengine/ js-pig-dice-game.git)
cd pig-game-js
