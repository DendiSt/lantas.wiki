# 12. Technical Specification

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend Framework | Next.js (App Router) |
| UI Components | shadcn/ui |
| Styling | Tailwind CSS |
| Icons | Lucide Icons |
| Database | SQLite |
| ORM | Prisma |

## Architecture
Menggunakan arsitektur monolitik modern dengan Next.js App Router. Pengolahan data (read/write ke SQLite) dilakukan langsung di Server Components dan Server Actions Next.js, meminimalisir kebutuhan pembuatan REST API eksternal yang terpisah di fase MVP ini.

## Repository
`https://github.com/[username]/lantas`

## Environment
- Node.js: v18.x atau yang lebih baru
- Package manager: npm / pnpm
- ORM Tool: Prisma CLI

## Application Structure
```text
src/
├── app/                  # Next.js routing (pages & api routes)
├── components/
│   ├── ui/               # shadcn/ui base components
│   └── shared/           # Reusable LANTAS components
├── lib/                  # Utility functions & Prisma client instansiasi
├── prisma/               # Schema model database (.prisma) & SQLite file
└── ...