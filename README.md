# Whisperleaf

Dictation for Mac. Hold Fn, speak, and your words are typed into the app you're using. Transcription happens on your Mac, so your audio never leaves it.

**[Download for Mac](https://github.com/ukengineerx/Whisperleaf/releases/latest)**

Needs a Mac with Apple silicon and macOS 14 or later. Understands English, Hindi, Russian and Ukrainian. Choose the language in Settings.

## Install

1. Open the downloaded `.dmg` and drag Whisperleaf to Applications.
2. Open Whisperleaf. macOS will block it, because the app is not notarized by Apple. Dismiss the warning.
3. Go to System Settings › Privacy & Security and click **Open Anyway**.
4. Follow the setup checklist in the app to allow the microphone and Accessibility.

After an update, macOS may ask you to allow these again. If Accessibility is on but not working, remove Whisperleaf from the list and add it again.

## Use

- **Hold Fn** to talk, and let go to finish.
- **Double-tap Fn** to talk hands-free, and tap once to finish.
- **Esc** cancels.

## Modes

Every dictation starts in Clean. Press **Tab** while speaking to switch:

- **Clean** drops filler words, fixes punctuation and applies corrections you make as you speak.
- **Chat** makes it a short, casual message.
- **Prompt** sorts it into Goal, Context and Constraints for an AI assistant.

Modes need your own [Groq](https://groq.com) API key, added in Settings. With a key, the transcribed text is sent to Groq, but never the audio. Without one, nothing is sent and you get the plain transcript.

Speech recognition by [TinyASR](https://github.com/dkaraush/tinyasr) (Apache 2.0) and [Silero VAD](https://github.com/snakers4/silero-vad) (MIT). Mode icons are [Solar](https://www.figma.com/community/file/1166831539721848736) by 480 Design ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Full licences are inside the app.
