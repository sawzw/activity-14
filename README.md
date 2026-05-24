# Activity 14 — Sound Studio

> **🛠️ Stack for this lesson** — Expo SDK 54 / React Native 0.79 + `expo-av` · runs in Expo Go on a real phone.
> 📥 Template: [/learn/m1/template/activity-14-sound-studio](/learn/m1/template/activity-14-sound-studio)

A voice memo app that records, plays back, and lists past recordings with timestamps. Recording, permission requests, audio mode setup, file URIs, and the playback button are all wired up. Right now the duration timer is dead — it shows `00:00` while you record and `00:00` on every saved item. You'll wire `setInterval` / `clearInterval` and a real MM:SS formatter to make it tell the truth.

**Time:** ~60 minutes · **Concept:** Concept 14 — Audio Recording and Playback

---

## What You'll Build

| # | TODO | File |
|---|------|------|
| 1 | When recording starts, run a `setInterval` that bumps `duration` by 1 every second. Persist the interval id (a `useRef` is the cleanest fit). | `App.js` |
| 2 | When recording stops, `clearInterval` the id from TODO #1. | `App.js` |
| 3 | Implement `formatDuration(seconds)` to return `MM:SS` with leading zeros (e.g. `5 → "00:05"`, `65 → "01:05"`). | `App.js` |

The recording itself, the permission request, the `Audio.setAudioModeAsync` call, and `playSound` are already in place — don't change them.

## Run It

```bash
npm install --legacy-peer-deps
npx expo start
```

Scan the QR code with **Expo Go** on a phone that's on the same Wi-Fi as your computer. A real microphone is required; simulators won't capture audio cleanly.

## Verify

Your activity is done when, on a real device:

- [ ] Tapping "Start Recording" triggers the system mic permission prompt the first time.
- [ ] While recording, the duration ticks up every second (00:01, 00:02, …).
- [ ] Tapping "Stop Recording" freezes the timer at the final value.
- [ ] Each saved recording in the list shows its real duration in MM:SS, not `00:00`.
- [ ] Recording 65 seconds shows as `01:05`, not `01:5` or `0:65`.
- [ ] Tapping ▶ Play on a saved recording plays it back through the speaker.

## Stretch

Pick one and write what you tried in your reflection:
- Add a Pause / Resume control using `recording.pauseAsync()` and `recording.startAsync()`; pause the timer too.
- Show a live audio meter while recording using `recording.setOnRecordingStatusUpdate` (a simple animated bar is enough).
- Add a Delete button on each saved recording that drops it from the list.

## 🪞 Reflect on Your Work

Answer in 2-3 sentences each, in this README under your TODO commits. Your tutor reads these as part of grading.

1. **What did you learn that you didn't know before?** Name the most surprising thing — a bug you hit, a syntax quirk, a way the simulator and real device differ.
2. **How did you collaborate with AI?** If you used Claude / ChatGPT / Cursor / Copilot, what part of the work did *you* contribute — the prompt, the verification, the design decision, the bug-fix? If you didn't use AI, what was the hardest thing to figure out alone?
3. **How do you know your code works?** Describe one specific thing you did to confirm — a test you ran, a screenshot you took, a behavior you watched on the device.

> AI is a great collaborator. Owning your thinking, verifying the output, and explaining your design choices is what *learning* looks like in this course.

## Submit

When the Verify checklist is green, head to **[/learn/m1/certification](/learn/m1/certification)** and submit your activity link. Include a screenshot showing the timer mid-recording and a saved recording with its formatted duration.

<!-- claude-template-fix: readme-v3 -->
