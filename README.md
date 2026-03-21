# 📋 AI Whiteboard TO Mobile lock Screen 

A 100% serverless, single-file web app that uses AI to read handwritten whiteboard to-do lists and turns your phone into an always-on digital desk dashboard.

## 🤔 Why I Built This (The Problem)
As a student living in a hostel, I spend 95% of my time at my desk in my room studying and job hunting. I use a physical whiteboard to track my daily tasks and long-term goals. I initially tried taking photos of my whiteboard to set as my lock screen so I wouldn't forget things, but the friction of constantly updating it was too high. 

I realized I didn't need a mobile app for when I'm walking around; I needed a frictionless, zero-distraction **Smart Display** for my desk. I built this tool so I can snap a photo of my whiteboard, let the AI extract my handwritten tasks into an interactive checklist, and prop my phone up. The app keeps the screen awake permanently, acting as an OLED desk clock and productivity dashboard.

## 🧠 Tech Stack
* **Frontend:** Vanilla HTML, CSS, JavaScript (Zero frameworks, lightning fast)
* **AI Vision:** Google Gemini 1.5 Flash API
* **Storage:** Browser `localStorage` (Offline persistence)
* **Architecture:** Serverless Progressive Web App (PWA). No backend, no database.

## ✨ Key Features
* **Multimodal AI Extraction:** Uses advanced prompt engineering to read messy handwriting and extract unstructured data into strict, parseable JSON.
* **Always-On Display (WakeLock API):** Prevents the phone screen from going to sleep while the app is open.
* **OLED-Optimized UI:** Uses a pure `#000000` pitch-black background so it drains almost zero battery on modern smartphone screens.
* **Live Digital Clock:** Built-in dashboard clock to keep track of time while studying.

## 🚀 How to Run It Locally
Since this is a completely serverless client-side app, you just need to add your own free Gemini API key to the code.

1. Go to [Google AI Studio](https://aistudio.google.com/apikey) and generate a free API Key.
2. Clone or download this repository.
3. Open `index.html` in any text editor (VS Code, Notepad, etc.).
4. Search for `const apiKey` (around line 144) and replace the placeholder with your actual key:
   ```javascript
   const apiKey = 'YOUR_GEMINI_API_KEY_HERE';
5. Replace YOUR_GEMINI_API_KEY_HERE with your actual API key.
6. Save the file and open index.html in any web browser!
