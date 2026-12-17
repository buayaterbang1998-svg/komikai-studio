# KomikAI Studio

A browser-based Indonesian AI comic creator.

## Features
- Generate multi-panel Indonesian comic scripts with separate narration and character dialogue.
- Create non-explicit illustrations using the Pollinations image endpoint.
- Edit narration and visual prompts, then regenerate individual panel images.
- Save work in browser local storage and export the comic as JSON.
- Responsive layout for phones and desktop.

## Services
- Text generation: APIsFreeLLM OpenAI-compatible endpoint, model `free-ai`, no API key.
- Image generation: Pollinations image endpoint. Availability and response time may vary.

## Publish
A GitHub Actions workflow deploys the root folder to GitHub Pages on pushes to `main`.

In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.

## Content scope
Designed for fictional adult characters aged 18+ and non-explicit romance. It does not generate explicit nudity or graphic sexual content.

Stories are saved in the current browser only. Export JSON backups if you want to keep them elsewhere.
