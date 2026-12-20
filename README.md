# Advice App

A one-page React app that shows a random piece of advice from the Advice Slip API.

## Features

- Loads a piece of advice when the page opens
- Button to request another one
- Waiting message while the request runs

## Built with

- React (Create React App)
- Axios
- Advice Slip API (`https://api.adviceslip.com/advice`), no API key needed

## Getting started

```bash
npm install
npm start
```

The development server uses http://localhost:3000. The request and the page are in `src/App.js`, and the styles are in `src/App.css`.

## Status and limitations

- Learning project from 2021. It uses older library versions and is not actively developed.
- Failed requests are not handled, so the waiting message stays on screen if the API cannot be reached.
- The build tooling (`react-scripts`) predates current Node.js releases, so an older Node.js version may be needed.
