# AGENTS.md - Language Learning App Template

Instructions for AI agents (Muse, Muse, Codex, and others) building
a Duolingo-like language learning app from this template.

## What this is

A standalone, single-file (`index.html`) language learning app template.
It contains the UI and lesson framework from a German learning app, with
**no German content** and one small Spanish example unit. Your job is to
help your user build the same app for **their** language, by replacing
the content, not by rewriting the framework.

## How to use it

1. **Read `README.md` first**, then the `CONTENT` block at the top of
   `index.html`. All language content lives in that one documented block
   (it can be extracted to `content.js`). Edit only that block unless
   your user asks for UI changes.
2. **Replace the example unit** with your user's language: 12 units per
   CEFR level (A1 first; A2, B1, B2, C1, C2 locked as coming next until
   the user wants them), each unit with a title plus English translation,
   grammar rules, and vocabulary.
3. **Keep the lesson flow exactly:**
   - Grammar rules first, if the lesson has any.
   - Then a quiz over **all** the vocabulary in the lesson.
   - Word lists shown after the quiz only if the user made mistakes;
     a clean run offers advancing to the next lesson.
   - Flashcards in the menu, English-first by default with a
     target-language-first option, random across all words studied so far.
   - No hearts limit. XP: 1 per correct answer, plus 5 for a perfect
     lesson. Mistakes go to Review, retry starts fresh with no wait.
4. **Progress** saves locally in the browser (`localStorage`). Do not add
   a server, account, or tracking unless your user asks for it.

## Content quality rules (non-negotiable)

- **No gaps, no errors.** A bad teacher is worse than no teacher. Audit
  the content fully before calling a unit done.
- **Teach grammar at first use.** Never put an untaught word or form in a
  quiz, example, or reading.
- **English translation next to every new word**, and next to every
  example sentence in grammar rules and explanations.
- **Make ambiguous forms explicit.** If two forms look the same (for
  example formal vs. informal "you", or "they" vs. formal "you"), say so
  in the rule, do not leave the learner to guess.
- **No duplicate or ambiguous quiz questions.** Every answer appears
  exactly once in the options, and only one option is correct.
- Model the content on a regular school class, organized by CEFR level,
  not on Duolingo's content order.

## Installing it for your user

- The app is one static file. Open `index.html` in a browser, host it
  anywhere static, or install it as a Muse Space if your user uses Muse.
- Do not claim progress syncs between devices: it does not, unless you
  build that and your user has verified it on their devices.

## Related

- [Muse Charm Resources](https://github.com/alexbrie/muse-charm-resources) -
  index of Muse Charm apps, games, and development resources.
