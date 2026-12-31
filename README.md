<img alt="Roz, a coral robot face wearing glasses. Someone asks: Hey Roz, what flower is this? Roz answers: A hydrangea. Give it plenty of water tonight." src="docs/hero.png">

# Roz

**A personal, Turkish-speaking voice assistant for iPhone and Ray-Ban Meta glasses, with Claude as its brain. I say "Hey Roz" and talk; it answers in my ear, looks at what I am looking at, and tells me when my coding projects need me.**

> The source code is private because this is my own daily assistant. This repository documents what it does and how it is built. It contains no keys, addresses or personal data.

## What it does

<img alt="Four screens of the app: a question about a flower, live mode with a camera notice, a job waiting for approval, and the prompter." src="docs/screens.png">

<sub>Real app screens with sample content. The interface is in Turkish.</sub>

- **Talks.** Answers in up to three short sentences and searches the web when it needs to. After a reply it keeps listening for a few seconds, so a follow-up needs no wake phrase.
- **Works in the background.** "Hey Roz" also wakes it while the phone is locked.
- **Sees.** "Look at this" takes one frame from the glasses. Live mode comments as the scene changes, for up to five minutes.
- **Translates.** Speaks the English version of a Turkish sentence, slower on request, through the phone speaker if someone else should hear it.
- **Prompts.** Whispers a speech in short pieces and follows my words, so the next piece starts before I run out.
- **Remembers.** Keeps the notes I ask it to keep, and can search our past conversations.
- **Follows my projects.** Says which Claude Code sessions on my Mac are working, waiting or done, passes on what I say, and starts jobs after I approve them out loud.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img alt="Architecture of Roz. Voice loop: glasses microphone, speech to text, Hey Roz gate, Claude, voice. Claude can use the glasses camera, web search, memory, past chats and the Mac. On the Mac, a job request needs spoken approval and then runs in a separate git copy." src="docs/architecture-light.png">
</picture>

## Decisions worth a look

**Speaking before the answer is finished.** Claude's reply is streamed and cut into sentences. The first sentence is spoken while the rest is still arriving, and each next sentence is prepared while the current one plays.

**A voice that never goes silent.** Gemini text-to-speech gives Roz a natural voice. If a sentence takes longer than seven seconds or fails, the built-in iPhone voice reads it instead.

**Live mode without a video stream to the model.** The phone compares small brightness summaries of the frames. A frame goes to Claude only when the scene has changed and settled, which keeps comments relevant and cost low.

**Words must be mine.** Text Roz reads from a project could try to trick it into sending something else. Before a message is delivered or a note is saved, the app checks that most of its words came from what I actually said.

**Jobs cannot do damage.** An approved job runs in a separate git worktree. Claude Code can read and write files there, but it cannot run commands, use the internet, publish or merge. The result waits on its own branch for me.

**The Mac is not on the public internet.** The bridge listens only on the Mac itself, is reached through a private Tailscale network, needs a key, and masks strings that look like secrets before anything leaves.

## Privacy

| Data | Where it goes |
|---|---|
| Speech before "Hey Roz" | Not sent to Claude and not saved. It is turned into text by Apple Speech, on the phone when Apple supports it for the language, otherwise on Apple's servers |
| Questions and answers | To the Claude API. A written copy stays on the phone for 90 days and can be switched off or deleted |
| Memory notes | Stored on the phone and sent to Claude along with a question |
| Camera frames | To the Claude API when I ask or while live mode is on. Never written to disk by the app |
| Spoken replies | To Gemini as text, with storage turned off. Project talk stays on the iPhone voice by default |
| API keys | In the iPhone Keychain |

Roz does not identify people by face or voice, and the recording light on the glasses is never hidden.

## Stack

Swift · SwiftUI · Apple Speech · AVFoundation · Meta Wearables Device Access Toolkit · Claude API (Sonnet for answers, Haiku for translation and summaries) · Gemini text-to-speech · Python standard library · Tailscale · Claude Code

## Status

In daily use on my own phone as a prototype. Voice, vision, live mode, the prompter, memory and the project bridge have all been tried on the real device. Formal wake-word accuracy tests and meeting recording are still to come.

## My role

I set the product direction, the interaction and privacy rules, and tested every step on the real phone and glasses. The code was written together with Claude Code.

---

<sub>Personal project. Not affiliated with or endorsed by Meta, Ray-Ban, Apple, Anthropic or Google.</sub>
