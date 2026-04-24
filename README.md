# Compliment Machine 🌟

A cheerful single-page web app that delivers random compliments at the click of a button. Because everyone deserves a little sunshine. ☀️

## Features

- **24 unique compliments** — randomly selected so you rarely see the same one twice in a row
- **Confetti burst** on every click for an extra dose of joy
- **Ambient floating emojis** drifting in the background
- **Compliment counter** so you can track how much love you've collected
- **Playful design** — bright gradient background, Fredoka One display font, and a punchy coral-orange button

## How to use

1. Open `index.html` in any modern web browser (no server required).
2. Click the **"Click for a Compliment!"** button.
3. Read your compliment, feel great, repeat as needed.

## Tech stack

| Layer      | Details                                      |
|------------|----------------------------------------------|
| HTML       | Semantic single-page markup                  |
| CSS        | Custom properties, flexbox, keyframe animations |
| JavaScript | Vanilla JS — no libraries or build step      |
| Font       | [Fredoka One + Nunito](https://fonts.google.com/) via Google Fonts |

## File structure

```
my-first-app/
└── index.html   ← entire app: HTML + CSS + JS in one file
└── README.md    ← you are here
```

## Customising the compliments

Open `index.html` and find the `compliments` array near the top of the `<script>` block. Add, remove, or edit any entries — each one is a plain string.

```js
const compliments = [
  "You light up every room you walk into! ✨",
  // add your own here...
];
```

## License

MIT — free to use, share, and remix. Spread the good vibes!
