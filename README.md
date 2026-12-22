# ⚖️ LegalEase Enterprise Client — Premium B2C SaaS Legal Platform

🔗 **Live Site:** https://legalease-client-side.vercel.app

## 📌 Overview

LegalEase is a responsive legal-services web application where clients can browse lawyers, send hiring requests and pay consultation fees, lawyers can manage requests and profiles, and admins can manage users and view analytics. This repository contains the Next.js client; it talks to a separate Express.js / MongoDB server API.

[![Next.js](https://img.shields.io/badge/Next.js-16.x-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.x-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Stripe](https://img.shields.io/badge/Payments-Stripe-008CDD?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)
[![Vercel](https://img.shields.io/badge/Deployment-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](http://makeapullrequest.com)

> **LegalEase Client** is a **highly performant, secure, and incredibly scalable** frontend ecosystem for the LegalEase SaaS Platform. Built using the cutting-edge Next.js App Router, React 19, and Tailwind CSS v4, it delivers a seamless, responsive, and multi-role user experience for Clients, Lawyers, and Platform Administrators. It acts as the central nervous system, bridging user interaction with the LegalEase Enterprise Backend API to orchestrate complex legal hiring workflows, secure Stripe payments, and real-time administrative analytics.

---

## 📑 Table of Contents
- [✨ Core Enterprise SaaS Features](#-core-enterprise-saas-features)
- [🧬 System Architecture & Client-Server Topology](#-system-architecture--client-server-topology)
- [🛠️ High-End Technical Stack](#-high-end-technical-stack)
- [📂 Enterprise Project Architecture](#-enterprise-project-architecture)
- [🚀 Quick Start & Development Environment](#-quick-start--development-environment)
- [🔐 Advanced Environment Configuration](#-advanced-environment-configuration)
- [💳 Secure Payment Integration Lifecycle](#-secure-payment-integration-lifecycle)
- [🎨 Premium UI/UX & Performance Optimization](#-premium-uiux--performance-optimization)
- [🛡️ Enterprise Security & Error Boundaries](#-enterprise-security--error-boundaries)
- [📊 Admin Analytics & Data Visualization](#-admin-analytics--data-visualization)
- [☁️ Vercel Deployment & CI/CD Pipeline](#-vercel-deployment--cicd-pipeline)
- [🏗️ Contribution, Branching & Commit Strategy](#-contribution-branching--commit-strategy)
- [👤 Author & Maintainer](#-author--maintainer)

---

## ✨ Core Enterprise SaaS Features

✅ **Role-Based Dynamic Navigation (RBAC):** `Navbar` and `Sidebar` components automatically reconfigure visible links and dropdowns based on the authenticated user's role (`admin`, `lawyer`, `user`).
✅ **Smart Authentication UI:** Fully integrated Email/Password forms alongside Google OAuth (`@react-oauth/google`), utilizing JWT for stateless session management.
✅ **Figma-Grade Payment Checkout:** A deeply polished, dark-mode Stripe Checkout UI that seamlessly transitions between Lawyer publishing fees (`$10,000`) and Client consultation fees.
✅ **Advanced Filtering & Pagination:** A robust `Browse Lawyers` system allowing dynamic search (Name/Specialty), min/max fee range, and availability filtering with a customized ellipsis pagination logic (`1 2 3 ... 42`).
✅ **High-Performance Animation Engine:** Leverages `framer-motion` for staggered grid reveals, smooth modal transitions, and interactive hover scaling.
✅ **Comprehensive Role-Specific Dashboards:** Fully dedicated, responsive modules for Users (Hiring History & Payments), Lawyers (Hiring Request Accept/Reject & Profile Management), and Admins (User Management & Analytics).
✅ **Real-Time Data Visualization:** Admin Dashboards are powered by `Recharts`, providing interactive Area Charts and KPI cards for Revenue and Hiring Trend analysis.

---

## 🧬 System Architecture & Client-Server Topology

The `LegalEase` client follows a robust **Server-Side Rendering (SSR)** and **Client-Side Hydration** architecture, protected by a custom Next.js Middleware.

```mermaid
graph TD
    A["User Browser"] --> B["Next.js Middleware"];
    B -- "Protected Route & Auth Check" --> C["Client App (Turbopack)"];
    C -- "API Request (Axios + JWT)" --> D["Vercel Serverless API"];
    D -- "Mongoose ODM" --> E[(MongoDB Atlas)];
    E -- "Data Response" --> D;
    D -- "JSON Response" --> C;
    C -- "Framer Motion/React DOM" --> F["Dynamic UI Rendering"];
    
    subgraph "Security Layer"
        B
        C -- "AuthContext" --> G["LocalStorage JWT & User State"]
    end
```

---

## 🛠️ Technologies Used

- Next.js (App Router) and React
- JavaScript
- Tailwind CSS
- Framer Motion, Swiper, Recharts
- Better Auth and Google OAuth
- Stripe payments
- Axios, React Hook Form, Zod

## 📦 Dependencies

Main runtime dependencies (see `package.json` for the full list and versions):

- `next`, `react`, `react-dom` — application framework and UI
- `better-auth`, `@react-oauth/google` — authentication
- `@stripe/stripe-js`, `@stripe/react-stripe-js` — payments
- `axios`, `react-hook-form`, `zod` — API calls, forms and validation
- `framer-motion`, `lucide-react`, `swiper`, `recharts`, `react-hot-toast`, `next-themes` — UI, animation and charts

Dev dependencies include `tailwindcss`, `@tailwindcss/postcss`, `eslint` and `eslint-config-next`.

## 🚀 Getting Started (Run Locally)

### Prerequisites
- Node.js 18 or newer
- npm
- The LegalEase server API running locally or a deployed API URL

### Step-by-step

1. Clone the repository:
   ```bash
   git clone https://github.com/ahsanramin/LEGALEASE-CLIENT-SIDE.git
   ```
2. Move into the project folder:
   ```bash
   cd LEGALEASE-CLIENT-SIDE
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Create a `.env.local` file in the project root and add your own values (API base URL, auth URL, Google client ID and Stripe publishable key). Never commit real secret values.
5. Run the development server:
   ```bash
   npm run dev
   ```
6. Open http://localhost:3000 in your browser.
7. For a production build:
   ```bash
   npm run build
   npm run start
   ```

## 🔗 Live Links & Resources

- 🌐 Live website: https://legalease-client-side.vercel.app
- 🖥️ Server repository: https://github.com/ahsanramin/LEGALEASE-SERVER-SIDE
- 👨‍💻 Developer portfolio: https://ahsans-labib-ramin-portfolio.vercel.app
- 📧 Email: ahsanramin25@gmail.com

## 👨‍💻 Developer

**Ahsan Labib Ramin** — Full-Stack Web Developer, Netrokona, Bangladesh
