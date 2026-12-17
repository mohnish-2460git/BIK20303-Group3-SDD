# Software Design Document (SDD) — SipTrack

**Organization / Team:** ByteCraft  
**Course:** BIK20303  
**Section:** 2  
**Date:** 14/11/2026  

## Team Members
| Name | Matric No. |
|---|---|
| Mohnish A/L Mohan | CI250072 |
| Izara Binti Ismail | AI250129 |
| Elysa Cassandra Donald | AI250078 |
| Nurain Fatihah Binti Mohd Irman | AI250197 |

---

## 1.0 Introduction

### 1.1 Purpose
SipTrack is a centralized web-based platform designed to modernize the operational workflow of **Caffeine and Calories by Gastro Scholar**. It transitions Cafe Employees, Cafe Admin, and Cafe Owner from fragmented manual processes (basic POS logging, paper-based stock ledgers, and manual spreadsheets) into a unified digital system.

This SDD upgrades the baseline SipTrack system with two features:
1. **Order lifecycle with stock reservation and cancellation:** Ingredients are reserved when an order is created, committed when payment succeeds, and released if the order is cancelled before preparation starts.
2. **Automated purchase order and supplier restocking:** When an ingredient falls below its safety threshold, the system generates a Draft purchase order, tracks it through approval and delivery, and updates stock quantity and average unit cost on receipt.

### 1.2 Scope
* **Goals:** Eliminate manual errors, centralize cafe operations, and improve counter checkout and inventory efficiency.
* **Objectives:**
  1. Implement the order lifecycle (`Pending → Reserved → Paid → Preparing → Ready → Completed` or `Cancelled` before `Preparing`).
  2. Link every menu item recipe and add-on to the inventory database for automatic stock deduction.
  3. Automate draft Purchase Order generation and supplier restocking when available stock falls below safety thresholds.
  4. Generate audit-ready daily operational summaries and monthly financial reports.

### 1.3 Reference Material
1. *System Requirement Specification: SipTrack System*, v1.2, 15 June 2026, BIK10403 System Analysis and Design, FSKTM, UTHM.
2. *IEEE Std 1016: Recommended Practice for Software Design Descriptions*.
3. Budgen, D. (2003). *Software design* (2nd ed.). Pearson Education.

---

## 2.0 System Overview

SipTrack uses a **three-layer web architecture**:
* **Presentation Layer (UI):** Role-based web screens (`S01`–`S10`) for Barista / Cafe Employee, Manager / Cafe Admin, and Owner.
* **Business Logic Layer:** `OrderManager`, `InventoryManager`, `PurchasingManager`, and `ReportManager`.
* **Data Layer:** A single shared relational database storing users, roles, menu items, recipes, add-ons, orders, payments, stock reservations, ingredients, suppliers, purchase orders, and audit logs.

### User Roles
* **Cafe Employee:** Enters customer orders, collects Cash or QR payments, updates order status (`Preparing`, `Ready`, `Completed`), prints receipts, and cancels orders before preparation starts.
* **Cafe Admin:** Manages ingredients, menu items, recipes, add-ons, suppliers, purchase orders, and employee accounts; views low-stock alerts and daily operational reports.
* **Cafe Owner:** Has all Cafe Admin permissions plus full profit/expense reports, audit-ready exports, audit log review, and Admin account management.

### Key Assumptions
* Cup sizes are `12oz` and `16oz` (pastries use `N/A`).
* Insufficient stock blocks the order and displays a warning rather than reserving stock.
* Automated low-stock restocking maintains **one Draft PO per supplier** under a `System` user account.
* Cancelling an order is only allowed in `Pending`, `Reserved`, or `Paid` status.

---

## 3.0 System Architecture

### 3.1 Architectural Style & Design Rationale
SipTrack is implemented as a **three-layer modular monolith** using call-and-return interactions within the logic layer and a shared relational database:
* **Low Coupling (Data Coupling):** Modules communicate only through explicit data flows defined in the DFDs; stock is mutated strictly via reserve, commit, release, and restore operations.
* **High Cohesion:** Each manager class owns a single operational responsibility.
* **Information Hiding:** UI screens never query the database directly.

