# 📮 ZIP Code Finder

A small web app that takes a US ZIP code and shows the city, state, country and coordinates for that place. You type a ZIP code, press **Search**, and the result appears on the page.

A practice project built to learn how to consume a REST API with JavaScript.

## ✨ Features

- Search a US ZIP code (for example: `90210`).
- Shows the **city**, **state** (with its abbreviation), **country**, **latitude** and **longitude**.
- Validates the input before calling the API: the field must contain exactly five digits.
- Clear error handling:
  - Empty field, letters, or the wrong number of digits.
  - ZIP code that does not exist (the API answers with `404`).
  - Network or server problems.
- Technical details of unexpected errors are logged to the browser console with `console.error`.

## 🛠️ Technologies

- HTML5
- CSS3 (custom properties)
- JavaScript (`fetch`, `async/await`, `try/catch`, regular expressions, `.map()`)
- [Zippopotam.us](https://docs.zippopotam.us/): a free API for ZIP and postal codes, no API key required.

## 📁 Project structure

```
├── index.html
├── style.css
└── script.js
```

## 🚀 How to run

1. Download or clone this repository.
2. Open the folder in your editor (for example, VS Code).
3. Open `index.html` in your browser (you can use an extension such as *Live Server* or *Live Preview*).
4. You need an internet connection, because the app requests data from the Zippopotam.us API.

## 🔎 How it works

1. The user types a ZIP code and clicks **Search**.
2. A regular expression checks that the value has exactly five digits. If not, a helpful message is shown and the request is not sent.
3. The app sends a `GET` request to `https://api.zippopotam.us/us/{zip-code}`.
4. If the response is not `ok` (for example, a `404` for an unknown ZIP code), an error is thrown and handled in the `catch` block.
5. If everything is fine, the JSON response is read and the data is rendered on the page.

## 📚 What I learned

- Consuming a REST API with `fetch` and `async/await`.
- Reading API documentation and testing a request in the browser before coding.
- Understanding HTTP status code ranges (`2xx`, `4xx`, `5xx`) and using `response.ok`.
- Handling predictable errors with `if` and unexpected errors with `try/catch`.
- Validating user input with a regular expression.
- Reading object keys that contain spaces with bracket notation (`object['place name']`).
- Rendering lists of data with `.map()`.
- Writing a README in English.

## 📄 Credits

Location data provided by [Zippopotam.us](https://zippopotam.us/).
