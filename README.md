# 🧠 Mastermind — Word Guessing Game

<p align="center">
  <strong>A C++ console game powered by finite-state automata and word-search algorithms.</strong>
</p>

<p align="center">
  ![Language](https://img.shields.io/badge/Language-C%2B%2B-blue?style=for-the-badge&logo=cplusplus&logoColor=white)
  ![Project](https://img.shields.io/badge/Project-Game_Development-purple?style=for-the-badge)
  ![Paradigm](https://img.shields.io/badge/Concepts-Algorithms-orange?style=for-the-badge)
</p>

---

## 🎮 Overview

Mastermind is a word-guessing game developed in **C++**, combining interactive gameplay with algorithmic problem-solving.

The project uses a **finite-state automaton** to represent a dictionary of words, validate guesses, generate random words, and explore possible word completions.

Players can challenge themselves in different game modes, test their vocabulary, and interact with a dictionary-driven game engine.

## ⚡ Game Modes

| Mode | Description |
|---|---|
| 📖 **Lexicon** | Load a dictionary from a text file to initialize the word automaton. |
| 🤖 **Auto Mode** | The game generates a random word, and the player must guess it. |
| ⚔️ **Versus Mode** | One player enters a secret word while another attempts to discover it. |

## 🧩 How It Works

The core of the project is a state-based automaton representing the loaded dictionary.

**1. Dictionary Construction**

Words are read from text files and inserted into a tree-like structure of states. Each transition represents a character, allowing words to share common prefixes.

**2. Word Generation**

The Auto Mode traverses the automaton and randomly selects transitions to generate a word from the loaded lexicon.

**3. Word Suggestions**

The suggestion engine explores possible continuations using a queue-based traversal, searching for valid words that extend a given prefix.

**4. Guess Validation**

The game compares the secret word against the player's guess and reports the number of incorrect letters.

## 🏗️ Project Structure

```text
Mastermind_Game/
│
├── main.cpp              # Main application and game loop
│
├── Automate.h            # Automaton class definition
├── Automate.cpp          # Dictionary, generation and validation logic
│
├── Etat.h                # State class definition
├── Etat.cpp              # State transitions and management
│
├── Lexique_1.txt         # Dictionary data
├── Lexique_2.txt
├── Lexique_3.txt
│
└── rapport_mastermind.pdf # Project documentation
```

## 🛠️ Technical Concepts

- **C++** — Object-oriented programming and application logic.
- **Finite-State Automata** — Representing dictionaries and character transitions.
- **Breadth-First Search (BFS)** — Exploring possible word completions using a queue.
- **Tree Structures** — Organizing words through shared prefixes.
- **File I/O** — Loading dictionaries from external text files.
- **Randomization** — Generating words through randomized state transitions.
- **String Processing** — Comparing and validating player guesses.

## 🚀 Getting Started

### Requirements

- A C++ compiler.
- The project source files.
- Dictionary files (`Lexique_1.txt`, `Lexique_2.txt`, `Lexique_3.txt`).

### Running the Game

1. Compile the project source files using a compatible C++ development environment.
2. Ensure the lexicon text files are accessible from the working directory.
3. Run the executable.
4. Select a game mode from the main menu.
5. Start guessing!

### Example Menu

```text
Choisissez entre l'option 1, 2, 3 et 4:

(1) Lire un lexique.
(2) Mode Auto.
(3) Mode Versus.
(4) EXIT.

Choix :
```

## 📚 Project Documentation

For a more detailed explanation of the implementation and design, see:

[📄 Mastermind Project Report](rapport_mastermind.pdf)

---

<p align="center">
  Developed with ❤️ in C++
</p>

<p align="center">
  <strong>Jean-Paul Khoueiry</strong>
</p>
