# 🏗 Yum! Brands – BYTE Platform Overview

**Source:** https://yumbrands.atlassian.net/wiki/spaces/reo/pages/4154720373/Yum+Brands+BYTE+Platform+Overview  
**Updated:** Jan 05  
**By:** Khatibur Rahman

---

The Byte platform is a unified, cloud-native ecosystem designed to support Yum! Brands' digital operations across POS, menu management, eCommerce, and in-store technologies. It is built on AWS using a master payer and sub-account structure, with workloads segmented by environment and function.

## Byte Ecosystem Diagram

![Byte Ecosystem Architecture](./byte_ecosystem_diagram.png)

## 1. Digital Ordering

- **eCommerce:** Front end (Maverick), Back end (eCom)
- **Kiosk**
- **Engage (TicTuk)**
- **Connect**

## 2. Smart Ops

- **Inventory & Labor (Tracks)**
- **Kitchen & Fleet (Dragontail)**
- **Edge**
- **Coach (SuperApp)**
- **Portal**
- **Menu**

## 3. Cloud Infrastructure & Deployment Topology

### Cloud Provider Distribution Strategy

Byte is primarily deployed on AWS (~98% of infrastructure). GCP and Azure are used only for tactical use cases (specific APIs or integrations). There is no intent for multi-cloud deployments for core workloads.

### Workload Placement Decisions

All core workloads (Commerce, POS, Menu, etc.) are hosted in distinct AWS accounts per environment. Active regions include:

- `us-east-1` (Virginia) - North America
- `eu-central-1` (Germany) - Europe/Africa
- `eu-west-1` (Ireland) - Europe/Africa
- `ap-southeast-1` (Singapore) - Q1 2026

Stacks are single-region scoped with secondary regions for DR (not active-active).

### What is a Stack?

A stack is a self-contained deployment named after notable scientists (e.g., Curie, Hopper). The older "Alpha" stack is slated to be retired and replaced by "Turing".

---

## Service Design Principles

1. **Domain-driven decomposition:** Services aligned with business domains (Menu, POS, etc.).
2. **API-first architecture:** Primarily GraphQL (Federated Graph) and REST for special cases.
3. **Event-driven communication:** Real-time events via Switchboard (MQTT/Webhooks).

### Key Services

- **ByteOS Core:** Foundational APIs and eventing.
- **Byte Connect:** Aggregates 3rd-party orders.
- **Admin Portal:** GUI for configurations.
- **Helium:** GUI for customer-facing eCom transactions.

---

## Microservice Boundaries & Runtime

- **Segmentation:** Deployed on Amazon EKS, segmented by functionality, hosting environment, and brand/market (via `org_id`).
- **Boundary Enforcement:** Security isolation via AWS Cognito/JWTs; Data ownership per service.
- **Runtime:** Container-first (EKS), GraphQL Federation for unified access.
- **Observability:** Centralized analytics in DataDog.

---

## Layered Architecture

### 🌐 Above Store Layer (BYTE OS)

- **BYTE COMMERCE:** E-commerce/app orders.
- **BYTE CONNECT:** 3rd-party aggregator integration.
- **BYTE PORTAL / MOBILE:** Internal tools.
- **BYTE GRAPH/SWITCHBOARD:** API and event streaming.

### 🏬 In-Store Layer (Edge)

- **Edge Server:** Local restaurant machine.
- **InStoreServer Middleware:** Connects local apps to cloud.
- **PointOfSale (POS):** Billing interface.
- **KIOSK / Kitchen & Delivery:** Customer and kitchen tools.

---

## Product Naming Conventions

| New Name | Previous Name |
| :--- | :--- |
| Byte-Commerce | Maverick / eCom |
| Byte-Engage | TicTuk |
| Byte-POS | Poseidon |
| Byte-Inventory & Labor | Tracks |
| Byte-Kitchen & Fleet | Dragontail |
| Byte-Coach | SuperApp / Hutbot |
| CraveAI-Agent Factory | Voice AI |

---

## AWS Infrastructure (Account Snapshot - August 2025)

| Account Name | Account ID |
| :--- | :--- |
| Audit | 037733267430 |
| Byte-Connect-Prod | 202533530239 |
| YC-Commerce-NA-Prod | 124434780317 |
| YCE-Curie-Prod | 668000065461 |
| YUM-Core-MasterPayer | 647841771138 |
| kf-prod (Dragontail) | 967337656102 |
| EPAM Project BOSS (Coach) | 755999982163 |
