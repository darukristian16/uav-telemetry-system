# UAV telemetry dashboard

Web dashboard for simulated UAV telemetry, built as part of a two-person final-year capstone project at Institut Teknologi Bandung on telemetry data compression.

## What it does

- Sign up and sign in (NextAuth, Prisma, PostgreSQL)
- Simulation controls for GPS position, altitude, speed, temperature, gas levels (CO, NO2, SO2) and battery
- Dashboard with battery, altitude, speed and signal strength, sensor readings and a live Leaflet map

The data is simulated: no hardware is needed.

## Stack

Next.js 15, React 19, TypeScript, Tailwind CSS, Prisma, PostgreSQL, NextAuth, Leaflet.

## Run it

```bash
npm install
cp .env.example .env    # set DATABASE_URL, NEXTAUTH_SECRET and NEXTAUTH_URL
npx prisma db push
npm run dev
```

Then open http://localhost:3000.
