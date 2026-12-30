# GTS (Gestiona Tus Sueños) — Production SaaS Management Platform (Case Study)

> **Live Production App:** [migts.com.ar](https://migts.com.ar)  
> **Repository Notice:** Because GTS is an active commercial SaaS platform, the source code is kept private to protect intellectual property and production security. This repository documents the system architecture, core modules, integrations, and Linux deployment.

---

## Overview

**GTS** is a full-stack web ERP and business management platform built for small businesses and entrepreneurs in Argentina. It centralizes daily operations—cash flow analytics, inventory control, HR permissions, recurring expenses, and official electronic invoicing—inside a fast, mobile-responsive interface.

---

## System Architecture

```mermaid
flowchart TB
    Client["Web & Mobile Clients"] -->|"HTTPS / TLS"| Nginx["Nginx Reverse Proxy<br/>SSL via Certbot"]
    Nginx --> Gunicorn["Gunicorn WSGI Server"]
    Gunicorn --> Django["Django Application<br/>Modular Business Logic"]
    Django --> PG[("PostgreSQL Database<br/>Daily Automated Backups")]
    Django <-->|"REST API & Webhooks"| MP["Mercado Pago<br/>Subscriptions & Payments"]
    Django <-->|"SOAP / WSAA & WSFE"| ARCA["ARCA / ex-AFIP<br/>Electronic Invoicing"]
```

---

## Core Modules & Engineering Highlights

* **Financial Tracking & Analytics:** Multi-view cash flow dashboard with interactive charts, automated recurring expenses/income, VAT (IVA) tracking, and one-click Excel report exports.
* **Official Electronic Invoicing (ARCA / ex-AFIP):** End-to-end fiscal invoicing supporting A, B, and C invoice types, plus Credit Notes for automated annulment of erroneous invoices.
* **Inventory & Service Catalog:** Real-time stock management with SKU and barcode lookup, cleanly separating physical unit products and service workflows.
* **Team Management & RBAC:** Employee records, salary advances, document storage, and role-based access control to restrict sensitive financial modules.
* **SaaS Billing & Subscription Lifecycle:** Integrated with **Mercado Pago** for plan subscriptions, promotional codes, Basic vs. Pro feature gating, upgrades, renewals, and automated grace periods.
* **In-App Support:** Automated help assistant combined with scheduled live support chat directly inside the dashboard.
* **Responsive UX:** Mobile- and tablet-first layouts built for business owners managing sales from the shop floor.

---

## Screenshots

<!-- Upload screenshots to `screenshots/` using demo data and uncomment the lines below -->
<!--
### Dashboard & Cash Flow Analytics
![Dashboard](screenshots/Dashboard.png)

### Inventory & Electronic Invoicing
![Invoicing](screenshots/Invoicing.png)

### Mobile Responsive View
![Mobile View](screenshots/Mobile.png)
-->

*Demo screenshots coming soon — live platform available at [migts.com.ar](https://migts.com.ar).*

---

## Tech Stack & Production Infrastructure

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3, Django, PostgreSQL |
| **Frontend** | HTML5, CSS3, JavaScript (Responsive UI) |
| **External Integrations** | Mercado Pago API, ARCA (ex-AFIP) Electronic Invoicing |
| **Infrastructure & Ops** | Linux VPS (Debian 13), Gunicorn, Nginx, Certbot (Let's Encrypt SSL), automated daily PostgreSQL backups |

---

## Author

Built and operated by **Franco Mamani** — Python/Django Backend Developer & Linux Systems Administrator.
