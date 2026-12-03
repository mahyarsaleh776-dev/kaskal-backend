# KASKAL (كاسكال)
 
> **"ولا رحلة بترجع فاضية"** — No trip returns empty.
 
KASKAL is a web platform that matches farm and goods loads with trucks that are already travelling between cities, so trucks return loaded instead of empty and the transport cost per kg drops.
 
Built as the final team project of the **Full Stack Developer** program at **Bytes4Future** by a team of four.
 
**MVP corridor:** Latakia → Damascus (6 cities).
 
- Frontend repo: https://github.com/mahyarsaleh776-dev/kaskal-frontend
- Backend repo: https://github.com/mahyarsaleh776-dev/kaskal-backend
- Live demo: https://b4f-hackathon-frontend.vercel.app/
 
---
 
## The problem
 
Trucks often travel loaded in one direction and come back empty. Farmers and small traders pay high per-kg prices, and a lot of truck capacity is wasted. KASKAL lets drivers publish trips with ordered stops and lets shippers find trips that already pass through their pickup and drop-off cities.
 
## Features
 
- **Ordered route matching:** a load is matched only to trips that visit its pickup city before its drop-off city, after the load is ready.
- **Capacity per route segment:** free capacity is computed between consecutive stops, so one truck can carry several loads over different parts of the route.
- **Return-trip matching:** a driver can link a return trip to an earlier trip; it is flagged in the match results.
- **Request lifecycle:** create, accept, reject, cancel. Capacity is reserved only when the driver accepts.
- **Delivery code:** a 6-digit code generated on acceptance; the driver enters it to confirm delivery. Attempts are limited.
- **Contact hand-off:** phone numbers stay hidden until a request is accepted, then a WhatsApp link is shown.
- **Ratings** after delivery (one per side per request).
- **Admin dashboard:** overview with stuck cases, users, trips, loads, requests, ratings, and an audit log (every admin action requires a reason).
- **Corridor stats** for the demo (average cost per kg, occupancy, return trips with loads).
 
## Tech stack
 
| Layer | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, RTL (Arabic) |
| Backend | NestJS, TypeScript, Mongoose |
| Database | MongoDB (Atlas, replica set for transactions) |
| Auth | JWT access + refresh tokens (rotation), scrypt password hashing |
| Hosting | Vercel (frontend), Render (backend) |
 
## Architecture highlights
 
- **Contract-first:** the API contract (`docs/API_CONTRACT.md`) was written before the code. The frontend has a mock layer with the same shape, so frontend and backend progressed in parallel.
- **Double-booking prevention:** accepting a request runs inside a MongoDB transaction, takes a write lock on the trip document, recomputes capacity, and uses conditional updates. Two drivers' accepts on the same capacity cannot both succeed.
- **Idempotency:** `Idempotency-Key` header on load and request creation.
- **Security:** role-based guards, ownership checks, DTO validation with whitelist, Helmet, CORS whitelist, rate limiting, refresh-token hashing, account disabling.
- **Embedded vs referenced data:** trip stops are embedded in the trip; loads, requests and ratings are separate collections.
