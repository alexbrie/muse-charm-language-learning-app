# Language Learning App Template

A Duolingo-like language learning app template, for humans and AI agents.
It comes from a German learning app, but contains **no German content**:
only the UI, the lesson framework, and one small Spanish example unit
(`Saludos` - Greetings) so it runs out of the box and shows where the
content goes.

Use it to build your own Duolingo-like app for another language.

## What you get

- **CEFR structure:** A1 first, then A2, B1, B2, C1, C2 locked as coming
  next. 12 units per level, unit titles with English translations.
- **Lesson flow:** grammar rules first (if any), then a quiz over all the
  vocabulary in the lesson. If you made mistakes, the word list is shown
  after the quiz; a clean run offers advancing to the next lesson.
  No hearts limit.
- **XP:** 1 per correct answer, plus 5 for a perfect lesson. Streak and
  mistake review are tracked.
- **Flashcards:** in the menu, English-first by default (target-language-
  first option), random across all words studied so far.
- **Progress** is saved locally in the browser (`localStorage`). No
  server, no account. The app is a single static page: `index.html`.

## Build your own, for another language

All language content lives in one clearly documented `CONTENT` block at
the top of `index.html` (you can extract it to a `content.js` file if you
prefer). To make the app yours:

1. Replace the example Spanish unit in the `CONTENT` block with your own
   language's units: title, English translation, grammar rules (with
   English translations for every example), and vocabulary (word, English
   translation, example phrase).
2. Fill in the 12 unit slots per CEFR level as you write them; empty
   slots show as coming soon, and A2-C2 stay locked until you unlock them.
3. Keep the quality bar: no gaps, no untaught words in quizzes. A bad
   teacher is worse than no teacher. Teach grammar at first use, make
   ambiguous forms explicit, and put an English translation next to every
   new word.
4. Open `index.html` in a browser, or ask your AI agent to install it as
   a Muse Space for you.

## For AI agents

Read `AGENTS.md` in this repo before building on this template. It has
the authoritative instructions for agents: where the content goes, the
lesson flow to keep, and the quality rules to follow.

## Author

Alex Brie - Threads: [@alexbrie](https://www.threads.net/@alexbrie)

Part of the [Muse Charm Resources](https://github.com/alexbrie/muse-charm-resources)
index.
