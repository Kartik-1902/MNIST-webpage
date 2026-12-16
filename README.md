# Handwritten Digit Classifier (MNIST web frontend)

A React + Vite + Tailwind CSS web app where you draw a digit on a canvas and get predictions from two models (a CNN and a ResNet) served by a separate FastAPI backend.

![Screenshot of the digit classifier UI](https://github.com/user-attachments/assets/faa1b77a-d52c-4b4c-89de-64c5d0f22d8a)

> **Scope note:** this repository contains the **frontend only**. The model code, training and inference API live in another person's repository, [bismuth01/mnist-api](https://github.com/bismuth01/mnist-api). This repo does not contain any model weights or training code, and no inference runs in the browser.

## What it does

1. You draw a digit with the mouse or a finger on a 280x280 canvas (white strokes on black).
2. On **Predict**, the canvas is downscaled to 28x28, encoded as a PNG and sent as multipart form data to the backend.
3. The backend returns a prediction (class and confidence) for each model; the UI shows both with confidence bars.

## Architecture

```mermaid
flowchart LR
    U["User draws digit"] --> C["DrawingCanvas.jsx: 280x280 canvas"]
    C -->|"downscale to 28x28 PNG, multipart field file"| F["fetch POST /predict_image"]
    F -->|"HTTP"| B[("bismuth01/mnist-api: FastAPI, CNN + ResNet")]
    B -->|"JSON with CNN.prediction and ResNet.prediction"| C
    C --> R["Prediction cards with confidence bars"]
```

The request goes to `${VITE_API_BASE_URL}/predict_image` (see `preprocessAndSend` in `MNIST-webpage/src/components/DrawingCanvas.jsx`). The frontend reads `result.CNN.prediction` and `result.ResNet.prediction`, each with `class` and `confidence`.

## Features

| Feature | Where |
|---|---|
| Canvas drawing with mouse and touch events | `MNIST-webpage/src/components/DrawingCanvas.jsx` (`onMouse*` / `onTouch*` handlers) |
| Clear and Predict buttons | `DrawingCanvas.jsx` (`clearCanvas`, `preprocessAndSend`) |
| 28x28 downscale and PNG upload | `DrawingCanvas.jsx` (`preprocessAndSend`) |
| Side-by-side CNN and ResNet results with confidence bars | `DrawingCanvas.jsx` (render of `predictions`) |
| Loading spinner and a "waking up the server" message if a response takes longer than 4 seconds (backend cold start) | `DrawingCanvas.jsx` (`isPredicting`, `slowStart`) |
| Tailwind CSS styling | `MNIST-webpage/src/global.css`, utility classes in JSX |

## Tech stack

From `MNIST-webpage/package.json`: React 19, Vite 6, Tailwind CSS 4 (`@tailwindcss/vite`), `animejs` (listed as a dependency), ESLint 9.

## Getting started

Prerequisites: Node.js and npm, plus a running instance of the [mnist-api](https://github.com/bismuth01/mnist-api) backend (follow that repository's own instructions to run it).

```bash
git clone https://github.com/Kartik-1902/MNIST-webpage.git
cd MNIST-webpage/MNIST-webpage     # the app lives in the nested folder
npm install
```

Create `MNIST-webpage/.env.local` (Vite loads `.env.local`; it is already ignored by `.gitignore`):

```bash
VITE_API_BASE_URL=<your-backend-url>
```

Then:

```bash
npm run dev       # start the dev server
npm run build     # production build
npm run preview   # serve the production build locally
npm run lint      # ESLint
```

## Limitations

- Frontend only: it needs a reachable backend at `VITE_API_BASE_URL`. The backend must allow cross-origin requests from wherever the frontend is served, because the app calls it directly with `fetch` (the `/api` proxy in `vite.config.js` is not used by this component).
- Predictions are request/response (one HTTP call per click), not streaming.
- If the backend is on a free tier it may take a while to wake up; the UI only shows a message, it does not retry.
- Errors are logged to the browser console only; the UI does not display an error message when a request fails.
- No tests are included.
- Model accuracy is not measured or recorded in this repo.