*(Alternatives not chosen: Microservice Architecture adds unnecessary network and deployment complexity for a single-campus cafe; Unstructured Monolith makes debugging and maintenance difficult.)*

### 3.2 Package & System Diagrams
![Package Diagram](./Architecture/Package-Diagram.png)

Other exported Visual Paradigm diagrams are stored in [`../diagrams/`](../diagrams/):
* **DFDs:** Level-0 SipTrack System; Level-1 Manage Order & Payment; Level-1 Manage Inventory, Menu & Notification; Level-1 Report Generation Module.
* **Sequence Diagrams:** `SD1.1 Verify Stock`, `SD1.2 Manage Payment`, `SD1.3 Update Order Status`, `SD2.1 Deduct Stock Automatically`, `SD2.2 Manage Stock and Menu Information`, `SD3.1 Low-Stock Alert and Purchase Order`, `SD3.2 Receive Delivery`, `SD4 Manage Financial Report`.
* **Class Diagram:** `OrderManager`, `InventoryManager`, `PurchasingManager`, `ReportManager`, and entity classes.

---

## 4.0 Data Design

The database consists of **15 relational tables**. The Entity-Relationship Diagram (ERD) is stored in [`../diagrams/`](../diagrams/).

| Table | Primary Key | Purpose |
|---|---|---|
| `USER` | `userID` | Stores staff login credentials, roles, and account status. |
| `ROLE` | `roleID` | Defines `Cafe Employee`, `Cafe Admin`, and `Cafe Owner`. |
| `MENU_ITEM` | `menuItemID` | Stores beverages/pastries, `price12oz`, `price16oz`, and availability. |
| `RECIPE` | `recipeID` | Maps each menu item & cup size to required ingredients. |
| `CUSTOMER_ORDER` | `orderID` | Tracks order date, total amount, status, and employee. |
| `ORDER_ITEM` | `orderItemID` | Line items (cup size, quantity, unit price) per order. |
| `ADD_ON` | `addOnID` | Optional extras linked to a single ingredient and fixed quantity. |
| `ORDER_ITEM_ADD_ON` | `(orderItemID, addOnID)` | Composite-key table linking add-ons to order lines. |
| `PAYMENT` | `paymentID` | Cash or QR payment records, change given, and QR reference (1–16 chars). |
| `INGREDIENT` | `ingredientID` | Tracks `remainingQty`, `reservedQty`, `safetyThreshold`, and `avgUnitCost`. |
| `STOCK_RESERVATION` | `reservationID` | Tracks `Active`, `Committed`, or `Released` ingredient holds per order. |
| `SUPPLIER` | `supplierID` | Supplier contact details. |
| `PURCHASE_ORDER` | `poID` | PO lifecycle (`Draft`, `Approved`, `Ordered`, `Received`, `Cancelled`). |
| `PO_ITEM` | `poItemID` | Ordered/received quantities and unit costs per PO. |
| `AUDIT_LOG` | `logID` | Permanent record of report exports, stock changes, and cancelled orders. |

---

## 5.0 Component Design (PDL)

Detailed pseudocode (Program Design Language) for all four modules is located in:
* **[Procedural Design (PDL.md)](./Procedural-Design/PDL.md)**

Summary of procedures covered:
* **Order Management & Payment:** `VerifyAndReserveOrder`, `ProcessOrderPayment`, `UpdateOrderStatus`
* **Inventory & Menu Management:** `DeductStockAutomatically`, `MaintainStockAndMenuData`
* **Notification & Purchase Order:** `CheckLowStockAndGeneratePO`, `ReceiveSupplierDelivery`
* **Financial Reporting:** `ManageFinancialReport`

---

## 6.0 Human Interface Design

