# Rajalakshmi Digital Transformations (RDT)

Welcome to the official GitHub organization of **Rajalakshmi Digital Transformations** — the central home for building, deploying, and maintaining digital products and campus automation platforms at **Rajalakshmi Institute of Technology (RIT), Chennai**.

---

## Our Mission

We design and ship reliable, secure, and user-friendly software that streamlines campus operations, enhances student and faculty experiences, and modernizes institutional workflows.

---

## What Lives Here

This organization manages all official repositories across our web applications, backend APIs, POS systems, automation bots, and infrastructure tooling:

- **RIT Canteen Platform**
  - **Customer Ordering Site:** Mobile-first web app for browsing stalls, placing orders, paying online via Razorpay, tracking live order status, and collecting food with QR pickup passes.
  - **Backend, Admin & Counter POS:** Spring Boot + PostgreSQL core API, administrative dashboard (inventory, stalls, customer management, profile approvals, analytics), and counter POS interface.
- **Campus Platforms & Services**
  - **RIT Nexus** — Core campus platform backend and services.
  - **RIT Event Hub** — Campus event management and participation platform.
  - **RIT Pathwise** — Academic and career guidance platform (frontend & backend).
  - **RIT-IMS-API** — Institutional Management System API services.
  - **RITz WhatsApp Bot** — Automated WhatsApp notification and assistant service.
  - **FrisscoApex** — Digital platform and operational tooling.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, Framer Motion |
| **Backend** | Java 17+, Spring Boot, Maven, Node.js |
| **Database** | PostgreSQL |
| **Auth & Payments** | Google Identity Services (ID Tokens), JWT (`HttpOnly` Cookies), Razorpay |
| **Infrastructure** | Linux VPS, Systemd, Nginx, GitHub Webhooks |

---

## Engineering & Security Standards

All repositories under this organization follow core practices:

1. **No Secrets in Source Control:** API keys, database passwords, JWT signing keys, and payment secrets must be provided strictly via environment variables or secret managers — never committed to Git.
2. **Server-Side Verification:** Identity, pricing, permissions, and token expiration are always verified on the backend.
3. **Clean Branching & Review:** Changes should be built and verified locally before merging to `main` and deploying to production.
4. **Dependency Hygiene:** Regularly run dependency audits (`npm audit`, Maven updates) and remove unused packages.

---

## Contact

Built and maintained by **Rajalakshmi Digital Transformations**  
**Rajalakshmi Institute of Technology, Chennai**
