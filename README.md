# KATALA — Katalog & Reservasi Wisata Lampung

Platform web full-stack untuk menjelajahi, memesan, dan mengelola destinasi wisata di Provinsi Lampung. Dilengkapi dengan sistem reservasi kuota harian, pembayaran via Midtrans Snap (termasuk Demo Mode otomatis), tiket digital ber-QR Code, validasi scanner petugas, ulasan terverifikasi, serta dashboard admin — dikemas dalam arsitektur monorepo dan siap dijalankan dengan **Docker**.

---

## Preview Aplikasi

| Halaman Beranda | Katalog Destinasi |
|---|---|
| ![Beranda KATALA](./public/screenshots/01-beranda.png) | ![Katalog Destinasi KATALA](./public/screenshots/02-destinasi.png) |

| Detail Destinasi & Peta | Halaman Login |
|---|---|
| ![Detail Destinasi KATALA](./public/screenshots/03-detail-destinasi.png) | ![Login KATALA](./public/screenshots/04-login.png) |

---

## Fitur Utama

- **Katalog Destinasi** — jelajahi destinasi wisata Lampung dengan pencarian, filter kategori, dan peta interaktif (Leaflet).
- **Reservasi & Pembayaran** — booking tiket dengan kuota harian otomatis dan pembayaran via Midtrans Snap (otomatis masuk ke **Demo Mode** jika `MIDTRANS_SERVER_KEY` dikosongkan).
- **Tiket Digital QR Code** — tiket ber-QR Code otomatis dibuat setelah pembayaran berhasil.
- **Scanner & Ulasan Terverifikasi** — petugas (`staff`) dapat memvalidasi tiket lewat QR scanner; wisatawan hanya dapat memberi rating & ulasan setelah tiket di-scan.
- **Dashboard Admin** — kelola data wisata, pantau transaksi, statistik pendapatan, dan manajemen operasional.
- **Multi-role Access** — dukungan peran `tourist`, `staff`, dan `admin`.

---

## Tech Stack

| Layer | Teknologi |
|---|---|
| **Frontend** | React 19, Vite 7, Tailwind CSS v4, shadcn/ui, TanStack Query, Wouter |
| **Backend** | Node.js 24, Express 5, TypeScript, esbuild, Pino Logger, bcrypt |
| **Database & ORM** | PostgreSQL 18, Drizzle ORM, drizzle-kit |
| **Validasi & API Spec** | Zod, OpenAPI + Orval |
| **Pembayaran & Peta** | Midtrans Snap (`midtrans-client`), Leaflet + React Leaflet |
| **QR Code** | `qrcode`, `html5-qrcode`, `jsqr` |
| **Container & Proxy** | Docker, Docker Compose, Nginx 1.27 Alpine |
| **Monorepo** | `pnpm` workspaces |

---

## Struktur Proyek

```text
katala/
├── artifacts/
│   ├── api-server/          # Backend Express API + multi-stage Dockerfile
│   │   └── src/
│   │       ├── routes/      # auth, destinations, reservations, payments, tickets, ratings, admin, health
│   │       ├── middlewares/ # authMiddleware (DB-backed session)
│   │       └── lib/         # auth helpers, logger
│   └── katala/              # Frontend React + Vite + multi-stage Dockerfile
├── lib/
│   ├── db/                  # Drizzle schema, drizzle.config.ts, seed.ts
│   ├── api-spec/            # OpenAPI specification & Orval codegen
│   ├── api-zod/             # Skema validasi Zod bersama
│   └── api-client-react/    # React Query hooks hasil generate
├── docker/
│   ├── db/Dockerfile        # Runner drizzle-kit push & seed
│   └── nginx/default.conf   # Nginx SPA routing & reverse proxy /api/
├── public/screenshots/      # Preview screenshot halaman web
├── compose.yaml             # Orkestrasi stack Production
├── compose.dev.yaml         # Override Development (hot-reload)
├── .env.example             # Template environment variables
└── backup.sql               # Dump database awal (PostgreSQL 18)
```

---

## Prasyarat

- **Dengan Docker (Direkomendasikan):**
  - Docker Engine & Docker Compose v2+
- **Tanpa Docker (Lokal):**
  - Node.js >= 24
  - `pnpm` >= 12
  - PostgreSQL 18

---

## Instalasi & Menjalankan

### Opsi 1: Menjalankan dengan Docker (Direkomendasikan)

1. **Clone repositori dan siapkan environment:**
   ```bash
   git clone https://github.com/<username>/<repo>.git
   cd katala
   cp .env.example .env
   ```
   > Jika port `5432` sudah digunakan oleh PostgreSQL lokal di mesin Anda, ubah `POSTGRES_PORT=5433` di `.env` (komunikasi antar-container tetap menggunakan `db:5432`).

2. **Jalankan stack Production (`Nginx` + `API` + `PostgreSQL 18`):**
   Database dimulai dalam keadaan kosong, lalu skema otomatis di-push oleh service `db-push` sebelum API berjalan:
   ```bash
   docker compose up -d --build
   ```

3. **Isi data awal & akun demo (opsional, aman dijalankan berulang):**
   ```bash
   docker compose run --rm db-seed
   ```

