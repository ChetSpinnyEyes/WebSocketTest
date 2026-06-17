# Backend WebSocket Server

This backend runs a simple WebSocket server using the `ws` package. It listens on port `8080` and broadcasts each received message to all connected clients.

## Install Dependencies

Run this once from the `backend` folder:

```bash
npm install
```

## Start The Server

From the `backend` folder, run:

```bash
npm start
```

You should see:

```text
WebSocket server listening on ws://localhost:8080
```

Leave this terminal open while using the frontend. The server URL is:

```text
ws://localhost:8080
```

## Stop The Server

Press `Ctrl+C` in the terminal running the backend.
