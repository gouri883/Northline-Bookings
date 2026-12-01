# Northline Bookings

An AI booking assistant for a fictional bike workshop (Northline Cycle Works). Customers describe what they need in plain English, for example "flat tyre, tomorrow morning", and the assistant finds a real free slot and books it after they confirm.

Live demo: [paste your published link here]

## How it works

1. **Understanding.** Claude reads the customer's message and returns structured fields: service, day, time or time window, and name. If Claude is unavailable, a simple built-in parser handles the same job.
2. **Rules decide.** A plain scheduling engine checks opening hours, 30-minute slots and which of the two mechanics is free. Only this engine can confirm a booking, so the AI cannot double-book.
3. **Confirmation.** Nothing is booked until the customer presses Confirm. Bookings can be cancelled from the chat or the bookings list.

## Features

- Chat booking plus tap-to-book on a live two-mechanic schedule
- Conflict handling: if a time is taken, it offers the nearest free times
- Closed days (Sundays), past dates and a two-week booking limit are enforced
- Bookings saved in the browser (localStorage), no backend needed
- Light and dark theme, works on phone and desktop

## Run it locally

It is one file with no build step. Open `index.html` in a browser.

Note: the Claude-powered message reading only runs on the hosted demo. When you open the file locally, the page automatically uses the basic built-in parser, which still handles typical messages.

## Code layout (inside `index.html`)

- Scheduling engine: `cellState`, `fits`, `findMech`, `startsFor`
- Message parsing: `aiParse` (Claude) and `parseLocal` (fallback)
- Conversation flow: `step`, `applyParsed`, `doConfirm`
- Rendering: `renderLog`, `renderDays`, `renderTimeline`, `renderMine`

## Limitations

Demo project: the workshop is fictional, there are two mechanics with seeded "booked" slots, and bookings live only in the visitor's browser.
