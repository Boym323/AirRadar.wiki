# AirRadar Wiki — English

AirRadar is a dark-mode ADS-B radar for a local `readsb` receiver. Live state
stays in RAM and is delivered over Server-Sent Events (SSE). PostgreSQL stores
sampled history, reference data, and daily statistics.

## Getting started

Requirements: Node.js `>=22.18.0` and npm `>=10`.

```bash
cp .env.example .env
npm install
npm run prisma:generate
npm run dev
```

Open <http://localhost:3000>. With an empty `READSB_BASE_URL`, AirRadar runs
in demo mode with sample traffic. For a real receiver, set `READSB_BASE_URL`
to the `readsb` web root and configure `RECEIVER_LAT` and `RECEIVER_LON`.

## Architecture

The live path is `readsb → RAM → SSE`. One `AircraftStateService` poller owns
live state in the Node.js process. `/api/stream` is SSE, not WebSocket;
delivery remains bounded and coalesced with heartbeat behavior preserved.

## Configuration and operations

Copy `.env.example` to `.env`; never commit credentials, database URLs, or API
keys. Optional providers such as ADSB.lol and OGN are disabled by default.
Production releases follow [`docs/RELEASE.md`](https://github.com/Boym323/AirRadar/blob/main/docs/RELEASE.md).

## Further reading

- [Architecture](https://github.com/Boym323/AirRadar/blob/main/docs/ARCHITECTURE.md)
- [Data flows](https://github.com/Boym323/AirRadar/blob/main/docs/DATA-FLOWS.md)
- [Development](https://github.com/Boym323/AirRadar/blob/main/docs/DEVELOPMENT.md)
- [Features](https://github.com/Boym323/AirRadar/blob/main/docs/FEATURES.md)
- [Data sources](https://github.com/Boym323/AirRadar/blob/main/docs/DATA-SOURCES.md)

[Česká verze](Čeština)
