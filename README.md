<div align="center">

# 🎬 LTT LTC — Cinema & Entertainment Platform

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![.NET 10 / 8](https://img.shields.io/badge/.NET-8%20%2F%2010-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![ABP Framework](https://img.shields.io/badge/ABP%20Framework-DDD-orange?style=for-the-badge&logo=csharp)](https://abp.io/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Zero%20Trust-F38020?style=for-the-badge&logo=cloudflare)](https://www.cloudflare.com/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform)](https://www.terraform.io/)
[![Docker & K8s](https://img.shields.io/badge/Orchestration-Docker%20%7C%20K3s%20%7C%20Helm-2496ED?style=for-the-badge&logo=docker)](https://kubernetes.io/)

**An enterprise-grade, distributed cinema management, ticketing, and movie streaming platform built on microservices architecture and modern cloud-edge infrastructure.**

[Architecture](#-system-architecture) • [Repositories](#-ecosystem-repositories) • [Tech Stack](#-technology-stack) • [Key Features](#-platform-capabilities) • [Getting Started](#-local-development-quickstart)

---

</div>

## 📌 Overview

**LTT LTC** (Long The Cinema) is a full-featured cinema ecosystem designed for high scalability, fault tolerance, and seamless multi-tenant operations. The system bridges consumer ticketing and cinema theater administration — from online booking, concessions checkout, and member loyalty to staff point-of-sale (POS), screen scheduling, pricing matrix rules, and multi-cinema revenue analytics.

Built strictly around **Domain-Driven Design (DDD)** and **Clean Architecture**, each backend service maintains independent data persistence and domain boundaries, orchestrated through an API gateway and exposed securely via Cloudflare edge tunnels.

---

## 🏛️ System Architecture

```mermaid
graph TD
    subgraph Clients[" Client Layer "]
        CustomerApp["🌐 Customer Web App\n(Next.js 16 / React 19)"]
        AdminApp["💼 Admin & Staff Portal\n(Next.js 16 / React 19)"]
    end

    subgraph Edge[" Cloudflare Edge & Ingress "]
        CFDNS["Cloudflare DNS\n(ltt-ltc.io.vn)"]
        CFTunnel["Cloudflare Zero Trust Tunnel\n(cloudflared connector)"]
        Nginx["Edge NGINX / K8s Ingress"]
    end

    subgraph Gateway[" Gateway Layer "]
        WebGateway["🚀 LTC Web Gateway\n(YARP Reverse Proxy & Swagger Aggregation)"]
    end

    subgraph Microservices[" Microservices Layer (.NET 8/10 ABP) "]
        AdminAPI["🔐 Administration Service\n- Multi-cinema & Screen Config\n- Staff & RBAC Permissions\n- Master Amenities & Snapshots"]
        MovieAPI["🎞️ Movie Service\n- Film Catalog & Media Metadata\n- Showtimes & Screening Formats\n- Actors, Genres & Studios"]
        ProductAPI["🍿 Product Service\n- F&B Concessions & Combos\n- Category & Variant Catalog\n- Cinema-scoped Menus"]
        PaymentAPI["💳 Payment Service\n- Transaction Orchestration\n- Payment Gateways (VNPay/MoMo)\n- Refunds & Audit Logging"]
        CustomerAPI["👤 Customer Service\n- User Profiles & Preferences\n- Member Cards & Loyalty Tiers\n- Bookings, Tickets & Reviews"]
    end

    subgraph Storage[" Data & Cache Layer "]
        SQLAdmin[(SQL Server\nAdmin DB)]
        SQLMovie[(SQL Server\nMovie DB)]
        SQLProduct[(SQL Server\nProduct DB)]
        SQLPayment[(SQL Server\nPayment DB)]
        SQLCustomer[(SQL Server\nCustomer DB)]
        RedisCache[(Redis Cache\nSession & Performance)]
        MongoStore[(MongoDB\nTemplates & Logs)]
    end

    CustomerApp & AdminApp --> CFDNS
    CFDNS --> CFTunnel
    CFTunnel --> Nginx
    Nginx --> WebGateway

    WebGateway -->|/ltc/administration-service/*| AdminAPI
    WebGateway -->|/ltc/movie-service/*| MovieAPI
    WebGateway -->|/ltc/product-service/*| ProductAPI
    WebGateway -->|/ltc/payment-service/*| PaymentAPI
    WebGateway -->|/ltc/customer-service/*| CustomerAPI

    AdminAPI --> SQLAdmin
    MovieAPI --> SQLMovie
    ProductAPI --> SQLProduct
    PaymentAPI --> SQLPayment
    CustomerAPI --> SQLCustomer

    Microservices -.-> RedisCache
    Microservices -.-> MongoStore
```

---

## 📂 Ecosystem Repositories

The organization codebase is decomposed into focused, single-responsibility repositories across Frontend, Backend Microservices, and Infrastructure as Code:

### 🖥️ Frontend

| Repository | Description | Key Tech Stack |
| :--- | :--- | :--- |
| [**`ltt-ltc-web-app`**](https://github.com/LTT-LTC/ltt-ltc-web-app) | Unified modern web application hosting both customer-facing experience (movie discovery, seat picking, concessions, checkout) and administrative back-office management (master data, theater scheduling, POS ticketing, and analytics). | Next.js 16, React 19, Redux Toolkit, Tailwind CSS, Radix UI, Ant Design, SignalR, i18next |

---

### ⚙️ Backend Microservices

All backend microservices adhere to ABP Framework's layered Domain-Driven Design (DDD) module pattern: `Application`, `Application.Contracts`, `Domain`, `Domain.Shared`, `EntityFrameworkCore`, `HttpApi`, and `HttpApi.Host`.

| Repository | Service Role | Highlights & Responsibilities |
| :--- | :--- | :--- |
| [**`ltt-ltc-web-gateway`**](https://github.com/LTT-LTC/ltt-ltc-web-gateway) | **API Gateway & Proxy** | Central reverse-proxy using **YARP**, SSL/TLS termination, request forwarding, multi-tenant context delegation, and centralized Swagger documentation aggregation (`/ltc/swagger`). |
| [**`ltt-ltc-administration-api`**](https://github.com/LTT-LTC/ltt-ltc-administration-api) | **Administration Service** | System governance, global master data, cinema theater complexes & screens, seat layout configuration, staff/employee identity, dynamic RBAC policy engine (`AbpPermissions`), and multi-tenant security. |
| [**`ltt-ltc-movie-service`**](https://github.com/LTT-LTC/ltt-ltc-movie-service) | **Movie & Content Engine** | Comprehensive movie catalog, media assets, localized showtimes, projection formats (2D, 3D, IMAX, ScreenX), production studios, casting/actors, and release distribution windows. |
| [**`ltt-ltc-product-api`**](https://github.com/LTT-LTC/ltt-ltc-product-api) | **Product & Concessions** | Cinema food & beverage (F&B) management, customizable combo packages, product variants, inventory attributes, and cinema-specific concessions catalogs. |
| [**`ltt-ltc-payment-api`**](https://github.com/LTT-LTC/ltt-ltc-payment-api) | **Payment & Checkout** | Transaction lifecycle management, third-party payment gateway integration (e.g. VNPay, MoMo), payment verification webhooks, automated refund handling, and financial audit logs. |
| [**`ltt-ltc-customer-api`**](https://github.com/LTT-LTC/ltt-ltc-customer-api) | **Customer Experience** | End-user profiles, security & preferences, loyalty tiering, digital membership cards, customer booking records, digital ticket wallet, and film reviews. |

---

### ☁️ DevOps & Infrastructure as Code (IaC)

| Repository | Scope | Highlights & Capabilities |
| :--- | :--- | :--- |
| [**`ltt-ltc-terraform`**](https://github.com/LTT-LTC/ltt-ltc-terraform) | **Edge Infrastructure & CI/CD** | Terraform configurations managing Cloudflare DNS records, Zero Trust `cloudflared` tunnels with zero public port exposure, edge security policies, and orchestrating cross-repo split GitHub Actions CI/CD workflows. |
| [**`ltt-ltc-helm`**](https://github.com/LTT-LTC/ltt-ltc-helm) | **Kubernetes Deployment Charts** | Helm packaging and Kubernetes manifests for containerized deployments, node affinity rules (light vs. heavy nodes), persistent volumes, secret injection, and automated service scaling on local K3s clusters. |

---

## 🛠️ Technology Stack

| Layer | Technologies & Frameworks |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Radix UI, Ant Design, Redux Toolkit, SignalR, Axios, i18next |
| **Backend Core** | .NET 8 / 10, C#, ASP.NET Core Web API, ABP Framework, Clean Architecture & DDD |
| **Gateway & Inter-Service** | YARP (Yet Another Reverse Proxy), gRPC, OpenIddict |
| **Primary Databases** | Microsoft SQL Server (Per-service isolated schemas, EF Core Migrations) |
| **Document DB & Cache** | MongoDB (templates, audit history), Redis (distributed caching & distributed locks) |
| **Cloud & Edge Security** | Cloudflare Edge, Cloudflare Zero Trust Tunnels, Tailscale Private Mesh |
| **Infrastructure & IaC** | Terraform, Docker & Docker Compose, Docker Swarm, K3s / Kubernetes, Helm |
| **CI / CD Automation** | GitHub Actions (`repository_dispatch` orchestration, automated build & containerization) |

---

## ✨ Platform Capabilities

- 🎟️ **Omnichannel Ticketing**: Real-time interactive seat selection, dynamic price computation based on seat type, showtime, format, day of week, and customer tier.
- 🍿 **Concessions & Bundles**: Flexible combo configurations, cross-selling food and beverages alongside tickets during checkout.
- 🔐 **Granular Role-Based Access Control (RBAC)**:
  - **Global Administrator**: Cinema branch management, global seat types, movie licensing & distribution, financial snapshots.
  - **Cinema Manager**: Screen layouts, showtimes, local promotions, staff scheduling, local concession stock.
  - **Box Office Staff**: POS checkout, ticket validation, and customer counter service.
- ⚡ **High Resilience & Zero-Trust Ingress**: Tunnels route external traffic directly into internal services without exposing raw IP addresses or open inbound firewall ports.
- 🔄 **Standardized API Contracts**: Uniform pagination (`Fetch`, `Page`, `OrderBy`, `Keyword`), error handling, and Swagger/OpenAPI specifications.

---

## 🚀 Local Development Quickstart

### 1. Prerequisites
- [.NET SDK 10+](https://dotnet.microsoft.com/download)
- [Node.js v20.11+ / v22](https://nodejs.org/) & `npm` / `yarn`
- [Docker & Docker Desktop](https://www.docker.com/)

### 2. Boot Infrastructure Containers
Start essential supporting services (SQL Server, Redis, MongoDB):
```bash
docker compose up -d sqlserver redis mongodb sqlserver-init
```

### 3. Run Backend Migrations & Services
Run database migrations and launch the services:
```bash
# Apply migrations for administration
dotnet run --project ltt-ltc-administration-api/src/LTC.AdministrationService.DbMigrator/LTC.AdministrationService.DbMigrator.csproj

# Start API Gateway (Routes traffic to downstream microservices)
dotnet run --project ltt-ltc-web-gateway/src/LTC.WebGateWay/LTC.WebGateWay.csproj
```
> Access unified Swagger API documentation at: `http://localhost:8080/ltc/swagger`

### 4. Launch the Frontend
```bash
cd ltt-ltc-web-app
npm install
npm run dev
```
> Open browser at: `http://localhost:4200`

---

<div align="center">

**[LTT LTC](https://github.com/LTT-LTC)** • Empowering next-generation cinematic and entertainment experiences.

</div>
