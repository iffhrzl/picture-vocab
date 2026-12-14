# Recallio

A picture vocabulary website for learning Mandarin: https://iffhrzl.github.io/picture-vocab/

## Why I made this

I keep all the Mandarin vocabulary I learn in a slide deck. I need pictures to remember words, so each slide looks like a page from a picture vocabulary book: the Chinese characters, the pinyin and the English meaning, with a picture.

Making those slides by hand was slow. I had to:

- draw the rectangles
- find pictures
- put each card together
- add the words one by one

So I made Recallio. I paste a list of words, the pinyin and pictures are added for me, and I can revise them as flashcards. I'm starting with Mandarin and will build from there.

## What it does

- An orange look (light grey in light mode, black in dark mode), with All cards as the home page
- Add many words at once, one per line: `机场` or `机场, airport`
- Fills in pinyin and, for most topics, a picture from Wikipedia
- Card or table view
- Random, endless flashcards: flip with Space or a click, swipe or use arrow keys to mark "Need review" or "Mastered"
- A "Need review" list you can practise on its own
- Search each topic by Chinese, pinyin or English
- An All cards view to browse, search and revise every topic together
- Topics you can add, rename and delete
- Select cards and download them as individual PNG images (in the current light or dark theme), and back up or restore your words
- A Contact page that emails feedback to me
- A landing page with a live demo flashcard, a how-it-works section
- Light and dark themes (the sun or moon button in the footer). Add `?theme=light&lang=en` to the address to open it in that theme and language without saving the choice

## Files

- `index.html`: the whole app
- `vocab.js`: the starting vocabulary

## Notes

Words are saved in your browser. Pictures come from Wikipedia and may not always match; each image keeps its own licence. Pinyin for newly added words is generated with [pinyin-pro](https://github.com/zh-lx/pinyin-pro).
