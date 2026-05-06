# Peak Timing Experiment Server

This project hosts the Peak Timing Game as a multi-user web experiment with
server-side data logging.

## Getting started

```bash
npm install
npm start
```

The server listens on `http://localhost:3000` by default and serves the client
from the `public/` directory. All experiment events are stored in a local
SQLite database under `data/experiments.sqlite`.

## Data model

- **sessions** – Created when a participant opens the page. Tracks the browser
  metadata, selected condition (`immediate`, `delay`, `silent_immediate`, or
  `silent_delay`), and last activity time.
- **trials** – One row per attempt. Stores the raw payload emitted by the
  client along with summary fields (`score`, `judgement`, `trial_index`).
- **experiment_results** – One row per participant for structured experiment
  runs. Each row captures the aggregated block and trial data, the
  normalised playback `condition`, serialized score/timing arrays, participant
  metadata, and a generated confirmation code returned to the browser.

## Exporting data

Run the export script to generate a CSV report of the structured experiment
results stored in the SQLite database:

```bash
npm run export:results
```

The script writes `experiment_results_export.csv` in the repository root. It
normalises the stored score and timing arrays (supporting both JSON and
legacy comma-separated formats), computes basic summary statistics, and adds a
compact payload excerpt so the resulting CSV is easier to inspect. Pass the
`--include-payload` flag to include the full JSON payload in the export if you
still need it.

## Front-end behaviour

The client automatically establishes a session, queues trial results while
offline, and retries uploads until the server acknowledges them. A status chip
in the history panel indicates whether results are queued, uploading, or
successfully saved.

### Structured experiment flow

The free-play interface continues to live at `public/index.html`. A
configuration-driven, structured flow is available at
`public/experiment.html`. It presents a sequence of instruction screens, runs a
practice block followed by a recorded block, and submits a single aggregated
payload to `POST /api/experiment-results` once all blocks have finished.

Append a `condition` query string to select the audio timing variant:

- `public/experiment.html?condition=a` – Immediate audio feedback (default)
- `public/experiment.html?condition=b` – Delayed audio feedback
- `public/experiment.html?condition=c` – No auditory feedback during practice
  and the first 10 recorded trials, then immediate auditory feedback
- `public/experiment.html?condition=d` – No auditory feedback during practice
  and the first 10 recorded trials, then delayed auditory feedback

Dedicated participant entry pages are also available for the silent-then-sound
variants:

- `public/experiment-c.html` – Condition C (`silent_immediate`)
- `public/experiment-d.html` – Condition D (`silent_delay`)

You can override the default configuration by defining a `window.EXPERIMENT_CONFIG`
object before `experimentFlow.js` executes. The object accepts:

- `instructions` – An array of instruction pages. Each entry can include
  `title`, `body` (string or array of strings), `advanceLabel`, optional
  `collectParticipantId` to request an ID, and an optional `showBefore` field
  targeting a block `id`.
- `blocks` – Ordered block definitions with `id`, `label`, `trials`,
  `upload` (whether the block counts toward the final dataset), and
  `parameters` applied to the Target Slider game (speed, sharpness, target
  range, etc.).
- `end` – Copy for the final summary panel.

Each block accumulates per-trial payloads plus the total score, and the client
produces a confirmation code returned by the server once the aggregate upload
succeeds.
