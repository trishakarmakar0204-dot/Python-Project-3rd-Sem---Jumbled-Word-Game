# 🎮 Jumbled Word Game – Python Lab Mini Project
> **🐍 Language:** Python 3 &nbsp;|&nbsp; **✅ Status:** Completed &nbsp;|&nbsp; **🎓 Semester:** 3rd Sem &nbsp;|&nbsp; **🏛️ Institution:** BCREC, Durgapur  &nbsp;|&nbsp; **[View detailed Wiki page](https://github.com/trishakarmakar0204-dot/Python-Project-3rd-Sem---Jumbled-Word-Game/wiki)**

We have created a simple two-player **Jumbled Word Game** developed using only Python as part of our 3rd Semester mini project. Players take turns guessing the correct word from a randomly shuffled arrangement of letters. Each correct answer earns **1 point**, and the wrong answer cost no points and the player with the highest score wins!

### ❓Problem Statement

Create a jumbled word game. The player should guess the original word. It should be a two players game with provision to calculate the score of each player. Game should be stopped only if one of the players quit the game and not for the wrong answer. At the end of the game, the player with the higher score will be the winner.

### ✨ Features
- Two-player gameplay with custom player names.
- Randomly generated jumbled words(Without repetition).
- +1 point for every correct guess.
- Live scoreboard after each turn.
- Maximum of 5 rounds(each).
- Option to quit the game at any time.
- Automatic winner or tie announcement.

### 🧩 Algorithm
S1: Start.

S2: Import the random module.

S3: Enter the names of the two players.

S4: Ask the user to enter the number of rounds (1–5).

S5: Validate the number of rounds.

S6: Display the game rules.

S7: Store the correct words and their corresponding jumbled versions in two lists.

S8: Randomly select the word order without repetition.

S9: Display the jumbled word to the current player.

S10: Accept the player's guess.

S11: If the player enters QUIT, terminate the game.

S12: Compare the guess with the correct word.

S13: If the answer is correct, award one point.

S14: If the answer is incorrect, award no points and display the correct answer.

S15: Switch the turn to the other player.

S16: Display the updated scoreboard.

S17: Repeat until the selected number of rounds is completed.

S18: Display the final scores.

S19: Compare the scores and announce the winner or tie.

S20: End.

---

## 🚀 Logic Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Enter player names]
    B --> C[Enter number of rounds]
    C --> D{Rounds between 1 and 5?}
    D -- No --> C
    D -- Yes --> E[Display rules]
    E --> F[Randomly select a word]
    F --> G[Display jumbled word]
    G --> H[Accept player's guess]
    H --> I{QUIT entered?}
    I -- Yes --> M[Display final scores]
    I -- No --> J{Guess correct?}
    J -- Yes --> K[Award 1 point]
    J -- No --> L[Award 0 points]
    K --> N[Switch player and update scoreboard]
    L --> N
    N --> O{All turns completed?}
    O -- No --> F
    O -- Yes --> M
    M --> P[Declare winner or tie]
    P --> Q([End])
```

---

### 🛠️ Technologies Used
- **Language:** Python 3
- **Module:** Random

## 📸 Sample Output

### Sample Output 1 – Normal Game Execution

![Sample Output 1](SAMPLE%20OUTPUT%201.png)

### Sample Output 2 – Quitting the Game

![Sample Output 2 - Quit](SAMPLE%20OUTPUT%202%28QUIT%29.png)
### 👥 Project Contributors
## Individual Contribution of Team Members

**Institution:** Dr. B. C. Roy Engineering College, Durgapur

| Sl. No. | Student Name | University Roll No. | Individual Contribution |
|---|---|---|---|
| 1 | Trisha Karmakar | 120016254053 | Main program development, coding and implementation of game logic. | 
| 2 | Rittik Banerjee | 2507175 |  GitHub repository management and file organisation. |
| 3 | Sourav Dey | 2507177 | Coding, debugging and implementation of game functionalities. |
| 4 | Nishant Kumar | 2507178 | Project report preparation and documentation. |
| 5 | Lucky Raj | 2507179 | Testing, validation and preparation of sample output screenshots. |
| 6 | Atul Kumar Sinha | 2507180 | Project report preparation, algorithm and flowchart. |
| 7 | Arijeet Ghosh | 2507201 | GitHub updates, README.md management and acknowledgement. |

All team members participated in the project development process and are expected to understand the complete implementation.

## ✅Testing and Validation

The project was tested using the following test cases to verify its functionality and ensure proper execution.

| Sl. No. | Test Case / Input | Expected Output | Status |
|---|---|---|---|
| 1 | Enter a correct word | Display success message and award 1 point. | Tested |
| 2 | Enter an incorrect word | Display wrong guess message and correct answer. No points awarded. | Tested |
| 3 | Enter QUIT | Terminate the game and display final scores. | Tested |
| 4 | Enter 6 or a negative number as rounds | Display an invalid input message and request another number. | Tested |
| 5 | Complete all selected rounds | Display final scores and announce winner or tie. | Tested |


## 📈Limitations and Future Scope

## ⚠️Limitations

The game currently supports only two players.

The word collection is predefined.

The game uses a text-based interface.

Each player gets one guess per turn.

The program does not save scores permanently.

## 🚀Future Scope

Introduce a graphical user interface (GUI).

Add more words and different difficulty levels.

Introduce additional players.

Add a timer for each turn.

Implement a high-score system.

Store previous game results in a file.

## 💻 Code Compiler

**[CLICK HERE FOR PLAY THE GAME WITH COLAB](https://colab.research.google.com/github/trishakarmakar0204-dot/Python-Project-3rd-Sem---Jumbled-Word-Game/blob/main/Jumbled_Word_Game.ipynb)**


## 🙏 Acknowledgement

We express our sincere gratitude to our Lab Instructor, **Mr. Kingsuk Majumdar**, for providing us with the opportunity to develop this Python Mini Project.

This project helped us understand fundamental Python programming concepts and apply them in developing an interactive game.

We also thank all our team members for their active participation, valuable contributions, and cooperation throughout the development of this project.

### 📌 Project Details

- **Project:** Jumbled Word Game
- **Subject:** Python Laboratory Mini Project
- **Semester:** 3rd Semester
- **Institution:** Dr. B. C. Roy Engineering College, Durgapur
