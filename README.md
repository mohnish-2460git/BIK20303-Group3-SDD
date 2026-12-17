# SipTrack: Café Ordering, Inventory and Cost Management System

SipTrack is a web-based system for **Caffeine and Calories by Gastro Scholar**, a café that currently relies on basic POS logging, manual bank-transfer checks, paper stock records and separate spreadsheets. SipTrack replaces these with one system that links counter orders, real-time stock, supplier purchasing and financial reports.

This repository holds the **Software Design Document (SDD)**, the **design models** and the **working prototype** for the group project of **BIK20303 Software Design** (Semester I 2026/2027), Faculty of Computer Science and Information Technology (FSKTM), Universiti Tun Hussein Onn Malaysia (UTHM).

> **Academic project.** SipTrack is a university prototype built for coursework. It is not a commercial product and has not been tested in a live café.

---

## Contents

- [Project background](#project-background)
- [What is new in this version](#what-is-new-in-this-version)
- [Features](#features)
- [User roles](#user-roles)
- [Technology](#technology)
- [Repository structure](#repository-structure)
- [Setup](#setup)
- [Demo walkthrough](#demo-walkthrough)
- [Screenshots](#screenshots)
- [Known limitations](#known-limitations)
- [Design documents](#design-documents)
- [Team](#team)
- [References](#references)

---

## Project background

SipTrack started as a requirements project in two earlier subjects:

| Subject | Document |
|---|---|
| BIK10403 System Analysis and Design | System Requirement Specification, SipTrack System, v1.2 |
| BIK10803 Requirement Engineering | Software Requirements Specification, SipTrack: Cafe Ordering and Stock System, v1.1.1 |

For BIK20303 the group used these documents as the baseline, corrected their inconsistencies (names, data model, data flow diagrams) and added **two new major features**, each designed across the data, behavioral and component layers.

## What is new in this version

### 1. Order lifecycle with stock reservation and cancellation

Ingredients are **reserved** when an order is created, **committed** when payment succeeds, and **released** if the order is cancelled before preparation starts.

```
Pending -> Reserved -> Paid -> Preparing -> Ready -> Completed
              \          \
               +----------+--> Cancelled   (only before Preparing)
```

- Available stock = remaining stock minus reserved stock, so two orders cannot claim the same last item.
- Once an order reaches **Preparing**, it can no longer be cancelled in the system, because the ingredients are treated as used.
- The baseline deducted stock before payment was confirmed; this feature fixes that.

### 2. Automated purchase order and supplier restocking

When an ingredient's available stock reaches its safety threshold, the system creates a **draft purchase order** for the ingredient's supplier, in **whole packs** (for example 750 ml bottles). The order is then approved, sent and received.

```
Draft -> Approved -> Ordered -> Received      (Cancelled before Received)
```

- Receiving a delivery increases stock and recalculates the ingredient's **average cost**.
- The delivery total is recorded as an expense and appears in the financial report.
- Purchase order actions are written to an audit log.

## Features

- **Point of Sale:** menu with 12oz / 16oz sizes and add-ons, order summary, stock check before the order is created.
- **Active Orders:** take payment (Cash with change calculation, or QR with a reference code), then move the order through Preparing, Ready and Completed; cancel while allowed.
- **Inventory:** ingredient stock, safety thresholds and unit costs.
- **Menu management:** enable or disable items, add items with a recipe.
- **Purchase Orders:** approve, order and receive supplier deliveries.
- **Supplier Invoices:** read-only expense record created from received purchase orders.
- **Transactions:** history of all orders with filters.
- **Financial Reports:** revenue, expenses, net profit, margin, trends, top-selling items and payment breakdown.
- **Role-based access** for three staff roles.

## User roles

| Role in the design | Role name in the prototype | Main responsibilities |
|---|---|---|
| Cafe Employee | Barista | Takes orders and payments, updates order status |
| Cafe Admin | Manager | Manages stock, menu, suppliers and purchase orders |
| Cafe Owner | Owner | All Admin permissions, plus financial reports and oversight |

The Customer is an external actor who orders at the counter and does not log in.

## Technology

| Layer | Technology |
|---|---|
| Front end | HTML, CSS, JavaScript |
| Back end | PHP (MySQLi) |
| Database | MySQL / MariaDB |
| Local server | XAMPP (Apache + MySQL) |
| Design modelling | Visual Paradigm |
| UI prototype | The working PHP application in this repository |

## Repository structure

> Adjust this to match the final repository layout.

```
.
├── README.md
├── archive/
│   ├── SDD_Report.pdf          # Software Design Document
├── docs/
│   └──Software-Design-Document.md            
|   └──Architecture/
|        └─Class Diagram.png
|    └──Procedural Design/          
├── diagrams/         
└── Project Files
  
```

## Setup

You need [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP 7.4+ + MySQL stack).

1. **Copy the application** folder into XAMPP's `htdocs` directory and name it **`siptrack`**. The pages use paths that start with `/siptrack/`, so the folder name must match.
2. **Start Apache and MySQL** in the XAMPP Control Panel.
3. **Create the database.** Open phpMyAdmin (`http://localhost/phpmyadmin`), choose *Import*, and import `database/siptrack_db.sql`. This creates `siptrack_db` with its tables and sample data.
4. **Check the connection settings** in the application's `config.php` (host `localhost`, user `root`, empty password in a default XAMPP installation).
5. **Open** `http://localhost/siptrack/` and log in with a demo account below.

If dates on the dashboard look wrong, make sure `config.php` sets the timezone: `date_default_timezone_set('Asia/Kuala_Lumpur');`.

### Demo accounts

These accounts contain sample data for demonstration only.

| Role | Email | Password |
|---|---|---|
| Barista (Cafe Employee) | `barista@siptrack.com` | `[TODO: add demo password]` |
| Manager (Cafe Admin) | `manager@siptrack.com` | `[TODO: add demo password]` |
| Owner (Cafe Owner) | `owner@siptrack.com` | `[TODO: add demo password]` |

Do not reuse these credentials anywhere else.

## Demo walkthrough

Follow this order to see both upgrade features working.

1. **Log in as the Barista** and open *Point of Sale*. Add a Latte with an add-on, then press **Pay**. The order is created and the stock is **reserved**: remaining stock does not change, reserved stock goes up.
2. On *Active Orders*, enter the cash received (or a QR reference) and press **Pay**. The reservation is **committed**: remaining stock goes down and the order becomes Paid.
3. Press **Start Preparing**. The **Cancel** button is now disabled, because ingredients are treated as used.
4. Create another order and **cancel** it before preparation. The reserved stock is released.
5. **Log in as the Manager.** To trigger a purchase order, lower an ingredient's threshold in phpMyAdmin so the next sale crosses it, for example:
   ```sql
   UPDATE inventory_stock SET safety_threshold = 9900 WHERE ingredient_id = 'ING002';
   ```
   Pay an order that uses that ingredient. A **draft purchase order** appears under *Purchase Orders*.
6. **Approve**, **Mark as Ordered**, then **Receive Delivery** (enter packs delivered, price per pack and an invoice number). Stock and average cost update, and a row appears under *Supplier Invoices*.
7. **Log in as the Owner** and open *Financial Reports* to see revenue, expenses, net profit and margin.


## Known limitations

The prototype is intentionally limited in these ways. Each is also stated as an assumption in the SDD.

- Ordering is **counter-based only**; customers cannot order for themselves.
- Only **Cash and QR** payments are supported. The QR gateway and cash drawer are simulated.
- **Refunds** to customers are handled outside the system. Cancelling a paid order restores stock but does not refund money.
- Each order line supports **one add-on**, which uses one ingredient in a fixed quantity.
- **Pastries** are sold without ingredient tracking.
- A menu item added from the *Menu* screen can have **one main ingredient** in its recipe; further ingredients are added in the database.
- Each ingredient has **one preferred supplier** and a fixed pack size.
- Profit is calculated on a **cash basis**: expenses are the cost of ingredients purchased and received, not the cost of ingredients used.
- Only expenses from received purchase orders are included; rent, salaries and other operating costs are out of scope.
- Capacity figures in the data dictionary are estimates.

## Design documents

The SDD follows the adapted IEEE Std 1016 structure required by the course.

| Section | Content |
|---|---|
| 1.0 Introduction | Purpose, scope, the two new features, references, definitions |
| 2.0 System Overview | Description of the system and disclosed assumptions |
| 3.0 System Architecture | Architectural design, data flow diagrams, class, sequence and state diagrams, design rationale |
| 4.0 Data Design | Entity relationship diagram and data dictionary |
| 5.0 Component Design | Pseudocode for the core functions |
| 6.0 Human Interface Design | Screen images and the screen objects and actions table |
| 7.0 Requirements Matrix | Traceability from requirements to design components |

The diagrams were created in **Draw.io** and are in `/diagrams`.


## References

- Budgen, D. (2003). *Software design* (2nd ed.). Pearson Education.
- IEEE Std 1016, *Recommended Practice for Software Design Descriptions*.
- SipTrack System Requirement Specification, v1.2 (BIK10403), FSKTM, UTHM.
- SipTrack: Cafe Ordering and Stock System, Software Requirements Specification, v1.1.1 (BIK10803), FSKTM, UTHM.

## License

This project was created for educational purposes at UTHM. 
