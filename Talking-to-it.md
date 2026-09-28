# Talking to it

## Start here

| | |
|---|---|
| [Home](Home) | Start of the wiki. |
| [Installing](Installing) | Python, Claude Code, and the double-click that starts it. |
| [The page](The-page) | The five places, the box and For you, with screenshots. |
| **Talking to it** | Speak to the brain and hear it answer. |
| **Commands** | `/onboard`, `/today`, `/brief`, `/wrap` and the rest. |
| [How it works](How-it-works) | The files, the fields, and what makes something go red. |
| [The seven looks](The-seven-looks) | Same brain, seven skins. |
| [Connections](Connections) | Chats, calendar, Telegram, email, voice memos, the night shift. |
| [Privacy and boundaries](Privacy-and-boundaries) | What stays on your machine, and what Claude is never allowed to do. |
| [Troubleshooting](Troubleshooting) | When the page will not load or a workstream will not show. |

The small orb in the bar, beside ✦ Ask, is a microphone. Tap it and speak. When you pause, the brain answers out loud, then listens for a few more seconds in case you reply, so a conversation needs no more taps. Esc stops it.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/talk-button.png" width="380" alt="The Talk button in the bar: a small live orb in a ring, with its state beside it.">
</p>

In the [Orbit look](The-seven-looks) the orb in the middle of Today is the voice itself: tap it, or press Space while the page is at the top, and the conversation happens right there.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/voice-deck.png" width="900" alt="The Orbit deck after a spoken exchange: the request under the orb, and the brain's reply, Noted, with the full answer folded under it.">
</p>

## How it answers

Each thing you say goes to the cheapest level that can answer it.

1. No model at all. "Show me the kitchen" opens that page, "remind me to call the accountant" goes to your inbox, and a question your files answer directly, such as what is on tomorrow, is read out as it is.
2. A small model with no tools, Haiku by default. It reads a short pack of your notes (today's plan, the next hour, the week, who is waiting on whom) and answers in two or three spoken sentences, in the language you used. The full text stays on screen.
3. The full brain. If you ask it to do something, such as drafting a message or looking into a question, it hands your words to the box, where Claude has its tools.

Everything you say and everything it answers is kept, one file per day, in `brain/voice/`. Ask "what did you tell me yesterday?" and it reads that back.

## On Telegram

Send the bot a voice note under a minute that asks something, and the answer comes back as a message and as a voice note. A voice note that does not ask anything is filed the way it always was, and a forwarded one is never answered, since it is someone else's voice.

## Choosing the voice

Under the hood, Voice, pick a voice for each language and a pace, and press ▸ Hear it to try one.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/voice-picker.png" width="700" alt="The Voice section under the hood: a voice for English, one for French, a pace, and Hear it buttons.">
</p>

Out of the box it speaks with your Mac's own voices, and it picks the best one installed. A Premium voice from System Settings, Accessibility, Spoken Content is used as soon as it is there. For a more natural voice, install Kokoro, below.

## Setting it up

The voice needs a Mac with Apple silicon, and the Whisper that [voice memos](Connections) use. Two optional installs make it better.

Kokoro, a better voice, goes in its own environment inside the brain so it never touches anything else:

```
python3 -m venv brain/.speech/env
brain/.speech/env/bin/pip install kokoro-onnx
```

Then download `kokoro-v1.0.onnx` and `voices-v1.0.bin` from the kokoro-onnx releases on GitHub into `brain/.speech/models/`. The brain finds it on its own.

A faster Whisper for short clips: download `mlx-community/whisper-large-v3-turbo` with the Python that has mlx_whisper, then set `voice.whisper_model` in `brain/config.json` to that name. Long recordings keep the careful model.

## What stays on your machine

Hearing and speaking both run on your Mac: Whisper turns your voice into words, and Kokoro or the Mac turns the answer back into sound. The recording is deleted once it is transcribed. The words themselves go to Claude to be answered, exactly like anything you type in the box. More in [Privacy and boundaries](Privacy-and-boundaries).

---

[Home](Home) · [Installing](Installing) · [The page](The-page) · Talking to it · [Commands](Commands) · [How it works](How-it-works) · [The seven looks](The-seven-looks) · [Connections](Connections) · [Privacy and boundaries](Privacy-and-boundaries) · [Troubleshooting](Troubleshooting)

<img src="https://raw.githubusercontent.com/wiki/seedlessorange/life-brain-starter/images/art-waving.png" width="110" align="right" alt="">
