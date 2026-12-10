# Angular Book Seller

[![CI](https://github.com/oguztopalli/angular-book-seller/actions/workflows/ci.yml/badge.svg)](https://github.com/oguztopalli/angular-book-seller/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Angular](https://img.shields.io/badge/Angular-13.3-dd0031.svg)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.6-3178c6.svg)](package.json)

A single-page storefront and admin management client built with **Angular 13**, **TypeScript**, **RxJS**, and **Bootstrap 5**. It implements JWT session persistence, role-based route protection (`AuthGuard`), catalog browsing, book purchasing, personal purchase history, and an admin book management panel.

**Companion Backend:** [`spring-boot-book-seller`](https://github.com/oguztopalli/spring-boot-book-seller) (Java 11 / Spring Boot / Spring Security / JWT / PostgreSQL REST API).

---

## Features

- **Guest & Public Catalog (`/home`, `/login`, `/register`):** Browse the book catalog without signing in, create a new account, or authenticate to receive a JWT stored in `localStorage` (`currentUser`).
- **Authenticated User (`/profile`):** Purchase books directly from the home catalog and inspect personal purchase history (`title`, `price`, `purchaseTime`).
- **Admin Management (`/admin`):** Create, edit (via Bootstrap modal in [`BookComponent`](src/app/admin/book/book.component.ts)), and delete books in the catalog.
- **Role-Based Route Guards & Error Pages (`/401`, `/404`):** [`AuthGuard`](src/app/guards/auth.guard.ts) validates authenticated user roles against route metadata, redirecting unauthorized access to `/401` and unauthenticated users to `/login`; unknown routes are handled by [`AppRoutingModule`](src/app/app-routing.module.ts) and routed to `/404`.

---

## Routes & Access Control

Defined in [`src/app/app-routing.module.ts`](src/app/app-routing.module.ts):

| Path | Component | Guard | Allowed Roles | Description |
| --- | --- | --- | --- | --- |
| `/` | *(redirect)* | — | Public | Redirects to `/home` |
| `/home` | `HomeComponent` | — | Public | Book catalog and one-click purchase for signed-in users |
| `/login` | `LoginComponent` | — | Public | Sign-in form |
| `/register` | `RegisterComponent` | — | Public | User registration form |
| `/profile` | `ProfileComponent` | `AuthGuard` | `USER`, `ADMIN` | Authenticated user's purchase history |
| `/admin` | `AdminComponent` | `AuthGuard` | `ADMIN` | Book catalog CRUD table and modal editor |
| `/401` | `UnauthorizedComponent` | — | Public | Access denied error page |
| `/404` | `NotFoundComponent` | — | Public | Not found page (also target of router error handler) |

---

## Backend Integration

All authenticated API calls inherit from [`RequestBaseService`](src/app/services/request-base.service.ts), which subscribes to `AuthenticationService.currentUser` and attaches `Authorization: Bearer <token>` headers:

| Service | File | Backend Endpoints Consumed |
| --- | --- | --- |
| `AuthenticationService` | [`authentication.service.ts`](src/app/services/authentication.service.ts) | `POST /api/authentication/sign-in`, `POST /api/authentication/sign-up` |
| `BookService` | [`book.service.ts`](src/app/services/book.service.ts) | `GET /api/book`, `POST /api/book`, `DELETE /api/book/{id}` |
| `PurchaseService` | [`purchase.service.ts`](src/app/services/purchase.service.ts) | `POST /api/purchase-history`, `GET /api/purchase-history` |

---

## Tech Stack

| Layer | Technology | Version |
| --- | --- | --- |
| Framework | Angular (`@angular/core`, `router`, `forms`) | `~13.3.0` |
| Language | TypeScript | `~4.6.2` |
| Reactive State | RxJS (`BehaviorSubject` session state) | `~7.5.0` |
| UI & Icons | Bootstrap `5.1.3`, FontAwesome `6.1.0`, jQuery `3.6.0` | Declared in [`package.json`](package.json) |
| Config & Static Server | `dotenv` (`set-env.js`), Express `4.17.3` (`server.js`) | Declared in [`package.json`](package.json) |
| Runtime | Node.js | `16` (LTS recommended for Angular 13) |

---

## Local Setup & Build

### Prerequisites

- **Node.js 16** (recommended for Angular 13 CLI & `npm run build-prod`)
- Running instance of [`spring-boot-book-seller`](https://github.com/oguztopalli/spring-boot-book-seller) on `http://localhost:8080`

### 1. Install Dependencies

```bash
npm ci
```

### 2. Configure Backend URL (Optional)

[`src/environments/environment.ts`](src/environments/environment.ts) defaults to `http://localhost:8080`. To override via `.env` (or generate `environment.prod.ts` for deployment), copy `.env.example` and run `set-env.js`:

```bash
cp .env.example .env
# Edit BASE_URL / NODE_ENV as needed
npm run config
```

### 3. Run Development Server

```bash
npx ng serve
```

Open `http://localhost:4200/` in your browser.

### 4. Production Build & Static Preview

```bash
NODE_ENV=production BASE_URL=http://localhost:8080 npm run config
npm run build-prod

# Serve the compiled bundle via Express (defaults to PORT=8081)
npm start
```

---

## Türkçe Özet

**Angular Book Seller**, [`spring-boot-book-seller`](https://github.com/oguztopalli/spring-boot-book-seller) REST API'si için Angular 13, TypeScript, RxJS ve Bootstrap 5 ile geliştirilmiş istemci uygulamasıdır.

- **Özellikler:** Herkese açık kitap kataloğu, kayıt/giriş (JWT oturum yönetimi), kullanıcı satın alma geçmişi (`/profile`) ve admin kitap yönetim paneli (`/admin`).
- **Yetkilendirme:** `AuthGuard` ile rol tabanlı rota koruması (`USER`, `ADMIN`) ve `RequestBaseService` üzerinden otomatik `Authorization: Bearer <token>` başlığı ekleme.
- **Konfigürasyon:** Geliştirme ortamında `http://localhost:8080` varsayılan backend adresini kullanır; `.env.example` ve `npm run config` (`set-env.js`) ile üretim ortamı URL'si kolayca üretilebilir.

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

## Maintainer

**Oğuz Topallı** — [GitHub](https://github.com/oguztopalli) | [LinkedIn](https://www.linkedin.com/in/oguztopalli/)
