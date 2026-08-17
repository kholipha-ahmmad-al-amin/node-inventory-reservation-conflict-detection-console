# Node.js Inventory Reservation Conflict Detection Console

## The Problem

Inventory reservation conflicts cause overselling when independent requests consume the same available quantity without a centralized decision and cancellation release path.

## The Solution

This Node.js console registers stock, confirms reservations only when capacity exists, rejects overlapping requests, prevents duplicate reservation identifiers, and releases stock when reservations are canceled.

## Live Demo & Tech Stack

| Layer | Technologies |
|---|---|
| Runtime | Node.js 20 and CommonJS |
| Inventory | Stock quantity and available quantity |
| Reservation | Confirmation, conflict rejection, cancellation release |
| Operations | Node health endpoint and LAN binding |
| Quality | Node test runner and GitHub Actions |

## Local Setup & Run Instructions

```bash
npm test
./start-lan.sh
```

The service binds to `0.0.0.0:8870`. Production deployment should add durable inventory storage, transactional locking, order identity, reservation expiry, and authenticated operations.

## System Documentation (Mermaid.js)

### System Architecture Diagram
```mermaid
flowchart LR
 Order[Order service] --> API[Reservation API]
 API --> Stock[(Stock registry)]
 API --> Check[Conflict checker]
 Check --> Reservation[(Reservation registry)]
 Reservation --> Fulfillment[Fulfillment workflow]
 API --> Release[Cancellation release]
```

### Entity-Relationship Diagram (ERD)
```mermaid
erDiagram
 SKU ||--o{ RESERVATION : receives
 ORDER ||--o{ RESERVATION : requests
 SKU { string sku int quantity int available }
 ORDER { string id string customer }
 RESERVATION { string id string order_id string sku int quantity string status }
```

### Data Flow Diagram
```mermaid
flowchart TB
 Request[Reservation request] --> Stock[Load available stock]
 Stock --> Conflict[Detect capacity conflict]
 Conflict --> Confirm[Confirm reservation]
 Conflict --> Reject[Reject conflict]
 Confirm --> Fulfill[Send fulfillment state]
 Cancel[Cancellation] --> Release[Return quantity]
```

### Use Case Diagram
```mermaid
flowchart LR
 Order((Order service)) --> Request[Request reservation]
 Warehouse((Warehouse operator)) --> Confirm[Confirm fulfillment]
 Customer((Customer)) --> Cancel[Cancel order]
 Manager((Inventory manager)) --> Summary[Review reservations]
 Request --> Console[Reservation console]
 Confirm --> Console
 Cancel --> Console
 Summary --> Console
```

### Sequence Diagram for the Core User Interaction Loop
```mermaid
sequenceDiagram
 participant O as Order service
 participant A as Reservation API
 participant S as Stock registry
 participant R as Reservation store
 O->>A: Submit reservation request
 A->>S: Check available quantity
 alt capacity available
  A->>R: Store confirmed reservation
  A-->>O: Return confirmation
 else conflict
  A-->>O: Return conflict state
 end
 O->>A: Submit cancellation
 A->>S: Release reserved quantity
```

## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist.

Founder and CEO of EquiSaaS BD.

Principal Consultant at AR IT Consultancy.

Full Stack Developer and SaaS Product Builder.

### Official links

- Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
- GitHub: https://github.com/kholipha-ahmmad-al-amin
- LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
- X: https://x.com/al_amin5519
- Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
- Instagram: https://www.instagram.com/kholipha-ahmmad-al-amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.
