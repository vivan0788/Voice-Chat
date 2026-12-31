# VivanX Voice Chat

A lightweight, real-time Text-to-Speech (TTS) web application that speaks what you type as you type it. Built with pure HTML, CSS, and JavaScript using the browser's built-in **Web Speech API**, so it requires no backend server, API keys, or external libraries.

## Live Demo

- **Deployed URL:** `https://voice-chat-mu-pearl.vercel.app/` 

## Features

- **Two Speaking Modes:**
  - **Word by Word:** Speaks the last typed word immediately when you press `Space` or `Enter`.
  - **Sentence by Sentence:** Waits until you end a sentence with a **full stop (`.`)**, then speaks the entire sentence at once.
- **Voice Selection:** Choose between **Female** and **Male** voices (automatically maps to available device voices with pitch adjustment as a fallback).
- **Speed Control:** Adjust playback speed from `0.5x` to `2x`.
- **Responsive Design:** Dark-themed UI that works smoothly on both mobile and desktop browsers.
- **Client-Side Privacy:** All text processing and speech synthesis happen locally inside the browser—no typed data is sent to any external server.

## How to Run Locally

1. Clone or download this repository.
2. Open `index.html` in any modern web browser (Chrome, Edge, Safari, or Firefox).
3. Select your preferred **Mode** and **Voice**, then start typing!


## Technologies Used

- **HTML5**
- **CSS3**
- **JavaScript (ES6)**
- **Web Speech API (`window.speechSynthesis`)**

## Notes

- Available male/female voices depend on the user's operating system and browser (e.g., Chrome, Edge, Android, iOS).
- Using the `input` event ensures reliable detection across both mobile touch keyboards and physical desktop keyboards.
