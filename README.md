# Fleet Management System

A full-stack fleet management dashboard for a city bus operator: a .NET 9 API with a Domain-Driven Design core, a Next.js front end, PostgreSQL, and Prometheus/Grafana monitoring, all runnable with Docker Compose.

The dashboard turns fleet data into actions with a cost attached, for example "Bus #08 wastes $4,200/year in fuel: send the driver to training" or "Route 7 at 11 AM runs 15% full: cancel it". The scenarios are calibrated on public US Department of Transportation transit statistics; the fleet itself is mock data seeded on startup.

> **Database note:** the project started on SQL Server (hence the repository name) and has been migrated to PostgreSQL, because SQL Server is unreliable on macOS, especially on Apple Silicon. The running code (EF Core with Npgsql), Docker Compose and the Kubernetes manifests all use PostgreSQL 16.

## Table of contents

- [The problem](#the-problem)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Architecture](#architecture)
- [API](#api)
- [US DOT data analysis](#us-dot-data-analysis)
- [Load testing](#load-testing)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [License](#license)

## The problem

Operators of modern buses (GPS, fuel sensors, passenger counters) collect plenty of data but still struggle to:

- identify which buses and drivers waste fuel
- detect routes that run nearly empty
- prevent expensive breakdowns
- optimise schedules and routes
- show the return on any of these changes

The system is built manager-first: every insight comes with an estimated cost or saving.

### Modelled business case

The business case in [API_BUSINESS_VALUE.md](API_BUSINESS_VALUE.md) models a hypothetical 100-bus operator; `GET /api/businessinsights/roi-summary` computes the same five categories from the seeded data. These are estimates for a demo scenario, not measured results from a real fleet.

| Problem | Modelled annual cost | Modelled potential saving | Approach |
|---|---|---|---|
| Fuel waste | $102,000 | $102,000 | Identify inefficient buses and drivers, provide training |
| Empty buses | $54,600 | $54,600 | Cancel or reschedule trips under 30% occupancy |
| Driver habits | $102,000 | $102,000 | Rank drivers, find training needs, reward top performers |
| Maintenance surprises | $28,000 | $28,000 | Predictive maintenance, fewer breakdowns |
| Inefficient routes | $45,000 | $45,000 | Reduce delays, improve route profitability |
| **Total** | **$331,600** | **$271,600** | |

With an assumed first-year system cost of $111,200, the model gives a 244% ROI and a payback period of about 3.5 months.

## Features

**Manager dashboard**
- Morning view of what needs attention today
- KPIs: buses, passengers, revenue, fuel efficiency
- Urgent alerts: maintenance due, delays, driver issues
- Fleet status and savings opportunities with dollar amounts

**Business insights**
- Fuel waste: top wasters and annual cost per bus
- Empty-bus detection: trips under 30% occupancy
- Driver performance: rankings, training needs, bonus calculations
- Maintenance alerts: urgent queue, planned vs. breakdown cost
- Route optimisation: delays, profitability, alternatives

**Fleet management**
- Bus CRUD: create, read, update mileage, retire
- Maintenance scheduling and completion
- Status tracking: operating, delayed, maintenance, out of service

**Monitoring**
- Prometheus metrics at `/metrics` and fleet KPIs at `/api/fleet-kpis/prometheus`
- Three provisioned Grafana dashboards: fleet operations, bus and driver monitoring, cost and financial health
- Liveness, readiness and startup health endpoints

## Tech stack

| Layer | What is used |
|---|---|
| Backend | .NET 9, ASP.NET Core controllers, Entity Framework Core with Npgsql, MediatR, Swagger/OpenAPI, Serilog, prometheus-net |
| Domain | Domain-Driven Design: aggregates (Bus, Route, Driver, DailyOperation), value objects, domain events, repositories and unit of work |
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, TanStack React Query, Recharts, Axios, Zustand |
| Database | PostgreSQL 16 |
| Monitoring | Prometheus, Grafana 11 |
| Infrastructure | Docker, Docker Compose, Nginx reverse proxy, Kubernetes manifests (`k8s/base`), a Helm chart skeleton (`helm/`) |
| CI | GitHub Actions for the backend: build, unit tests, container image build and push, Trivy image scan |
| Data analysis | Python scripts (pandas, matplotlib) over US DOT monthly transportation statistics |
| Load testing | k6 |

## Quick start

### Prerequisites

- Docker and Docker Compose, or
- .NET 9 SDK, Node.js 18+ and a PostgreSQL 16 instance for local development

### Option 1: Docker Compose

```bash
docker-compose up -d      # or: make dev
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API (Swagger UI at the root) | http://localhost:5001 |
| Grafana | http://localhost:3001 |
| Prometheus | http://localhost:9090 |

The API applies EF Core migrations and seeds mock data on first start. To reseed by hand:

```bash
curl -X POST http://localhost:5001/api/seed/mock-data
```

### Option 2: Local development

Point the API at your PostgreSQL instance through the `ConnectionStrings__DefaultConnection` environment variable (a Npgsql connection string). Note that `appsettings.json` still contains a SQL Server-style connection string from before the migration, so set the variable rather than relying on the file.

```bash
# Backend
cd backend/FleetManagement.API
export ConnectionStrings__DefaultConnection="Host=localhost;Port=5432;Database=FleetManagement;Username=<user>;Password=<password>"
dotnet run                # http://localhost:5000, Swagger UI at the root in Development

# Frontend
cd frontend
npm install
npm run dev               # http://localhost:3000
```

The frontend reads the API address from `NEXT_PUBLIC_API_URL` (default `http://localhost:5000/api`).

### Tests

```bash
make test                 # or: cd backend && dotnet test
```

The test project currently covers the `BusNumber` value object.

## Architecture

### Domain-Driven Design (FleetManagement.Core)

```
FleetManagement.Core/
├── Aggregates/
│   ├── BusAggregate/         Bus (root), MaintenanceRecord, BusStatus, events
│   ├── DriverAggregate/      Driver, DriverShift
│   ├── RouteAggregate/       Route
│   └── OperationAggregate/   DailyOperation
├── ValueObjects/             BusNumber, Money, FuelEfficiency
├── DomainServices/           FleetOptimizationService
├── Common/                   AggregateRoot, Entity, ValueObject, Result
└── Interfaces/               IBusRepository, IRouteRepository, IOperationRepository, IUnitOfWork
```

### Layers

```
API (ASP.NET Core)           Controllers, DTOs, Swagger, metrics
        ↓
Core (domain)                Aggregates, value objects, domain events
        ↓
Infrastructure (EF Core)     DbContext, configurations, repositories, migrations, seeder
        ↓
PostgreSQL
```

### Frontend (Next.js App Router)

```
frontend/src/
├── app/            Dashboard (page.tsx), kpi-dashboard, comprehensive (fleet overview),
│                   monitoring, workshop (maintenance), analytics, insights,
│                   activity-logs, settings, help
├── components/     dashboard (KPI, alert and savings cards), layout (header, sidebar), ui
├── lib/            api-client.ts
└── types/          shared TypeScript types
```

## API

Full interactive documentation is served by Swagger UI. Main endpoints:

```http
# Dashboard
GET /api/dashboard/kpis
GET /api/dashboard/fleet-status
GET /api/dashboard/fuel-efficiency-trends?days=30
GET /api/dashboard/ridership-trends?days=30
GET /api/dashboard/cost-analysis?days=30
GET /api/dashboard/bus-performance?days=30

# Business insights
GET /api/businessinsights/fuel-wasters?days=30
GET /api/businessinsights/empty-buses?days=30
GET /api/businessinsights/driver-performance?days=30
GET /api/businessinsights/maintenance-alerts
GET /api/businessinsights/route-optimization?days=30
GET /api/businessinsights/roi-summary?days=30

# Fleet
GET    /api/bus
GET    /api/bus/{id}
GET    /api/bus/status/{status}
GET    /api/bus/maintenance/required
GET    /api/bus/statistics
POST   /api/bus
PUT    /api/bus/{id}/mileage
POST   /api/bus/{id}/maintenance/schedule
POST   /api/bus/{id}/maintenance/complete
POST   /api/bus/{id}/retire

# US DOT analytics
GET /api/analytics/us-dot-insights
GET /api/analytics/fuel-trends
GET /api/analytics/ridership-patterns
GET /api/analytics/cost-efficiency

# Operations
GET    /metrics
GET    /api/fleet-kpis
GET    /api/fleet-kpis/prometheus
GET    /health, /health/live, /health/ready, /health/startup
POST   /api/seed/mock-data
DELETE /api/seed/clear-data
```

See [API_BUSINESS_VALUE.md](API_BUSINESS_VALUE.md) for example responses.

## US DOT data analysis

The scenarios are grounded in the US DOT monthly transportation statistics (924 monthly records, in `docs/datafromus/`). The Python scripts in `database/scripts/` explore, clean and analyse the 2015–2023 bus transit subset and produce the charts below.

| Metric | 2015 | 2022 | Change |
|---|---|---|---|
| Diesel price | $2.71 | $5.00 | +85% |
| Bus ridership | 406M | 246M | −39% |
| Cost per passenger | $0.028 | $0.094 | +235% |
| Recovery vs. pre-COVID ridership | – | 62% | – |

![Fuel cost trends](database/data/analysis_output/fuel_cost_trends.png)
*Diesel prices rose 85% from 2015 to 2022, peaking at $5.75 in June 2022.*

![Ridership trends](database/data/analysis_output/ridership_trends.png)
*Ridership recovered to 62% of pre-pandemic levels.*

![Cost efficiency](database/data/analysis_output/cost_efficiency.png)
*Cost per passenger rose about fourfold.*

![Schedule optimisation](database/data/analysis_output/schedule_optimization.png)
*Highest ridership in October; lowest fuel prices December to February.*

Recommendations drawn from the analysis:

1. **Seasonal scheduling**: reduce frequency in July and August (lowest ridership).
2. **Fuel hedging**: lock prices for Q2–Q3, historically the most expensive quarters.
3. **Route optimisation**: concentrate service on high-ridership corridors.
4. **Electrification**: reduce long-term exposure to diesel price swings.

## Load testing

`scripts/load-test.js` is a k6 test that mixes Prometheus/Grafana scraping traffic with dashboard and analytics requests, ramping to 200 virtual users over 17 minutes with separate thresholds for steady state and peak.

A 17-minute run recorded by the author:

| Metric | Result |
|---|---|
| Requests | 266,038 (about 261 req/s) |
| Average response time | 70.25 ms |
| p95 / p99 | 253.13 ms / 417.4 ms |
| Slow requests | 2 of 266,038 |

```bash
k6 run scripts/load-test.js                          # full 17-minute test
k6 run --duration 30s --vus 20 scripts/load-test.js  # 30-second smoke test
```

The target defaults to `http://localhost:5001` and can be changed with `BASE_URL`. See [scripts/README.md](scripts/README.md) and [scripts/LOAD_TEST_CHEATSHEET.md](scripts/LOAD_TEST_CHEATSHEET.md).

## Documentation

- [QUICK_START.md](QUICK_START.md): getting started
- [FRONTEND_SETUP.md](FRONTEND_SETUP.md): frontend architecture
- [API_BUSINESS_VALUE.md](API_BUSINESS_VALUE.md): API and business value
- [DEPLOYMENT_VPS.md](DEPLOYMENT_VPS.md): VPS deployment with Docker Compose and Let's Encrypt
- [docs/DDD_ARCHITECTURE.md](docs/DDD_ARCHITECTURE.md): Domain-Driven Design
- [docs/REAL_WORLD_BUSINESS_CASE.md](docs/REAL_WORLD_BUSINESS_CASE.md): business case
- [helm/fleet-management/README.md](helm/fleet-management/README.md): Helm chart notes

## Roadmap

**Done**
- [x] Backend API with DDD
- [x] Business intelligence APIs
- [x] Frontend dashboard
- [x] Docker Compose deployment with PostgreSQL
- [x] Prometheus metrics and Grafana dashboards
- [x] k6 load test

**Next**
- [ ] Fleet map with GPS tracking
- [ ] Maintenance scheduling and driver management UI
- [ ] Real-time updates (SignalR)
- [ ] Authentication and authorisation
- [ ] Wider test coverage
- [ ] Complete Helm chart templates
- [ ] Multi-tenant support, audit logging, rate limiting

## License

MIT.

## Author

Harvad Li ([@bluehawana](https://github.com/bluehawana)). Thanks to the US Department of Transportation for the open transportation statistics.
