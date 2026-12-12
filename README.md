# HSK 1 revision

Interactive revision site for HSK 1, lessons 1 to 15, built around the topics of *HSK Standard Course 1*.

Live site: https://abdoulaye279.github.io/hsk1-course/

## What's inside

For each of the 15 lessons:

- **Vocabulary**: characters, pinyin, meaning, a picture and audio for each word.
- **Grammar**: every rule with its sentence pattern and examples you can listen to.
- **Exercises**: meaning, character, pictures, tones, listening, dictation (pinyin), fill the gap, word order, translation, plus an "All in one" lesson test.
- **Writing**: draw each character stroke by stroke; strokes and stroke order are checked.
- **Flashcards**.

There is a **Smart review** page (spaced repetition: words you miss come back sooner, words you know come back later, with mastery per lesson, your weakest words and a way to copy your progress to another device), a **Numbers** page (0–100, 二 vs 两, tone changes of 一, a number trainer) and a **final test** covering all 15 lessons. Best scores are saved in the browser.

## Adding your own pictures

Put one image per word in the `images/` folder, named with the word's characters: `images/猫.jpg` or `images/苹果.png`. The page shows it instead of the pictogram. Only add images you have the right to publish, and credit their source below.

## Files

| File | Content |
|---|---|
| `index.html` | the whole site |
| `audio.json` | recorded pronunciation (synthetic Mandarin voice) |
| `chars.json` | stroke data for the writing exercise |
| `hw.js` | Hanzi Writer library |

## Credits and licences

- Explanations, examples and exercises were written for this site; they follow the lesson topics of *HSK Standard Course 1* (Beijing Language and Culture University Press) but do not reproduce its texts or images.
- Audio: generated with sherpa-onnx (matcha-icefall-zh-baker model).
- Stroke animation and checking: [Hanzi Writer](https://hanziwriter.org) by David Chanin, MIT licence (`LICENSE-hanzi-writer-MIT.txt`).
- Stroke data: Hanzi Writer data, derived from the Make Me a Hanzi project and Arphic fonts, Arphic Public License (`LICENSE-stroke-data-ARPHICPL.txt`).
- Illustrations: drawn for this site (original). Other pictograms: your system emoji font.
