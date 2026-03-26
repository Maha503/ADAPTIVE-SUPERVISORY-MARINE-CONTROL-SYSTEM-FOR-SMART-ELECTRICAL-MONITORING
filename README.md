
  # Complete Design System

  This is a code bundle for Complete Design System. The original project is available at https://www.figma.com/design/r5wBhCYBxEakuCy6dP0Nfa/Complete-Design-System.

  ## Running the code

  Run `npm i` to install the dependencies.

  Run `npm run dev` to start the development server.

  ## Backend

  Run `node backend/server.js` or `npm run backend:start` to start the backend API on port `4000`.
  Run `npm run backend:demo-stream` to simulate live subsystem telemetry when hardware is not connected.

  Default seeded credentials:
  `admin@marine.local` / `Admin@12345`

  Important API endpoints:
  `POST /api/v1/auth/login`
  `POST /api/v1/ingest/sensor-readings`
  `GET /api/v1/dashboard/summary`
  `GET /api/v1/readings`
  `GET /api/v1/alarms`
  `GET /api/v1/events`
  `GET /api/v1/system-health`
  `GET /api/v1/audit-logs`

  Edge ingestion requires the `x-edge-token` header. The default token is `esp32-marine-ingest-token`.
  
