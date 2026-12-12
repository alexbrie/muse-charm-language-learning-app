# Muse Charm Language Learning App

A Duolingo-like language learning app template **for Muse Charm**,
for humans and AI agents. It comes from a German learning app built for
the Charm, but contains **no German content**: only the Charm UI, the
lesson framework, and one small Spanish example unit (`Saludos` -
Greetings) so it runs out of the box and shows where the content goes.

Use it to build your own Duolingo-like Charm app for another language.

## Screenshots

How it looks on the 480x480 Muse Charm screen:

| Home | Menu | Units |
| --- | --- | --- |
| ![Home](screenshots/framed/home.png) | ![Menu](screenshots/framed/menu.png) | ![Units](screenshots/framed/units.png) |

| Grammar rule 1 | Grammar rule 2 | Quiz |
| --- | --- | --- |
| ![Grammar rule 1](screenshots/framed/grammar.png) | ![Grammar rule 2](screenshots/framed/grammar-2.png) | ![Quiz](screenshots/framed/quiz.png) |

| Flashcards | Build your own |
| --- | --- |
| ![Flashcards](screenshots/framed/flashcards.png) | ![Build your own](screenshots/framed/build-your-own.png) |

Shown in a rendered Charm bezel. The `screenshots/` folder also has the
raw 480x480 shots and `-masked` versions with the Charm's rounded
corners and camera cutout applied.

## What you get

- **Made for the Charm screen:** 480x480 square layout, safe insets
  54/38/30 clear of the rounded corners and camera, compact titles,
  multiple items per line, one-line footers with a visible Menu button,
  lesson text 19px or larger, haptic tick on every button.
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

## What to ask your Muse

You do not need to write any code. Just say this to your Muse, swapping
French for your language:

> Build me a Muse Charm language learning app for French, using the
> template at https://github.com/alexbrie/muse-charm-language-learning-app.
> Start with A1, 12 units, modeled on a regular school class, and put an
> English translation next to every new French word.

Then, as you go:

- "Add the A2 level, same structure as A1."
- "Make the next unit about food and eating out."
- "Install it as a Muse Space on my Charm."
- "Practice a conversation with me in French, at A1 level. Listen more
  than you speak, and correct me when I get something wrong."

Tell your Muse what you already know, so it does not bore you repeating
basics you have done.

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
4. Ask your AI agent to install it as a Muse Space for your Charm.

## For AI agents

Read `AGENTS.md` in this repo before building on this template. It has
the authoritative instructions for agents: the Charm layout rules, where
the content goes, the lesson flow to keep, and the quality rules.

## Author

Alex Brie - Threads: [@alexbrie](https://www.threads.net/@alexbrie)

Part of the [Muse Charm Resources](https://github.com/alexbrie/muse-charm-resources)
index.
