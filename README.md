# Margaret Care Training Simulation (Prototype)

A voice-enabled web prototype where aged-care students practice speaking with **Margaret**, a fictional 82-year-old resident with mild memory loss who is reluctant to take a shower.
**Demo Video:** https://drive.google.com/file/d/1a9r0ADs4bsZfQ3nBWJ0mUYixxyTBPK0Y/view?usp=sharing
## Features
- **Voice Input & Output:** Uses the browser's built-in Web Speech API (`SpeechRecognition` & `speechSynthesis`) with a text fallback.
- **Conversation Memory:** Sends full turn history to `gemini-3.5-flash-lite` on every turn.
- **Tone Sensitivity:** Margaret resists rushed/forceful instructions and softens when approached with patience and choices.
- **Safety Override:** Detects student distress, breaks character immediately, and directs the student to a trainer.
- **End-of-Session Feedback:** Evaluates the transcript on **Communication**, **Consent**, and **Dignity**.

## How to Run
1. Open `index.html` in **Google Chrome** or **Microsoft Edge**.
2. Paste a free **Google AI Studio API key** into the top input box (no key is hardcoded or stored).
3. Click **Click to Speak** (allow microphone access) or type a message.
4. Click **End Session & Get Feedback** when finished.

*Note: Uses only fictional data. No real student or resident information is included.*
