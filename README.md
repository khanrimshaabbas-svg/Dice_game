🎲 Dice Rolling Game

An interactive, web-based Dice Rolling Game built with Python, Streamlit, and SQLite. Players can choose how many dice to roll, test their luck to beat the target score, track their session progress, and compete for a spot on the Top 10 Leaderboard!

✨ Features

Customizable Dice Count: Choose between 1 to 5 dice per roll using an interactive slider.

Dynamic Visuals: Displays custom dice images (images/dice1.png - dice6.png) if available, with a seamless automatic fallback to Unicode dice emojis (⚀ - ⚅).

Real-Time Score & Roll Tracking: Uses Streamlit's session_state to keep track of your current score and total roll count during a session.

Persistent Leaderboard: Automatically saves player names, scores, win/lose statuses, and timestamps into a local SQLite database (dice.db) to display the Top 10 Players.

Instant Game Reset: Reset your current session score and roll counter at any time with a single click.

🎮 How to Play & Game Rules

Enter Your Name: Type your name in the input box so your scores can be recorded on the leaderboard. (Note: Scores are only saved to the database if a name is entered).

Select Number of Dice: Use the slider to pick between 1 and 5 dice.

Roll the Dice: Click the 🎲 Roll Dice button.

Scoring Rules:

Win Condition: If the sum of the rolled dice is 15 or higher, you Win 🎉 and earn +10 points.

Lose Condition: If the sum of the rolled dice is less than 15, you Lose ❌ and lose -5 points.

Reset: Click 🔄 Reset Game to reset your current score and roll count back to 0.

🛠️ Tech Stack

Frontend / UI: Streamlit

Backend Logic: Python 3 (random, os, datetime)

Database: SQLite (sqlite3)

📂 Project Structure

dice-rolling-game/
│
├── app.py               # Main Streamlit application file
├── dice.db              # Auto-generated SQLite database for scores
├── README.md            # Project documentation
└── images/              # (Optional) Folder for custom dice images
    ├── dice1.png
    ├── dice2.png
    ├── dice3.png
    ├── dice4.png
    ├── dice5.png
    └── dice6.png


🚀 Installation & Setup

Follow these steps to run the project locally on your machine:

1. Prerequisites

Make sure you have Python 3.7+ installed on your system.

2. Install Dependencies

Install Streamlit using pip (all other modules like sqlite3, random, os, and datetime come built-in with Python):

pip install streamlit


3. Run the Application

Save your Python script as app.py and run the following command in your terminal:

streamlit run app.py


The game will automatically open in your default web browser at http://localhost:8501.

💡 Future Enhancements (Ideas)

Add difficulty levels (e.g., adjusting the target sum based on the number of dice selected).

Add a "Clear Leaderboard" admin option.

Display roll history for the current session.

🚀 Built with Streamlit | 🎲 Dice Game Project
