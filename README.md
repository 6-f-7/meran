# Meran — Your Daily Professional English Practice

A single-page web app for improving **professional, practical English**: job interviews, emails, LinkedIn, and data science terminology, with a fully Arabic (RTL) interface and explanations in Arabic throughout.

## Features

- ✍️ **Writing practice with smart correction**: Write any English text and AI (Claude) corrects your mistakes one by one, explains each in Arabic (grammar, word choice, style), and suggests a more professional phrasing.
- 🃏 **Vocabulary with spaced repetition**: 78 cards in 4 categories. Each card has the meaning in Arabic and English plus 3 realistic examples, with 5 new words a day and scheduled reviews (after 1, 2, 4, 8, 15, and 30 days).
- 🎤 **Interview practice**: 12 common interview questions for data science roles. Write your answer and AI scores its language out of 10, then gives an improved version with the differences explained in Arabic.
- 🧩 **Lock in each word with three sentences**: Write 3 sentences of your own for each word. AI checks that the usage is correct and that each sentence uses a different context.
- ⭐ **Add your own words**: For any word you come across, the app checks that it's a real word (and suggests a correction if not), then generates its Arabic and English meanings and 3 examples, using AI or a free dictionary that needs no API key.
- 🗓️ **Daily plan**: A home screen with your five daily tasks, a streak counter, and your activity over the last 7 days.
  
## Usage

The app is a single file (`index.html`) with no dependencies or build step. There are two ways to run it:

1. **Inside Claude (recommended)**: As an Artifact on claude.ai, AI features work with no setup, and you can share the link with anyone who has a Claude account.
2. **Standalone (GitHub Pages or locally)**: Flashcards and progress tracking work out of the box. To enable correction and scoring, add an [Anthropic API](https://platform.claude.com/) key from the "My Progress" (تقدمي) tab. The key is stored only in your browser.

## Tech

- Vanilla HTML/CSS/JS in one file, mobile-first responsive design, with light and dark modes.
- AI: `window.claude.complete` inside Claude, or the Anthropic Messages API directly (model `claude-opus-4-8`) when using an API key.
- Storage: `window.storage` when available, otherwise `localStorage`, otherwise in memory with a warning to the user.
