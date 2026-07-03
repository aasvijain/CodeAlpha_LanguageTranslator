# Language Translator Web App

A clean, minimalist, and responsive single-page web application that translates text between dozens of languages in real-time using the MyMemory Translation API. 

## 🚀 Features

* **Wide Language Support:** Translate between over 40 languages, including English, Spanish, Hindi, French, Japanese, Arabic, and many regional languages.
* **Instant Translation:** Fetches real-time translations seamlessly via the free MyMemory API.
* **One-Click Copy:** Easily copy the translation results directly to your clipboard.
* **Responsive UI:** Clean, modern interface designed to look great on desktop devices.

## 🛠️ Built With

* **HTML5:** Structuring the container, dropdown layouts, and interactive areas.
* **CSS3:** Custom styling featuring a clean card layout with soft shadows and flexible centering.
* **Vanilla JavaScript:** Fast asynchronous data fetching (`Fetch API`) and native clipboard operations.
* **API:** [MyMemory Translation API](https://mymemory.translated.net/) (Free tier).

## 📋 How to Use

1. **Clone or Download:** Copy the source code into an `index.html` file on your machine.
2. **Open the File:** Double-click the `index.html` file to open it instantly in any modern web browser.
3. **Translate Text:**
   * Type or paste your text into the text area.
   * Select the **Source Language** and the **Target Language** from the dropdown menus.
   * Click the **Translate** button to display the results.
4. **Copy Results:** Click the **Copy Result** button to save the translated text to your clipboard.

## 🖥️ Preview of the Interface

The app is built into a centralized card format:
* **Input Field:** A dedicated space for original text.
* **Selectors:** Dropdowns packed with ISO language codes for exact matching.
* **Action Buttons:** Clear triggers for fetching and duplicating output text.

## ⚠️ Notes & Disclaimer
* This application requires an active internet connection to communicate with the Translation API.
* For heavy enterprise production usage, consider generating an API key or setting up email authentication parameters within the API query string to increase daily request limit constraints.
