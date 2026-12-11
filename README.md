# GroupCart — Shop Together. Save Together.

GroupCart is a full-stack neighbourhood-based grocery group-ordering platform where nearby residents in **gated and non-gated communities** combine grocery orders from participating local stores to unlock store minimum order targets and share delivery expenses fairly.

---

## Technology Stack

- **Frontend:** React 18, TypeScript, Tailwind CSS, Lucide React icons, Axios, React Router, Vite
- **Backend:** Java 21 (source/target 17+), Spring Boot 3.4.3, Spring Web, Spring Data JPA, Spring Security (BCrypt + Stateless JWT), Hibernate 6, Jakarta Validation, Maven
- **Database:** MySQL 8.x (15 relational InnoDB tables with `PESSIMISTIC_WRITE` row-level locking)

> **Important Business & Simulation Rules**  
> - **No automatic free delivery claims:** Minimum order targets and delivery savings depend strictly on configured participating store and partner fees.  
> - **Privacy protection:** Fellow group members see only masked display names (e.g., `Rohan V.`) and order totals—never phone numbers, flat/house addresses, or private basket items.  
> - **Simulated integrations:** Payment authorization, refunds, and delivery milestones are simulated locally (`"simulated": true`) for prototype demonstration.

---

## Key Features Implemented

- **Brand & Responsive UI:** `#16A34A` / `#15803D` emerald and `#F8FAF7` / `#FFFFFF` clean grocery design with custom hero photography, mobile bottom navigation bar, and Indian Rupee (`₹`) pricing across 8 categories.
- **Gated & Non-Gated Communities:** Registration and address management tailored for gated complexes (Community name, Block/Tower, Flat number) and non-gated streets (Locality, Street, House address).
- **Customer Dashboard (`/dashboard`):** Summary metrics, neighbourhood search, category shortcuts, active groups, orders, cart snapshot, and notifications.
- **Option A — Automatic Group Ordering ("Find Nearby Group"):** Matches compatible neighbourhood/zone, store, delivery method, pickup point, open capacity, and closing window under MySQL `SELECT ... FOR UPDATE` transactions, prioritizing groups closest to their minimum target (e.g., `₹180 / ₹200` -> `₹230` target unlocked!).
- **Option B — Browse & Join Existing Groups:** Filterable pools, live 5s progress polling, and `"Minimum order target reached!"` transition to confirmation stage.
- **Configurable Delivery Cost Allocation:** Supports **Equal sharing**, **Proportional sharing**, and **Admin-configured sharing** across **Common Pickup Point** or **Individual Doorstep Delivery**.
- **10-Step Order Tracking & Payment Sandbox:** Tracks Group created -> Group target reached -> Customer confirmation -> Payment completed -> Consolidated order submitted -> Order accepted -> Packing -> Dispatched -> Ready for pickup / Out for delivery -> Completed, with simulated payment failure & retry plus admin-issued refunds.
- **Protected Admin Dashboard (`/admin`):** User management, Product add/edit/remove (INR price & stock updates reflect live), Store threshold & delivery rules, Group order status & allocation controls, Pickup hubs, Payment/Refund management, and Reports.

---

## Sample Test Accounts

| Role | Email | Password | Community |
|---|---|---|---|
| **Admin** | `admin@groupcart.local` | `Admin@123` | Greenwood Residency |
| **Customer** | `ananya@groupcart.local` | `Password@123` | Greenwood Residency (`Gated`, Indiranagar East Zone) |
| **Customer** | `rohan@groupcart.local` | `Password@123` | Greenwood Residency (`Gated`, Indiranagar East Zone) |
| **Customer** | `karthik@groupcart.local` | `Password@123` | Prestige Palm Meadows (`Gated`, Indiranagar East Zone) |
| **Customer** | `priya.m@groupcart.local` | `Password@123` | 12th Main HAL Layout (`Non-Gated`, Indiranagar East Zone) |
| **Customer** | `vikram@groupcart.local` | `Password@123` | Koramangala 4th Block (`Non-Gated`, Koramangala South Zone) |

---

## Setup & Execution Instructions

### 1. Start & Initialize MySQL 8.x

```powershell
# Start MySQL (if using portable local binary):
.\scripts\start-mysql.ps1

# Create 'groupcart' database & user and load schema.sql + seed.sql:
.\scripts\init-db.ps1
```

### 2. Start Java Spring Boot Backend (`http://localhost:8080`)

```powershell
.\scripts\start-backend.ps1
# Or: cd backend && mvn spring-boot:run
```

### 3. Start React TypeScript Frontend (`http://localhost:5173`)

```powershell
.\scripts\start-frontend.ps1
# Or: cd frontend && npm install && npm run dev
```

### 4. Run Automated Tests & Builds

```powershell
# Backend integration + concurrency tests (JUnit 5 + MockMvc):
cd backend
mvn test

# Frontend TypeScript check + production Vite bundle:
cd frontend
npm run build
```

See [docs/API.md](docs/API.md) for full REST endpoint specifications.
