ULTRONX
=======

Open index.html in Chrome or Edge. No install, no build step.

AI answers with your own API key:
- Press the key button, paste your Groq API key (starts with gsk_), choose
  Llama 3.1 8B (fastest) or Llama 3.3 70B (smarter), and press Save.
- The key is saved only in this browser (localStorage) and sent only to
  api.groq.com. It is not stored in the file, so you can share the file safely.
- Anyone using this browser profile can use the saved key, so press Clear on a
  shared computer.

Voice commands use your browser's speech recognition (Chrome or Edge, needs internet).

Camera hand control (camera button next to the mic):
- Pinch and move your hand: rotate the sphere
- Swipe an open hand: spin it
- Make a fist: charge the core. Open the hand to release a shockwave
- Show two hands and move them apart or together: scale
It needs internet the first time to download the hand-tracking model (MediaPipe).
Your video stays on your device. If the camera is blocked when opening the file
directly, run "python -m http.server" in this folder and open
http://localhost:8000 instead.

Works on its own (offline):
- Gold sphere with rings and voice waveform ring
- Hand control by mouse or touch: drag to rotate, pinch or scroll to scale,
  double-tap to expand, hold to charge
- Typed commands: help, status, scan, red alert, stand down, expand,
  collapse, faster, slower, freeze, resume, time, voice on, voice off, clear
- Spoken replies (browser speech synthesis)

Needs internet:
- Voice commands, AI answers and the first load of the camera model

The fonts load from Google Fonts. Without internet the page falls back to
system fonts.
