# Trackle Fleet Backend

Backend API for **Trackle**, a fleet-tracking platform that syncs GPS device data and turns it into live vehicle tracking, geofence alerts and reports.

**Live API:** https://trackle-fleet-backend.vercel.app

## Features

- Auth and user management (JWT + bcrypt)
- Devices and vehicles management
- GPS ingestion with protocol parsers for GT06, Teltonika and watch trackers, plus a GPS webhook and tracker simulator
- Geofences with alert generation
- Dashboard, reports and settings modules
- Realtime updates over Socket.IO
- Email notifications
- API documentation via Swagger (swagger-jsdoc + swagger-ui-express)

## Stack

- Node.js + Express 5 + TypeScript
- Prisma ORM
- Socket.IO
- Joi validation, Helmet, CORS, Morgan logging

## Getting started

```bash
npm install
cp .env.example .env   # then fill in your own values
npm run prisma:generate
npm run prisma:migrate
npm run dev
```

Other scripts: `npm run build`, `npm run start`, `npm run test`, `npm run typecheck`, `npm run lint`, `npm run prisma:seed`.

## Author

Built by [Jawad Ullah](https://github.com/jawadullah-dev) — full-stack engineer.
Portfolio: https://jawad-ullah.vercel.app
