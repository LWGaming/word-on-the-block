# Word on the Block

The Bible, straight up. Word on the Block puts scripture in plain street talk so it hits home, with the King James Version alongside if you want it.

Open the app: https://lwgaming.github.io/word-on-the-block/

## What's in it

- **Read:** all 66 books, 1,189 chapters and 31,102 verses in street talk, with the King James next to it as an option.
- **Verse tools:** highlight in four colors, save verses and add notes.
- **Verses by topic:** search, or filter by love, trust, struggle, strength, hope, forgiveness, loyalty and wisdom.
- **Study:** a guided Bible study that walks from the passage and its backstory to what you'll do differently and a prayer.
- **Social:** a feed of Christian reels, music, preaching, testimonies and church comedy.
- **Verse of the day** on the home screen.

## Files

- `index.html`: the whole app
- `street.json`: the street-talk Bible, written for this app
- `kjv.json`: the King James Version text (public domain)

## How to open it

The app loads its two Bible files, so it has to run from a web server. Double-clicking `index.html` won't load the verses.

- **On your computer:** open a terminal in this folder, run `python3 -m http.server`, then go to http://localhost:8000
- **Online:** it runs on GitHub Pages at the link above.

## Made in Claude

This app was built in Claude. Reading, topics, studies, highlights and notes work anywhere, and they save on the device you're using.

The Social feed, posting videos, sign-in and syncing across devices use Claude's built-in storage, so they only work when the app is opened inside Claude. Anywhere else, the feed stays empty until those parts are rebuilt with a database and login of your own.

## About the street-talk text

The street-talk verses are plain-talk paraphrases written for understanding. They aren't a word-for-word translation, so check the King James, or the translation your church uses, when the exact wording matters.

## Credits

Related verses (`refs.json`) are adapted and shortened from the cross-references at https://www.openbible.info/labs/cross-references/, licensed CC BY.
