# NusaLab e-Presensi Frontend

Frontend web application for **NusaLab e-Presensi** (electronic staff attendance system), built with React 18, Vite, Tailwind CSS, Material Tailwind, and SWR.

## Features

- Employee login, registration, and session refresh via JWT + HTTP-only cookie
- Daily attendance dashboard with summary counters (`Hadir`, `Terlambat`, `Izin`, `Tidak Hadir`) and active check-in / leave actions
- Personal attendance history with month filtering and editable employee profile
- Admin portal for monitoring employee attendance logs, managing staff records, and creating attendance schedules

## Tech Stack

| Component | Technology |
|---|---|
| Framework | React 18 + Vite |
| Styling | Tailwind CSS + `@material-tailwind/react` |
| Data | SWR + `axios` |
| Routing | `react-router-dom` v6 |
| Dates | `dayjs` |

## Installation

```bash
npm install
cp .env.example .env
```

Update `VITE_API_URL` in `.env` to point to the backend REST API server.

## Running

```bash
npm run dev      # Vite dev server
npm run build    # production build
npm run preview  # preview the build
```

## Linting

```bash
npm run lint
```

## Project Structure

```
├── index.html           # App shell (title: NusaLab e-Presensi)
├── src/                 # Pages, components, SWR hooks, auth context, assets
├── vite.config.js
└── package.json
```

## License

No license declared.
