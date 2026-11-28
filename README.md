# e-presensi-syslab-frontend

Frontend web for the **Syslab e-Presensi** (electronic attendance) system: a React + Vite app with Tailwind CSS (Material Tailwind), SWR data fetching, and date handling via dayjs.

## Features

- Attendance management UI for Syslab staff
- SWR for data fetching and caching
- react-tailwindcss-datepicker for date range picking
- Toast notifications with react-hot-toast

## Tech Stack

| Component | Technology |
|---|---|
| Framework | React 18 + Vite |
| Styling | Tailwind CSS + @material-tailwind/react |
| Data | SWR + axios |
| Routing | react-router-dom v6 |
| Dates | dayjs |

## Installation

```bash
npm install
```

## Running

```bash
npm run dev      # Vite dev server (exposed on host)
npm run build    # production build
npm run preview  # preview the build
```

## Linting

```bash
npm run lint
```

## Project Structure

```
├── index.html           # App shell (title: Syslab e-Presensi)
├── src/                 # React source (main.jsx entry)
├── vite.config.js
└── package.json
```

## License

No license declared.
