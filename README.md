# Munim Ji – voice-first udhaar khata in Hindi

Kirana shopkeepers record credit (udhaar) by speaking in Hindi instead of writing in a paper diary.

## Problem
Credit entries get forgotten and paper diaries get lost or torn, so shopkeepers lose money owed to them.

## What it does
- Speak an entry: "रमेश 2 किलो चीनी के 100 रुपये शुक्रवार को देगा" – name, item, amount and due date are filled in; confirm and save.
- Ask: "रमेश का कितना उधार बाकी है?" – the answer is shown and spoken in Hindi.
- Ask: "किस किस का उधार बाकी है?" – list of everyone who owes money.
- Record payments: "रमेश ने 50 रुपये जमा किए".
- Works without login. Data is stored in the browser (localStorage).

## Run with Docker (one command)
```
docker build -t munim-ji . && docker run -p 8080:80 munim-ji
```
Open http://localhost:8080 in **Google Chrome** (voice recognition needs Chrome and microphone permission; `localhost` is allowed).

## Run without Docker
Open `index.html` in Chrome, or run `python3 -m http.server 8080`.

## Built with
Plain HTML/CSS/JavaScript, browser Web Speech API (hi-IN) for speech recognition and speech output.

## Limitations / next steps
Cloud backup, WhatsApp reminders, multiple shops, better Hindi number-word understanding.
