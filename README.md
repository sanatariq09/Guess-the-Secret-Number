# 🎯 Guess the Secret Number

A simple **Number Guessing Game** built with **JavaScript** and **Node.js**. The player has **5 attempts** to guess the secret number. The game provides helpful hints like **Too Low**, **Too High**, **You're Close**, and **You're Very Close**.

---

## 📌 Features

- 🔢 Secret number is **25**
- 🎮 Maximum **5 attempts**
- 📉 Displays **Too Low!** if the guess is smaller
- 📈 Displays **Too High!** if the guess is greater
- 🔥 Displays **You're Very Close!** when the guess is only 1 number away
- 😊 Displays **You're Close! Keep Trying.** when the guess is within 3 numbers
- 🎉 Congratulates the player when the correct number is guessed
- ❌ Shows **Game Over** after 5 incorrect attempts

---

## 🛠 Technologies Used

- JavaScript
- Node.js
- Readline Module

---

## 📂 Project Structure

```
Guess the Secret Number/
│── secretProgram.js
│── README.md
└── screenshots/
    ├── screenshot1.png
    └── screenshot2.png
```

---

## 🚀 How to Run

1. Open the project in VS Code.
2. Open the terminal.
3. Run the following command:

```bash
node secretProgram.js
```

---

## 🖥 Screenshot 1

### Game Start

![Game Start](screenshots/screenshot1.png)

---

## 🖥 Screenshot 2

### Correct Guess

![Correct Guess](screenshots/screenshot2.png)

---

## 💻 Example Output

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
- Recursion
- Conditional Logic
- Node.js Readline Module

---

## 👩‍💻 Author

**Sana Tariq**

---

## ⭐ Future Improvements

- Generate a random secret number
- Add difficulty levels (Easy, Medium, Hard)
- Keep track of high scores
- Allow the player to play again without restarting the program
