<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Rick and Morty API: Character cards from the public Rick and Morty API"></p>

A practice project from June 2021 to learn Webpack, Sass and React. It reads the public [Rick and Morty API](https://rickandmortyapi.com/) and shows the show's characters as cards with a little extra information. Made by Carlos Mora.

> **Status:** finished in 2021. Kept as an archive; not maintained.

**Live:** https://api-rickandmorthy.netlify.app/ (still online in December 2026)

<p align="center"><img src="docs/assets/screenshot.jpg" width="85%" alt="Character cards for Rick Sanchez, Morty Smith, Summer Smith and others"></p>

## What it does

- Fetches the first page of characters from `rickandmortyapi.com/api/character` when the page loads.
- Shows each character as a card with picture, name, species and last known location.
- Uses a custom font and a background image in the header, styled with Sass and CSS.

## Stack

React 17 · Webpack 5 · Babel · Sass. Deployed on Netlify.

## Run it

Untested since 2021.

```bash
npm install
npm run dev     # dev server, http://localhost:8080/
npm run build   # production build into dist/
```

## Structure

```
src/
  App.js               page layout
  components/          Header and Characters (the API call and cards)
  main.sass            card styles
  fonts/, images/      custom font and header background
public/index.html      HTML template
webpack.config.js      loaders for Babel, Sass, fonts and images
dist/                  a committed production build
node_modules/          committed by mistake in 2021
```

## Credits

Carlos Mora.
