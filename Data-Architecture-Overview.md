# 🧭 “Data Flow at a Glance”

## 🎯 Purpose
A high-level overview of how data flows through my ecosystem: ingestion, storage, notification, and display—covering both infrastructure and design principles.

## 🔗 Related Repositories
- microservices : Collection of Python containers that fetch and publish live AQI, Weather, Moon, Family Event, Google Calendar, GitHub, MLB, and NFL data.
- nodeapiserver : Acts as the central API hub and Redis event listener.
- nodewebdisplay : Front-end visual dashboard, now SSE-enabled for real-time updates.

## 📡 Real-Time Pipeline
```
[Microservice]
    ↓  (API fetch)
  [Postgres ← Update()]
    ↓  (Redis pub)
[Redis PUBLISH "update:<app>"]
    ↓
[nodeapiserver (UListener)]
    ↓
[SSE → Webdisplay component]
    ↓
React component fetches & re-renders
```
As-Is Data Flow:
![Current Pipeline](https://github.com/dekeyrej/ecosystem-map/blob/main/diagrams/as-is_data_flow.svg)

To-be Data Flow:
![Future Pipeline](https://github.com/dekeyrej/ecosystem-map/blob/main/diagrams/to-be_data_flow.svg)

To-Be Data Flow:
```mermaid
flowchart LR
    A(Microservice) -->|PUBLISH 'rich'| B(Redis)
    B -->|SUBSCRIBE 'rich'| C(KV Updater)
    C -->|UPDATE KV state| B
    B -->|SUBSCRIBE 'rich'| D(nodeapiserver)
    D -->|READ KV state| B
    D -->|'rich' SSE| E(webdisplay)
    D -->|'rich' SSE| F(matrixclient)
    style A fill:#06f
    style B fill:#f00
    style C fill:#aa9
    style D fill:#0f0
    style E fill:#0af
    style F fill:#999
```



## 🧩 Tech Stack Highlights
- React + Bootstrap + Custom modules
- Redis pub/sub messaging for push efficiency
- Server-Sent Events (SSE) for display sync
- Kubernetes-deployed services, each containerized
- GitHub Actions CI/CD with automated image builds

## 🚀 Design Goals
- 🔒 Security-first: internal state (Postgres) only accessed from inside the cluster
- 🔔 Decoupled updates: Redis notifies without blocking
- ♻️ Resilient render: display updates gracefully if data is delayed or unavailable
- 🎨 Expression-ready: dashboard supports curated, modular content including Moon phases, AQI, game stats, and more