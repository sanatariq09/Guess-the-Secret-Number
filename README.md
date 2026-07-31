# 🎯 Guess the Secret Number

A simple command-line **Number Guessing Game** developed using **JavaScript** and **Node.js**. The player has five attempts to guess the secret number, and the game provides hints after each incorrect guess.

---

## ✨ Features

- 🔢 Secret number is **25**
- 🎮 Maximum **5 attempts**
- 📉 Displays **Too Low!** if the guess is smaller than the secret number.
- 📈 Displays **Too High!** if the guess is greater than the secret number.
- 🔥 Displays **You're Very Close!** if the guess is only **1 number away**.
- 😊 Displays **You're Close! Keep Trying.** if the guess is within **3 numbers**.
- 🎉 Displays a success message when the correct number is guessed.
- ❌ Ends the game after 5 unsuccessful attempts and reveals the secret number.

---

## 🛠 Technologies Used

- JavaScript (ES6)
- Node.js
- Readline Module

---

## 📂 Project Structure

```
Guess-the-Secret-Number/
│── secretProgram.js
│── README.md
└── screenshots/
    ├── screenshot1.png
    └── screenshot2.png
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js installed on your computer.

### Run the Project

1. Clone the repository:

```bash
git clone https://github.com/sanatariq09/Guess-the-Secret-Number.git
```

2. Open the project folder:

```bash
cd Guess-the-Secret-Number
```

3. Run the program:

```bash
node secretProgram.js
```

---

## 📸 Screenshots

### 🎮 Game Start

![Game Start](screenshots/screenshot1.png)

### 🎉 Correct Guess

![Correct Guess](screenshots/screenshot2.png)

---

## 💻 Sample Output

```text
Enter your guess (5 attempts left): 24
🔥 You're very close!

Enter your guess (4 attempts left): 20
📉 Too low!

Enter your guess (3 attempts left): 25
🎉 Correct! You guessed the secret number.
```

---

## 📚 Concepts Used

- Variables
- Functions
- If...Else Statements
- User Input
- Conditional Logic
- Recursion
- Node.js Readline

---

## 🔮 Future Improvements

- Generate a random secret number.
- Add Easy, Medium, and Hard difficulty levels.
- Add score tracking.
- Allow the user to play multiple rounds.
- Validate invalid inputs.

---

## 👩‍💻 Author

**Sana Tariq**

GitHub: https://github.com/sanatariq09

---

⭐ If you like this project, don't forget to star the repository!
