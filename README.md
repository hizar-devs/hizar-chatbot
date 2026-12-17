# Hizar's Assistant

An AI chatbot that answers visitors' questions about Hizar Hayat, the Software
Excellence Society and CNCF Peshawar. It runs on Node.js and Express and
streams answers from Google Gemini.

It is also built into my portfolio: https://github.com/hizar-devs/my-portfolio-

![Screenshot of the chat](screenshot.jpg)

## Features

- Answers stream in word by word (Server-Sent Events)
- Switches to a backup Gemini model automatically when one is busy or slow
- Answers only from `knowledge.md`; it says so instead of guessing when it
  doesn't know
- The API key stays on the server and never reaches the browser

## Run it locally

Requires Node.js 22 or newer.

```bash
npm install
cp .env.example .env    # then put your Gemini API key in .env
npm start
```

Open http://localhost:3000. Get a key at https://aistudio.google.com/apikey.

## Configuration (.env)

| Variable         | Default                                                       | Purpose                                   |
|------------------|---------------------------------------------------------------|-------------------------------------------|
| `GEMINI_API_KEY` | (required)                                                    | Your Gemini API key                       |
| `GEMINI_MODEL`   | `gemini-3.5-flash-lite,gemini-3.1-flash-lite,gemini-3.8-flash` | Models to try, in order                   |
| `PORT`           | `3000`                                                        | Server port                               |

## Files

```
server.js        Express server: validates messages, calls Gemini, streams replies
knowledge.md     What the assistant knows (edit and restart to update)
public/
  index.html     Chat page
  style.css      Blue and white theme with a code-rain background
  app.js         Chat logic and streaming
  md.js          Safe Markdown renderer for replies
```
