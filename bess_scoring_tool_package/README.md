# BESS Technical Scoring Tool

Complete HTML + React JS scoring tool for BESS OEM/configuration technical evaluation.

## Project basis included
- 225 MWh BOL
- 0.25C / 56.25 MW PCS
- 4-hour duration
- 33 kV MV switchgear POI
- Off-grid green-ammonia / renewable smoothing application
- 50°C high-ambient design consideration

## Files
- `standalone/bess-scoring-tool.html` — open directly in a browser. Uses React CDN.
- `react/` — Vite React project.

## Run the React app
```bash
cd react
npm install
npm run dev
```

## Features
- 100-point weighted technical scorecard.
- 19 technical categories.
- 12 pass/fail gates.
- 10 default OEM/configuration cases.
- CATL base and CATL TENER included.
- BOD and 20-year EOL sizing equations.
- RTE at MV POI, DoD, SOH and oversizing calculations.
- Editable OEMs and criteria.
- Local browser storage.
- Export CSV and JSON.
- Print / save PDF.

Use OEM-certified datasheets, warranty documents, degradation curves, RTE guarantees at 33 kV MV POI, thermal derating curves and safety certificates before final award.
