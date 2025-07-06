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

To-Be Data Flow:
![Future Pipeline](https://github.com/dekeyrej/ecosystem-map/blob/main/diagrams/to-be_data_flow.svg)

To-Be Sequence Diagram:
```mermaid
sequenceDiagram
    participant Microservice
    participant Redis  as Redis 🧠
    participant Redis Snapshot as ⬆️ Redis Snapshot
    participant KV Updater as 🔁 KV Updater
    participant APIserver as 🖥️ APIserver
    participant Web/Matrix Client as 🌐 Web/Matrix Client
    Redis Snapshot->>+Redis: Load Snapshot
    APIserver->>+Redis: Read KV state (startup only)
    KV Updater->>+Redis: SUBSCRIBE 'update:{rich}'
    APIserver->>+Redis: SUBSCRIBE 'update:{rich}'
    APIserver->>+Web/Matrix Client: READ State
    Web/Matrix Client->>+APIserver: REQUEST SSE
    Microservice->>+Redis: PUBLISH 'update:{rich}'
    Redis->>+KV Updater: REPUBLISH 'update:{rich}'
    note over APIserver,Web/Matrix Client: SSE stream remains open until disconnect
    KV Updater->>+Redis: WRITE KV Update
    Redis->>+Redis Snapshot: WRITE Snapshot
    Redis->>+APIserver: REPUBLISH 'update:{rich}'
    APIserver->>+Web/Matrix Client: SEND SSE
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

## Project Plan:
```mermaid
---
config:
  kanban:
---
kanban
  [Todo]
    id10[WebDisplay: Swicth to a shared eventSource for SSE]@{priority: "High"}
    id11[WebDisplay: Process updates from SSE]@{priority: "High"}
  [In progress]
    id12[MatrixClient: Process Startup from NodeAPI]@{priority: "High"}
    id13[MatrixClient: Subscribe to SSE/Process Updates via SSE]@{priority: "High"}
    id14[MatrixClient: Remove DataSource]@{priority: "Low"}
    id15[MatrixClient: Remove Redis connection]@{priority: "Low"}
  [Ready for unit test]
    id1[ServerPage: Publish full message via Redis]@{priority: "High"}
    id2[ServerPage: Remove DataSource]@{priority: "Medium"}
    id3[ServerPage: Read update period from YAML deployment environment]@{priority: "Low"}
    id4[ServerPage: Read Health Check port number from secrets]@{priority: "Low"}
    id5[KV Updater: Create new app to subscribe to updates, and post to KV]@{priority: "High"}
    id6[NodeAPI: Read State from KV]@{priority: "High"}
    id7[NodeAPI: Read full message, update internal state]@{priority: "High"}
    id8[NodeAPI: Send full message via SSE]@{priority: "High"}
    id9[NodeAPI: Remove PostgreSQL handler]@{priority: "Low"}
    id16[DisplayPage: Remove DataSource]@{priority: "Low"}
  [Ready for test cluster deployment]
  [Done]
    id0[Prototype Pub Full message, Receive Full message, write KV, read KV]@{priority: "High"}
```