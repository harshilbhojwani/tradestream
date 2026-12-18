# TradeStream

A real-time trading terminal built with plain JavaScript. It streams simulated prices, lets you place mock buy and sell orders, and reacts to a live news wire.

## Live Demo
https://tradestream-hb.netlify.app

## Screenshot
![TradeStream screenshot](screenshot.png)

## Built With
- JavaScript (ES modules, no frameworks or libraries)
- HTML5
- CSS3
- Google Gemini API (optional AI briefing)

## Features
- Simulated price feed for six instruments, with green and red flashes on every move
- Live quote, day-change percentage and an SVG sparkline chart for the selected stock
- Mock buy and sell market orders, with cash and share-count rules enforced
- Header showing cash, holdings value and net worth, plus a trade log of every fill
- News wire that publishes bullish, bearish and neutral headlines, each nudging the price of the affected stock
- Optional AI market briefing from Gemini, built from your account, the watchlist and recent headlines

## Getting Started

### Prerequisites
- A web browser
- A local server (the project uses ES modules, which browsers block on `file://` addresses)

### Installation
```bash
git clone https://github.com/harshilbhojwani/tradestream.git
cd tradestream
```

Serve the folder with any static server, for example the VS Code Live Server extension, or:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` and click **Connect feed**.

### Optional: AI analyst
The terminal works fully without it. To try the AI briefing, paste your own [Gemini API key](https://aistudio.google.com/app/apikey) into the AI panel. The key is saved only in your browser's `localStorage` and sent straight to Google. It is never stored in this repo.

## What I Learned
Built as Sprint 5 of the GeeksforGeeks MERN course. I learned how to update only the parts of the DOM that change, how closures keep state private inside factory functions, and how async generators, `AbortController` and `fetch` work together to stream data and call an API.

## Notes
Built as part of Sprint 5 of the GeeksforGeeks MERN Full Stack course.

All prices, headlines and trades are randomly generated. This is a learning sandbox, not a real brokerage, and the AI briefing is commentary on fake data, not financial advice.