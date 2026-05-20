# Tech & Business Article Hub

## Project Description

Saat ini, banyak platform publikasi artikel bersifat umum sehingga kualitas dan relevansi konten tidak selalu terjaga untuk komunitas tech dan business. Mahasiswa di bidang teknologi seringkali hanya mengakses sumber teknis tanpa pemahaman konteks bisnis yang memadai, padahal keduanya saling berkaitan.

Sistem ini hadir sebagai platform publikasi artikel terkurasi yang dilengkapi mekanisme review editorial, di mana setiap artikel yang disubmit user akan melalui proses verifikasi oleh tim admin sebelum dipublikasikan. Dengan demikian, konten yang tampil terjamin kualitas dan relevansinya.

Target user utama adalah mahasiswa dan praktisi di bidang teknologi serta bisnis, agar mahasiswa tech dapat memahami sisi bisnis sehingga solusi yang diciptakan bukan hanya canggih, tetapi juga relevan, bernilai, dan berdampak nyata. Dengan wawasan teknologi dan bisnis yang berjalan beriringan, lahirlah generasi inovator yang siap membangun masa depan.

## Features

- Browse artikel yang sudah dipublikasikan
- Filter dan pencarian artikel berdasarkan kategori dan kata kunci
- Login dan registrasi user
- Dashboard pengguna untuk melihat ringkasan aktivitas
- Manajemen artikel untuk admin
- Submit artikel untuk proses review editorial
- Edit dan hapus artikel oleh admin
- UI responsif berbasis komponen modern

## Tech Stack

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS 4
- Radix UI
- React Hook Form
- Zod
- Lucide React

## Project Structure

- `app/` — routing utama Next.js (homepage, articles, auth, dashboard)
- `components/` — komponen UI dan komponen fitur
- `hooks/` — custom hooks seperti auth dan mobile detection
- `lib/` — helper API, types, dan utilitas
- `styles/` — stylesheet global

## Setup and Run

### Prerequisites

- Node.js 18+ 
- npm

### Installation

```bash
npm install
```

### Environment Variables

Buat file `.env.local` jika ingin menghubungkan ke backend atau mock API:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:3001
NEXT_PUBLIC_USE_MOCK_API=true
```

Keterangan:
- `NEXT_PUBLIC_API_BASE_URL` digunakan jika ingin memakai backend API sendiri.
- `NEXT_PUBLIC_USE_MOCK_API=true` mengaktifkan data mock/local storage jika backend belum tersedia.

### Development

```bash
npm run dev
```

Aplikasi akan berjalan di `http://localhost:3000`.

### Production Build

```bash
npm run build
npm run start
```

### Lint

```bash
npm run lint
```

## Architecture Diagram

```mermaid
flowchart TD
    U[User / Mahasiswa / Praktisi] --> F[Next.js Frontend]
    A[Admin / Editor] --> F

    F --> H[UI Pages & Components]
    H --> AH[Auth Hook]
    H --> AP[API Client]

    AP -->|Request data| B[(Backend API)]
    AP -->|Fallback demo data| M[(Mock API / Local Storage)]

    B --> R[Artikel, Auth, Review, CRUD]
    M --> R

    A --> D[Dashboard Admin]
    D --> V[Review & Verifikasi Artikel]
    V --> P[Published Articles]
    U --> P
```

## Application Flow

1. User membuka homepage dan melihat artikel unggulan.
2. User dapat mencari, memfilter, dan membaca artikel.
3. User login untuk mengakses dashboard.
4. Admin dapat meninjau, menambah, mengedit, dan menghapus artikel.
5. Artikel yang disubmit masuk ke proses review editorial sebelum dipublikasikan.