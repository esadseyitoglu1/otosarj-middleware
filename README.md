# OtoŞarj: socket recommendation middleware for EV fast charging

When a driver scans the QR code of a DC charging socket, this middleware checks whether another free socket at the same site would charge their car faster, or just as fast while leaving a high-power socket free. If so, it returns a suggestion with the reasoning; the driver can accept or ignore it.

Live demo: https://otopriz.esadseyitoglu.xyz

![TypeScript](https://img.shields.io/badge/TypeScript-npm_workspaces-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-18_%2B_Vite-61DAFB?logo=react&logoColor=black)
![Vitest](https://img.shields.io/badge/Vitest-50_tests-6E9F18?logo=vitest&logoColor=white)

**Context.** I built this prototype for an internship application to OtoPriz, an EV charging operator in Turkey. It is not an OtoPriz product and is not connected to any operator system. The decision engine and the API are real code; the site state (which sockets are busy, how much power they draw) is simulated in memory, the vehicle profiles are sample values, and charge times come from a simplified model. The simulator UI and the driver messages are in Turkish.

## The problem it targets

1. **Shared cabinets.** Some DC cabinets have two sockets that share one power module, for example 180 kW split between sockets 1A and 1B. If a car is already charging on 1A and the next driver plugs into 1B while another cabinet is completely free, the power is split (90 + 90 kW) and both cars charge slower.
2. **Over-provisioning.** A car that can only take about 50 kW occupies a much more powerful socket. A lower-power free socket would charge it in the same time and keep the high-power socket available for a car that can use it.

## How it works

```mermaid
flowchart LR
    APP["Operator app<br/>(here: the simulator UI)"] -->|"POST /api/v1/scan<br/>HMAC-signed"| SRV["packages/server<br/>Express"]
    SRV --> AUTH["signature check, rate limit,<br/>input validation, operator check"]
    AUTH --> CSMS["CsmsAdapter (read-only)<br/>MockCsmsAdapter: fixtures in memory"]
    CSMS --> ENG["packages/engine<br/>decide()"]
    SUP[("SuppressionStore<br/>declined nudges, 24 h")] --> ENG
    ENG -->|"Decision JSON:<br/>PROCEED / NUDGE / BLOCK + reasoning"| APP
    APP -->|"accept-nudge / decline-nudge"| SRV
    SRV --> TEL[("TelemetryStore<br/>per-station counters")]
```

The engine is a separate package with no framework dependency. `decide()` takes the scanned socket, the station topology and live state, the vehicle profile and the battery level, and returns a `Decision` with the verdict, the selected and recommended socket, estimated minutes to 80%, a driver message and a list of reasoning steps.

### Decision rules

Evaluated in this order inside `decide()`:

| Step | Rule | Result |
| --- | --- | --- |
| 1 | Unknown socket, or no vehicle profile | `PROCEED` (nothing to compare) |
| 2 | **R3** Connector type of socket and car differ | `BLOCK` |
| 3 | **R1** Socket is in a shared cabinet whose other socket is charging, and a free socket gives higher effective power | `NUDGE` |
| 4 | **R2** Socket rated power is at least 2x the car's maximum, and a socket with lower rated power gives at least the same effective power | `NUDGE` |
| 5 | **R4** None of the above | `PROCEED`, no message |

**R5** applies inside R1 and R2: if the same session declined the same suggestion for the same socket in the last 24 hours, the engine returns `PROCEED` instead of asking again.

The parts behind the rules:

- **Effective power** (`power.ts`) is the minimum of the socket's rated power, its share of the cabinet (cabinet maximum divided by the number of charging sockets in it) and the car's maximum DC power. `dynamic-allocation` cabinets are modeled as an equal split for now.
- **Charge time** (`chargeTime.ts`) integrates a taper curve in 1% steps: full power up to 50%, falling linearly to 40% of the power at 80%, and to 15% at 100%. It is a rough model, not a vehicle charging curve.
- **Choosing the alternative** (`alternatives.ts`) only considers free sockets of the same operator with a matching connector, then scores them as `effective kW - 0.15 x walking distance in metres`.
- **Shared-power topology.** Which sockets share a cabinet is not a standard field in OCPP 2.0.1 or OCPI 2.2, so the project models it with a `PowerSharingGroup` type. A real deployment would have to supply this mapping for every site.
- **Operator impact** (`operatorImpact.ts`) is a simple estimate: power gain x session time x tariff, plus the freed rated capacity for R2. It does not measure real sales or profit.

Two fixture sites are included: an OtoPriz-like site (two shared 180 kW cabinets and two independent 120 kW sockets) and a generic larger operator site with a 300 kW socket, which is where R2 shows up.

## Try the demo

1. Click **A**. The driver scans the second socket of a busy shared cabinet while another cabinet is free. The result shows selected vs. recommended power, the time difference and the suggested socket on both the site map and the phone view.
2. Click **B**. A low-power car on a 300 kW socket is sent to a lower-power socket with the same estimated speed.
3. Click **C**. The choice is already fine and the engine stays silent.

You can also pick a car and battery level and scan any free socket yourself, then accept or decline the suggestion. The "Teknik karar adımları" panel lists the engine's reasoning steps.

## API

All `/api/v1` routes require `X-Api-Key`, `X-Signature` and `X-Timestamp` headers. The signature is `HMAC-SHA256(secret, method + "\n" + path + "\n" + rawBody + "\n" + timestamp)`.

| Route | Purpose |
| --- | --- |
| `GET /health` | Liveness check, no auth |
| `POST /api/v1/scan` | Main call: returns a `Decision` for a scanned socket (30 requests/min per IP) |
| `GET /api/v1/stations/:id/live` | Current socket state of a station (60 requests/min per IP) |
| `POST /api/v1/sessions/accept-nudge` | Records an accepted suggestion |
| `POST /api/v1/sessions/decline-nudge` | Records a decline (optional reason) and stores the suppression |
| `POST /api/v1/simulate/start-session` | Demo only: marks a socket as charging |
| `POST /api/v1/simulate/reset` | Demo only: restores the fixture state |

## Project structure

```
packages/
  engine/      Pure TypeScript decision engine
    src/decide.ts           Rule order R3 > R1 > R2 > R4, with R5 suppression
    src/power.ts            Effective power with cabinet sharing
    src/chargeTime.ts       Taper-curve charge time estimate
    src/alternatives.ts     Candidate filtering and scoring
    src/operatorImpact.ts   kWh / tariff / freed-capacity estimate
    src/messages.ts         Driver messages (Turkish)
    src/fixtures/           Two sample stations and 13 vehicle profiles
  server/      Express API
    src/app.ts              Middleware chain and routes
    src/middleware/         HMAC auth, in-memory rate limiter, validation
    src/adapters/csms/      Read-only CsmsAdapter interface and the in-memory mock
    src/routes/             scan, stations, sessions, simulate
  web/         React + Vite + Tailwind simulator (site map, driver phone, reasoning log)
.env.production.example            Server variable names
packages/web/.env.production.example  Web build variable names
```

## Setup and run

Requires Node.js and npm (tested with Node 24). From the repository root:

```bash
npm install
npm run build --workspace=packages/engine   # the server imports the built engine
npm run dev:server                          # API on http://localhost:3001
npm run dev:web                             # simulator on http://localhost:5173
```

Checks:

```bash
npm test        # engine: 30 tests, server: 20 tests
npm run build   # engine, server, and web (tsc + vite build)
```

Both passed on a fresh clone.

Environment variables (names only; see the `.env.production.example` files):

| Variable | Package | Purpose |
| --- | --- | --- |
| `PORT` | server | API port, default 3001 |
| `OTOSARJ_DEMO_HMAC_SECRET` | server | HMAC secret for the demo API keys |
| `CORS_ALLOWED_ORIGINS` | server | Comma-separated allowed origins; localhost only if unset |
| `VITE_API_BASE_URL` | web | API base URL, default `http://localhost:3001` |
| `VITE_DEMO_HMAC_SECRET` | web | Must equal the server secret, because the demo signs requests in the browser |

Without the secrets, both sides fall back to the same placeholder value, so local development works out of the box.

## Security design

- **Read-only adapter.** The `CsmsAdapter` interface only has `getStation` and `listStationIds`. The middleware cannot start or stop charging or change power limits through it. The demo `_sim*` methods exist only on the mock class.
- **Signed requests.** The signature is compared with `crypto.timingSafeEqual`, timestamps older than 60 seconds are rejected, and every auth failure returns the same generic 401.
- **Operator isolation.** Each API key maps to an operator, and scan, live, accept, decline and start-session reject a `stationId` that belongs to another operator. The last three were missing this check until a review on 2026-09-22; the fix has regression tests.
- **Input validation.** IDs are checked against length-limited patterns and the battery level must be a number between 0 and 100.
- **Headers and CORS.** Helmet defaults and an origin allowlist instead of `*`.
- **No personal data.** `ScanInput` has no plate, VIN or name field. The web client creates a random session ID per page load; telemetry keeps per-station counters only.
- **Fail-safe errors.** A global error handler returns a generic 500. Letting the charge start normally when the middleware fails or times out would be the operator app's job.

## Limitations

- **Simulated site state.** All station and socket data comes from fixtures through `MockCsmsAdapter`. There is no OCPP or OCPI connection, and nothing has been measured on a real site: no time savings, acceptance rate or revenue.
- **The demo secret is public.** The web build embeds `VITE_DEMO_HMAC_SECRET`, so anyone can sign requests. Both demo API keys also use the same secret. Operator isolation is enforced in code, but in this demo it is not a real security boundary. In a real integration the operator's backend would sign requests.
- **Shared demo state.** `/simulate/reset` restores every station for all visitors and is not limited to the caller's operator, so two people using the live demo at the same time can reset each other's scenario.
- **Replays within 60 seconds.** There is no nonce, so a captured request can be resent while its timestamp is still valid.
- **In-memory stores.** Rate limits, suppressions and telemetry live in process memory: they reset on restart and do not work across several instances. `accept-nudge`, `decline-nudge` and the simulate routes have no rate limit.
- **Simplified models.** Equal power split, a generic taper curve, sample vehicle data and one tariff per socket. R1 has no minimum time-saving threshold, so it can suggest a move that saves very little.
- **Scope.** One site, one operator. Cross-operator suggestions and price trade-offs are not implemented.
- **Dependencies.** At the time of the review, `vitest` and `vite` had known advisories that need a major-version upgrade; they are dev-only.

## Türkçe özet

OtoŞarj, DC hızlı şarj istasyonunda sürücü bir soketin QR kodunu okuttuğunda, aynı sahada daha hızlı ya da aynı hızda ama yüksek güçlü soketi boşa çıkaran başka bir soket olup olmadığını hesaplayan bir middleware prototipi. Paylaşımlı kabinlerde gücün bölünmesini (R1) ve düşük güçlü aracın yüksek güçlü soketi işgal etmesini (R2) yakalayıp gerekçeli bir öneri döner; sürücü kabul etmek zorunda değil. OtoPriz'e staj başvurusu için yazıldı; OtoPriz ürünü değil, saha durumu simüle ediliyor ve gerçek bir operatör sistemine bağlı değil. Karar motoru saf TypeScript (30 test), API Express (20 test), simülatör React ile yazıldı.
