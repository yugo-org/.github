<div align="center">

# Yugo

**Cashless fares and live bus tracking for public transit in Kathmandu**

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-microservices-6DB33F?logo=springboot&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-Expo-61DAFB?logo=react&logoColor=black)
![Angular](https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostgreSQL-PostGIS-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-660066?logo=eclipsemosquitto&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-firmware-E7352C?logo=espressif&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

[What it does](#what-it-does) · [Architecture](#architecture) · [A ride, end to end](#a-ride-end-to-end) · [Repositories](#repositories) · [Run it](#run-it)

</div>

## What it does

| Passengers | Bus crews | Operators and admins | Vehicles |
|---|---|---|---|
| Pay by NFC or QR, top up with Khalti, plan journeys, see buses live | Scan passengers in and out, keep working offline and sync later | Manage routes, stops, fares, fleet, staff and reports | An ESP32 GPS tracker reports each bus position |

## Architecture

```mermaid
flowchart TB
    subgraph Clients
        P[Passenger app]
        O[Crew app]
        D[Admin dashboard]
        H[GPS tracker]
    end

    G[API gateway]
    P --> G
    O --> G
    D --> G
    H -->|MQTT| MQ[(Mosquitto)]
    H -.->|HTTP| G

    subgraph Core services
        A[auth]
        T[trip]
        K[token]
        W[wallet]
        R[route]
        J[journey planner]
        TR[tracking]
        N[analytics]
    end

    G --> A & T & K & W & R & J & TR & N
    MQ --> TR
    T --> A & K & R & W
    W --> A & K
    J --> A & R & TR
    J --> ML[ML service]
    TR --> R
    N -.->|reporting reads| A & T & K & W & R & TR

    E[Eureka discovery]
    DB[(PostgreSQL + PostGIS)]
    RD[(Redis)]
    V[(Vault)]
```

Every service registers with Eureka, keeps its own PostgreSQL schema where it stores data, and receives client traffic through the gateway. Internal-only endpoints are protected by a shared secret.

## A ride, end to end

```mermaid
sequenceDiagram
    actor P as Passenger
    participant C as Crew app
    participant G as Gateway
    participant T as trip
    participant K as token
    participant R as route
    participant W as wallet

    P->>C: Show QR or tap NFC card
    C->>G: Tap request
    G->>T: Forward
    T->>K: Verify the code
    T->>W: Check funds or ticket hold
    T-->>C: Trip opened
    P->>C: Tap again when leaving
    C->>G: Tap request
    G->>T: Forward
    T->>K: Verify the code
    T->>R: Look up stops and fare
    T->>W: Deduct fare or settle hold
    T-->>C: Trip closed with fare
```

If the crew device is offline, trips are recorded locally and synced in a batch later.

## Repositories

### Backend

| Repository | What it does |
|---|---|
| [yugo-gateway](https://github.com/yugo-org/yugo-gateway) | Single entry point: routing, authentication, roles, rate limits |
| [yugo-eureka](https://github.com/yugo-org/yugo-eureka) | Service discovery |
| [yugo-commons](https://github.com/yugo-org/yugo-commons) | Shared DTOs and utilities |
| [yugo-auth](https://github.com/yugo-org/yugo-auth) | Accounts, login, OTP, organisations, identity verification |
| [yugo-token](https://github.com/yugo-org/yugo-token) | QR and NFC tokens, devices, revocation |
| [yugo-wallet](https://github.com/yugo-org/yugo-wallet) | Balance, Khalti top-up, ticket holds, ledger |
| [yugo-trip](https://github.com/yugo-org/yugo-trip) | Tap in and out, fares, vehicle runs, offline sync |
| [yugo-route](https://github.com/yugo-org/yugo-route) | Routes, stops and fare tables |
| [yugo-journey-planner](https://github.com/yugo-org/yugo-journey-planner) | Journey search and arrival estimates |
| [yugo-tracking](https://github.com/yugo-org/yugo-tracking) | Live positions over MQTT and WebSocket |
| [yugo-analytics](https://github.com/yugo-org/yugo-analytics) | Dashboard figures and reports |
| [yugo-ml](https://github.com/yugo-org/yugo-ml) | Travel time prediction and journey ranking |

### Apps and hardware

| Repository | What it is |
|---|---|
| [yugo-passenger-app](https://github.com/yugo-org/yugo-passenger-app) | Passenger app (React Native, Expo) |
| [yugo-ops-mobile](https://github.com/yugo-org/yugo-ops-mobile) | Driver and conductor app (React Native, Expo) |
| [yugo-dashboard-web](https://github.com/mesubash/yugo-dashboard-web) | Admin dashboard (Angular) |
| [yugo-website](https://github.com/yugo-org/yugo-website) | Public website |
| [yugo-tracker-firmware](https://github.com/yugo-org/yugo-tracker-firmware) | ESP32 GPS tracker firmware |
| [yugo-simulator](https://github.com/yugo-org/yugo-simulator) | Simulated buses for testing without hardware |
| [yugo-infra](https://github.com/yugo-org/yugo-infra) | Docker Compose setup for the whole backend |

Earlier prototypes are kept for history in repositories ending in `-legacy` and `-flutter`.

## Run it

You need Git, Docker with Compose, and OpenSSL.

```bash
git clone https://github.com/yugo-org/yugo-infra.git
cd yugo-infra
./setup.sh                      # clones services, creates secrets and keys
docker compose up -d --build    # core platform, gateway on http://localhost:8099
```

Add journey planning, tracking and the ML service:

```bash
COMPOSE_PROFILES=routing,tracking docker compose up -d --build
```

Each app and the tracker firmware has its own setup steps in its README.
