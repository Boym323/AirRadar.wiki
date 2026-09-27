# AirRadar Wiki — Česky

AirRadar je radar ADS-B v tmavém režimu pro lokální přijímač `readsb`. Živý
stav zůstává v RAM a do prohlížeče se doručuje přes Server-Sent Events (SSE).
PostgreSQL ukládá vzorkovanou historii, referenční data a denní statistiky.

## Začínáme

Požadavky: Node.js `>=22.18.0` a npm `>=10`.

```bash
cp .env.example .env
npm install
npm run prisma:generate
npm run dev
```

Otevřete <http://localhost:3000>. Pokud je `READSB_BASE_URL` prázdná, AirRadar
běží v demo režimu s ukázkovým provozem. Pro skutečný přijímač nastavte
`READSB_BASE_URL` na webový kořen `readsb` a konfigurujte `RECEIVER_LAT` a
`RECEIVER_LON`.

## Architektura

Živá cesta je `readsb → RAM → SSE`. Jeden poller `AircraftStateService` vlastní
živý stav v procesu Node.js. `/api/stream` je SSE, nikoli WebSocket; doručení
je omezené a slučované se zachovaným heartbeatem.

## Konfigurace a provoz

Zkopírujte `.env.example` do `.env`; nikdy necommitujte přihlašovací údaje,
databázová URL ani API klíče. Volitelní provideři jako ADSB.lol a OGN jsou ve
výchozím nastavení vypnuté. Produkční vydání se řídí dokumentem
[`docs/RELEASE.md`](https://github.com/Boym323/AirRadar/blob/main/docs/RELEASE.md).

## Další čtení

- [Architektura](https://github.com/Boym323/AirRadar/blob/main/docs/ARCHITECTURE.md)
- [Datové toky](https://github.com/Boym323/AirRadar/blob/main/docs/DATA-FLOWS.md)
- [Vývoj](https://github.com/Boym323/AirRadar/blob/main/docs/DEVELOPMENT.md)
- [Funkce](https://github.com/Boym323/AirRadar/blob/main/docs/FEATURES.md)
- [Zdroje dat](https://github.com/Boym323/AirRadar/blob/main/docs/DATA-SOURCES.md)

[English version](English)
