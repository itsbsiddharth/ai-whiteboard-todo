# Whiteboard Todo

I used to take a photo of my hostel whiteboard and set it as my lock screen. Every time I crossed something off, I had to take another photo. Now I prop my phone up on the desk and tick things off there.

The whole app lives in [index.html](index.html). It sends a photo to Gemini, turns the handwriting into a checklist and saves the list in the browser. It also shows a clock and asks the browser to keep the screen awake.

## Try it locally

1. In a local copy of `index.html`, set `apiKey` to your own Gemini API key. Keep that copy private because the key is visible in the page source.
2. Run `python -m http.server 8000 --bind 127.0.0.1` and open <http://localhost:8000>.
3. Choose a photo, check the transcription and add or remove tasks as needed.

Only use photos you're comfortable sending to Gemini. Clearing site data removes the saved checklist.
