# Boardlight

I used to set a photo of my hostel whiteboard as my lock screen. Every time I finished something, I had to take another photo. Boardlight lets me prop my phone on my desk and tick things off next to a clock.

[Try the sample list](https://itsbsiddharth.github.io/ai-whiteboard-todo/) without a key or a photo. Add a task, check it off and watch the progress bar. Changes are saved in this browser.

## Run it locally

The whole app is in [index.html](index.html). Run `python -m http.server 8000 --bind 127.0.0.1` here and open <http://localhost:8000>.

## Photo scanning

The hosted demo has no API key. The experimental scanner uses Gemini 1.5 Flash and depends on that model being available. It sends the photo to Google. Check the transcription before relying on it.

Only configure `apiKey` in a private local copy. Anyone with access to the page source can read it. Never publish that copy.
