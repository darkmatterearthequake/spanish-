# Spanish flashcards

Flashcards for the most useful Spanish words and grammar, with audio and
spaced repetition. The app runs as a Claude artifact:
https://claude.ai/artifact/Q9zzRGw9JWVgu66sby9kup

## Files

| File | What it is |
|---|---|
| `cards.csv` | The deck. Edit this to add, change or remove cards. |
| `index.html` | The app: flip cards, speech, scheduling, progress sync. |

## Editing cards

`cards.csv` opens in any spreadsheet app. Columns:

| Column | Required | Notes |
|---|---|---|
| `topic` | yes | Becomes a tab. Use `Grammar` for grammar cards. |
| `spanish` | yes | Front of the card, and what is spoken. Also the card's id: renaming it starts that card's schedule over. |
| `english` | yes | Meaning. |
| `rule` | no | Grammar explanation. `**word**` is shown in bold; line breaks are kept. |
| `note` | no | Extra explanation on the back: usage, irregular forms, common mistakes, regional differences. `**word**` is bold. |
| `present` | no | Verbs only: six present-tense forms separated by `\|`, in the order yo, tú, él, nosotros, vosotros, ellos, without pronouns. For gustar-type verbs include the object pronoun (`me gusta\|te gusta\|...`). |
| `past` | no | Verbs only: the six preterite forms, same format. |
| `example_es` | no | Example sentence, spoken with its own button. |
| `example_en` | no | Translation of the example. |

Save as CSV (UTF-8) so accents survive.

## Publishing changes

The artifact does not read this repository by itself. After changing the
files, ask Claude to republish the artifact from `index.html` and `cards.csv`.

## Cards written by Claude

There is no daily limit on new cards. When 3 or fewer new cards are left in
the topic you're studying, the app asks Claude for 15 more, and the empty
screen also has an "Ask Claude for more cards" button. These cards are marked
"Made by Claude" on the card. They are saved in the artifact's storage, not in
this file: ask Claude to review them and merge the good ones into
`cards.csv`.

## Speaking check (trial)

Cards have a **Say it** button. Your speech is turned into text, compared
with the card's word, example sentence or verb forms, and scored as a %
match. When it isn't an exact match, Claude suggests what probably went
wrong. Claude sees only the transcript, never the audio, so this checks
whether you were understood, not your accent.

Verb cards also have **Say all** in the conjugation table: recite all six
forms of the tense shown (yo tengo, tú tienes, ...). It keeps listening
until 4 seconds of quiet (up to a minute) or until you tap Stop, then marks
each form ✓ or ✗ and asks Claude about the missed ones. It works in Chromium browsers
(Chrome, Edge) and the Claude desktop app's main window.

## Progress

Review progress is not stored here. It lives in the artifact's private
per-person storage in your Claude account (with a copy in the browser), so
it follows you across devices. Ask Claude for a snapshot if you want one
committed here as a backup.

## How scheduling works

A simplified SM-2 scheduler (the Anki family). After flipping a card, press
1 Easy, 2 Good, 3 Hard or 4 Again. Again shows the card again in a minute;
the other grades multiply the gap between reviews by the card's ease, so
well-known cards come back less and less often.