SipTrack uses a warm-toned cafe UI with a persistent left-hand navigation sidebar and card-based workspace mapped across 10 screens:

| Screen ID | File | Description |
|---|---|---|
| `S01` | `index.php` | Role-based Login Page |
| `S02` | `dashboard.php` | KPI cards, 7-day revenue chart, and low-stock alerts |
| `S03` | `pos.php` | Point of Sale terminal (category tabs, size/add-on modal, cart) |
| `S04` | `orders.php` | Active Orders queue (Cash/QR payment, status updates, Cancel safeguard) |
| `S05` | `transactions.php` | Filterable sales transaction history |
| `S06` | `inventory.php` | Real-time ingredient stock monitoring and status badges |
| `S07` | `purchase_orders.php` | Draft PO approval, ordering, delivery receiving, and invoice logging |
| `S08` | `menu.php` | Menu items, pricing, recipes, and availability toggles |
| `S09` | `suppliers.php` | Supplier invoices and expense totals |
| `S10` | `reports.php` | Financial reports (Revenue, Expenses, Net Profit, Margin, PDF export) |

---

## 7.0 Requirements Traceability Matrix

| Req. ID | Requirement | DFD Process | Database Tables | UI Screen |
|---|---|---|---|---|
| `REQ-01` | User Login & Access Control | 1.1 | `USER`, `ROLE` | `S01`, `S02` |
| `REQ-02` | Take Order & Calculate Total | 1.1, 1.3 | `CUSTOMER_ORDER`, `ORDER_ITEM`, `ORDER_ITEM_ADD_ON`, `MENU_ITEM`, `ADD_ON` | `S03` |
| `REQ-03` | Check & Reserve Stock (Upgrade 1) | 1.2 | `STOCK_RESERVATION`, `INGREDIENT`, `RECIPE`, `ADD_ON` | `S03` |
| `REQ-04` | Process Payment & Print Receipt | 1.4, 1.5 | `PAYMENT`, `CUSTOMER_ORDER` | `S04` |
| `REQ-05` | Order Status & Cancellation (Upgrade 1) | 1.6 | `CUSTOMER_ORDER`, `STOCK_RESERVATION`, `INGREDIENT` | `S04`, `S06` |
| `REQ-06` | Auto-Deduct Stock | 2.1, 2.2 | `INGREDIENT`, `STOCK_RESERVATION`, `RECIPE`, `ADD_ON` | `S06`, `S08` |
| `REQ-07` | Manage Stock, Menu & Recipes | 2.3 | `INGREDIENT`, `MENU_ITEM`, `RECIPE`, `ADD_ON` | `S06`, `S08` |
| `REQ-08` | Low-Stock Alert (Upgrade 2) | 3.1 | `INGREDIENT` | `S02`, `S06` |
| `REQ-09` | Auto-Create & Approve PO (Upgrade 2) | 3.2 | `PURCHASE_ORDER`, `PO_ITEM`, `SUPPLIER`, `INGREDIENT`, `USER` | `S07` |
| `REQ-10` | Receive Delivery & Update Cost (Upgrade 2) | 3.3 | `PURCHASE_ORDER`, `PO_ITEM`, `INGREDIENT` | `S07`, `S09` |
| `REQ-11` | Daily Sales Report | 4.1 | `CUSTOMER_ORDER`, `PAYMENT` | `S05`, `S10` |
| `REQ-12` | Monthly Profit & Expense Report | 4.2 | `PAYMENT`, `PURCHASE_ORDER`, `PO_ITEM` | `S10` |
| `REQ-13` | Export Reports & Save Audit Log | 4.3 | `AUDIT_LOG` | `S10` |

---

## 8.0 Archive & Project Files
* **Original SDD Report (PDF/DOCX):** [`../archive/`](../archive/)
* **Exported Visual Paradigm Diagrams:** [`../diagrams/`](../diagrams/)
* **Visual Paradigm Source Files:** [`../project-files/`](../project-files/)