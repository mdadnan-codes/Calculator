# 🧮 Calculator

A simple, clean calculator built with HTML, CSS and JavaScript, with a dark gradient background and round buttons.

## 🚀 Features

- Addition, subtraction, multiplication and division
- Remainder (modulus) using `%`
- Decimal numbers and a quick `00` button
- `AC` to clear everything and `DEL` to remove the last character
- Dark theme with highlighted operators and an orange `=` button

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling and layout |
| JavaScript | Calculator logic |
| Google Fonts | Poppins font |

## 📂 Project Structure

```
Calculator/
├── index.html
├── style.css
├── script.js
└── README.md
```

## ⚙️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/mdadnan-codes/Calculator.git
   ```
2. Open the folder:
   ```bash
   cd Calculator
   ```
3. Open `index.html` in your browser, or use Live Server in VS Code.

## 🧠 What I Learned

- Selecting elements with `getElementById` and `querySelectorAll`
- Handling click events
- Working with strings to build and edit an expression
- Styling buttons with CSS

## ⚠️ Known Limitations

- `%` gives the remainder, not a percentage (`10%3` gives `1`).
- Invalid expressions such as `5+*2` show no error message.
- Only button clicks are supported for calculation, not the keyboard.
- The calculation uses `eval()`, which is fine for learning but not recommended for production apps.

## 🔮 Future Improvements

- Add error handling
- Add keyboard support
- Replace `eval()` with a custom expression parser
- Make the layout fit small screens better

## 👨‍💻 Author

**Md Adnan**
GitHub: [@mdadnan-codes](https://github.com/mdadnan-codes)
