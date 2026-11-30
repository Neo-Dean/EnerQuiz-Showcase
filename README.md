# ⚡ EnerQuiz — SDG 7 Energy Quiz

## About the Project

**EnerQuiz** is an interactive Java desktop application that teaches players about clean and sustainable energy, in support of **UN Sustainable Development Goal 7: Affordable and Clean Energy**.

Players first work through a short learning module, then test their knowledge in a 20-question quiz. Their scores are saved to a leaderboard, and they unlock achievement badges based on how well they perform.

The window is sized to match a smartphone screen, giving the app a mobile-style look.

This project was built by **Group G17** for **TMF2954 Java Programming** at Universiti Malaysia Sarawak (UNIMAS).

---

## Key Features

📖 **Learning module** with 10 illustrated pages on clean energy, navigated with Back, Next, and Menu buttons  
❓ **20-question quiz** mixing multiple-choice and true/false questions  
✅ **Instant feedback** after each answer, with a progress bar and live points counter  
🏅 **Achievement badges** awarded from the player's final percentage  
🏆 **Leaderboard** that stores high scores between sessions  
💾 **Score saving** to a file, with custom exception handling so file errors do not crash the app  
🛡️ **Input validation** that asks for a name before the quiz can start  
🎨 **Custom Swing interface** with gradient backgrounds, colored buttons, and smooth panel switching  

---

## Application Walkthrough

| Main Menu | Name Validation | Quiz Question |
|:---:|:---:|:---:|
| <img src="assets/main-menu.png" width="220"> | <img src="assets/name-validation.png" width="220"> | <img src="assets/quiz-question.png" width="220"> |

| Correct Answer | Wrong Answer | Quiz Complete |
|:---:|:---:|:---:|
| <img src="assets/correct-answer.png" width="220"> | <img src="assets/wrong-answer.png" width="220"> | <img src="assets/quiz-complete.png" width="220"> |

| Leaderboard | Learning Module |
|:---:|:---:|
| <img src="assets/leaderboard.png" width="220"> | <img src="assets/learning-module.png" width="220"> |

---

## How It Works

1. **Initialization:** `EnerQuizApp` is the main hub. It uses a Swing `JFrame` with `CardLayout` to switch between the menu, learning, quiz, and leaderboard panels.
2. **Learning phase:** `CleanEnergyModule` manages the educational content and uses the `Navigable` interface to move through the pages.
3. **Quiz execution:** the app loops through an `ArrayList` of `Question` objects. Thanks to runtime polymorphism, multiple-choice and true/false questions are displayed and checked through the same interface.
4. **Gamification and data:** the final score goes to `AchievementSystem`, which gives rubric-based feedback and badges. `EnergyAdvocate` then saves the score to `scores.txt`, and a custom `DataSaveException` handles any file errors.

---

## System Design

### UML Class Diagram

![UML Class Diagram](assets/uml-diagram.jpg)

### Class and Interface Distribution

| Module | Interface | Classes | Responsibility |
|--------|-----------|---------|----------------|
| **Learning and Navigation** | `Navigable` | `CleanEnergyModule` | Delivers the SDG 7 learning content and handles page-by-page navigation |
| **Quiz Engine and Logic** | `Assessable` | `Question` (abstract), `PowerMCQ`, `EfficiencyTrueFalse` | Core quiz logic using inheritance, runtime polymorphism, and method overloading |
| **Gamification** | `Gamifiable` | `AchievementSystem` | Evaluates the final percentage against the grading rubric and awards badges |
| **Data and System Integration** | `UserManagement` | `User` (abstract), `EnergyAdvocate`, `DataSaveException`, `EnerQuizApp` | File persistence, custom exceptions, leaderboard, and the main Swing GUI |

---

## OOP Concepts Demonstrated

| Concept | Where it is used |
|---------|------------------|
| **Abstraction** | Abstract classes `User` and `Question` |
| **Inheritance** | `EnergyAdvocate` extends `User`. `PowerMCQ` and `EfficiencyTrueFalse` extend `Question`. `DataSaveException` extends `Exception` |
| **Interfaces** | `Navigable`, `Assessable`, `Gamifiable`, `UserManagement` |
| **Polymorphism** | Questions are stored in one list and evaluated at runtime according to their actual type |
| **Method overloading** | `checkAnswer` in `EfficiencyTrueFalse` accepts either a `String` or a `boolean` |
| **Encapsulation** | Protected and private fields with public getters and methods |
| **Composition** | `EnerQuizApp` is composed of the learning module, achievement system, active user, and question list |
| **Exception handling** | Custom `DataSaveException` for file errors |
| **File I/O** | Scores are read from and written to `scores.txt` to power the leaderboard |

---

## Tech Stack

| Purpose | Technology |
|---------|-----------|
| Language | Java |
| GUI | Java Swing (`JFrame`, `JPanel`, `CardLayout`) |
| Content formatting | HTML-formatted text inside Swing components |
| Data storage | Plain text file (`scores.txt`) |
| Design | UML class diagram |

---

## Team: Group G17

| Name | Module | Contribution |
|------|--------|--------------|
| Clare Cassandra Rueben | Learning and Navigation | `CleanEnergyModule` and the `Navigable` interface |
| Syajaratul Diana Binti A. Razak | Quiz Engine and Logic | `Question`, `PowerMCQ`, `EfficiencyTrueFalse`, and the `Assessable` interface |
| Muhammad Izzan Danish Bin Mohd Taufik | Gamification | `AchievementSystem` and the `Gamifiable` interface |
| Ivan Isaac Lupang | Data and System Integration | `User`, `EnergyAdvocate`, `DataSaveException`, `EnerQuizApp`, and file I/O |

**Course:** TMF2954 Java Programming, Faculty of Computer Science and Information Technology, UNIMAS

---

## Acknowledgments

- **Mdm Nur Azima Alya Narawi**, course lecturer, for guidance throughout TMF2954

---

## Repository Structure

```
EnerQuiz-Showcase/
├── README.md
├── LICENSE
└── assets/
    ├── banner.png
    ├── uml-diagram.png
    ├── main-menu.png
    ├── name-validation.png
    ├── quiz-question.png
    ├── correct-answer.png
    ├── wrong-answer.png
    ├── quiz-complete.png
    ├── leaderboard.png
    └── learning-module.png
```

---

## Repository Privacy Notice

This public showcase intentionally **does not include** the application source code. It is provided to document the design, features, and team contributions of the project.

---

### Connect With Me
LinkedIn: GitHub: [@Neo-Dean](https://github.com/Neo-Dean)     
LinkedIn: [Syajaratul Diana Bt A.Razak](https://my.linkedin.com/in/syajaratul-diana-bt-a-razak-019145261)    
Email: syajaratuldianarazak@gmail.com

---

## License

Copyright © 2026 Group G17. All rights reserved.

This repository is provided for **portfolio, documentation, demonstration, and academic reference purposes only**.
