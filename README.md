# 📋 AI Whiteboard TO Mobile lock Screen 

A completely serverless, single-file web app that uses AI to read handwritten whiteboard to-do lists and turn them into an interactive digital dashboard. 

## 🤔 The Problem
I use a physical whiteboard in my room for my daily to-do list because I like the physical feeling of writing things down. The problem is: when I leave my desk or room, I can't see or update my list. 

I built this tool so I could just snap a photo of my whiteboard, and an AI would instantly extract the handwritten tasks and turn them into a digital checklist. I also designed it with an OLED-friendly pitch-black UI and an always-on display feature so it can sit on my desk as a live productivity dashboard.

## 🧠 Tech Stack
* **Frontend:** Vanilla HTML, CSS, JavaScript (Zero frameworks, super fast)
* **AI:** Google Gemini 1.5 Flash Vision API
* **Architecture:** 100% Client-side. No backend, no database. Everything runs in the browser. State is saved using `localStorage`.

## 🚀 How to Use It (Local Setup)

Because this app has no backend, you just need to add your own free Gemini API key to the file.

1. Go to [Google AI Studio](https://aistudio.google.com/apikey) and generate a free API Key.
2. Download or clone this repository.
3. Open `index.html` in any text editor (like VS Code or Notepad).
4. Scroll down to line **203** and find this variable:
   ```javascript
   const apiKey = 'YOUR_GEMINI_API_KEY_HERE';
5. Replace YOUR_GEMINI_API_KEY_HERE with your actual API key.
6. Save the file and open index.html in any web browser!