4. **Akses aplikasi:**
   - Web Frontend (via Nginx): `http://localhost:8080`
   - Backend API: `http://localhost:3000`
   - Health Check: `http://localhost:8080/api/healthz`

5. **Menjalankan mode Development (Hot-Reload):**
   ```bash
   docker compose -f compose.yaml -f compose.dev.yaml up --build
   ```
   - Frontend Vite (HMR): `http://localhost:5173`
   - Backend API (`esbuild --watch --run`): `http://localhost:3000`

6. **Menghentikan container:**
   ```bash
   docker compose down
   # atau untuk mode dev:
   docker compose -f compose.yaml -f compose.dev.yaml down
   ```
   *(Tambahkan `-v` jika ingin sekalian menghapus volume database `pgdata`.)*

> **Catatan Arsitektur (`linux/amd64`):** `pnpm-workspace.yaml` hanya menyertakan binary native `linux-x64` (glibc). Jika menjalankan Docker di host ARM64 (seperti Apple Silicon), set `DOCKER_DEFAULT_PLATFORM=linux/amd64`.

---

### Opsi 2: Menjalankan Secara Lokal (Tanpa Docker)

```bash
# 1. Install dependencies
pnpm install

# 2. Siapkan .env di root proyek (sesuaikan DATABASE_URL ke PostgreSQL lokal)
cp .env.example .env

# 3. Push skema database & isi data awal
pnpm --filter @workspace/db push
pnpm --filter @workspace/db seed

# 4. Jalankan backend (terminal 1) & frontend (terminal 2)
PORT=3000 pnpm --filter @workspace/api-server dev
PORT=5173 BASE_PATH=/ API_PROXY_TARGET=http://localhost:3000 pnpm --filter @workspace/katala dev
```

---

## Konfigurasi Environment (`.env.example`)

| Variabel | Default | Keterangan |
|---|---|---|
| `POSTGRES_USER` | `katala` | Username PostgreSQL |
| `POSTGRES_PASSWORD` | `katala_secret_change_me` | Password PostgreSQL |
| `POSTGRES_DB` | `katala` | Nama database |
| `POSTGRES_PORT` | `5432` | Port host yang di-map ke PostgreSQL container |
| `DATABASE_URL` | `postgresql://...@db:5432/katala` | Connection string Drizzle ORM |
| `API_PORT` | `3000` | Port host backend Express |
| `WEB_PORT` | `8080` | Port host Nginx (Production) |
| `VITE_PORT` | `5173` | Port host Vite dev server (Development) |
| `BASE_PATH` | `/` | Base path aplikasi frontend |
| `MIDTRANS_SERVER_KEY` | *(kosong)* | Server key Midtrans (kosong = Demo Mode) |
| `MIDTRANS_CLIENT_KEY` | *(kosong)* | Client key Midtrans |
| `VITE_MIDTRANS_CLIENT_KEY` | *(kosong)* | Client key Midtrans untuk frontend Snap |

---

## Akun Demo (Hasil `db-seed`)

| Role | Email | Password |
|---|---|---|
| `tourist` | `budi@example.com` | `tourist123` |
| `admin` | `admin@katala.id` | `admin123` |
| `staff` | `petugas@katala.id` | `staff123` |

---

## API Endpoints

| Method | Endpoint | Deskripsi | Akses |
|---|---|---|---|
| `GET` | `/api/healthz` | Health check API & koneksi DB | Publik |
| `POST` | `/api/auth/register` | Daftar akun baru | Publik |
| `POST` | `/api/auth/login` | Login & buat sesi | Publik |
| `POST` | `/api/auth/logout` | Logout | Auth |
| `GET` | `/api/auth/me` | Data user login | Auth |
| `PATCH` | `/api/auth/profile` | Update profil | Auth |
| `GET` | `/api/destinations` | List destinasi (+ pagination, search) | Publik |
| `GET` | `/api/destinations/:id` | Detail destinasi | Publik |
| `POST` | `/api/destinations` | Tambah destinasi | Admin |
| `GET` | `/api/reservations` | Riwayat reservasi saya | Auth |
| `POST` | `/api/reservations` | Buat reservasi | Auth |
| `POST` | `/api/payments/create` | Buat transaksi Midtrans / Demo | Auth |
| `POST` | `/api/payments/webhook` | Callback Midtrans | Publik |
| `GET` | `/api/tickets` | Tiket saya | Auth |
| `POST` | `/api/tickets/scan` | Scan validasi tiket QR | Admin / Staff |
| `POST` | `/api/ratings` | Beri rating & ulasan | Auth |
| `GET` | `/api/admin/stats` | Statistik dashboard | Admin / Staff |
| `GET` | `/api/admin/transactions` | Semua transaksi | Admin |

---

## Tim Pengembang

| Nama | NPM | Fokus Kontribusi |
|---|---|---|
| **Agnes Pusvita Sari** | `2417052022` | Workspace, Environment & Shared API Contracts |
| **Rif'an Habibi** | `2417052016` | Database Schema, Seeder & DB Container |
| **Tri Lindu Aji** | `2417052032` | Backend Express API & Multi-Stage Dockerfile |
| **Deliza Rahma Fhadila** | `2417052017` | Frontend React/Vite, Nginx & Docker Compose |

---

## Lisensi

[MIT](https://opensource.org/licenses/MIT)
