# Language Translation Tool

A single-page web app that translates text between languages. Built with plain HTML, CSS and JavaScript, with no installs or build steps.

## Features

- Enter text (up to 500 characters) and choose the source and target languages
- 20 languages, including Tamil, Hindi, Telugu, Malayalam, Kannada, English, French and Spanish
- Auto-detect option for the source language
- Swap button to reverse the language pair and reuse the translation as new input
- Translation shown in a clear output panel
- **Copy** button to copy the translated text
- **Listen** button that reads the translation aloud (text-to-speech)
- Voice check: Listen is disabled, with a message, when the device has no voice for the target language
- Light and dark theme toggle (remembers your choice)
- Clear messages for empty input, identical languages and network or API errors

## How it works

1. The user types text and selects the source and target languages.
2. The app sends the text to a translation API with `fetch`.
3. The API returns the translated text, which the app displays.
4. Copy uses the browser Clipboard API. Listen uses the browser Web Speech API (`speechSynthesis`).

## Translation APIs

| API | Needs a key? | Notes |
| --- | --- | --- |
| MyMemory (default) | No | Free, works out of the box, with a daily usage limit |
| Google Cloud Translation v2 | Yes | Used automatically when a key is set |

To use Google Translate, open `translator.html` (or `index.html`) and set your key:

```js
const GOOGLE_API_KEY = "YOUR_KEY_HERE";
```

> Do not commit a real API key to a public repository. Keep it empty in GitHub, or restrict the key to your site's domain in Google Cloud.

## How to run

1. Download or clone this repository.
2. Open `translator.html` in Chrome or Edge while connected to the internet.

If the browser shows "Failed to fetch", the page is probably being opened somewhere that blocks outside requests, such as an in-app preview, or your network is blocking the API. Open the file in a normal browser, or try mobile data.

## Text-to-speech note

The Listen button uses the voices installed on your device or browser, so a language only speaks if a voice for it exists. Chrome usually includes online voices. On other systems you can add voices in the speech or language settings.

## Live demo (optional)

To host it for free, rename `translator.html` to `index.html`, then go to **Settings → Pages** in your repository, choose the `main` branch, and save. GitHub gives you a public link.

## Tech stack

HTML, CSS, JavaScript, MyMemory Translation API, Google Cloud Translation API (optional), Web Speech API.
