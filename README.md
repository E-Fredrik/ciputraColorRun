# Ciputra Color Run

Event registration and information web app for Ciputra Color Run, built with Next.js, TypeScript, Tailwind CSS, and Prisma.

Live site: [cirun.vercel.app](https://cirun.vercel.app)

## Tech Stack

- Next.js 16 (App Router) and React 19
- TypeScript 5
- Tailwind CSS v4
- Prisma 6.19 with PostgreSQL
- UI primitives: Radix UI, Lucide icons, Sonner, Recharts, Embla Carousel, Vaul
- Forms and validation: React Hook Form, Zod 4
- Utilities and integrations: `qrcode`, `next-qrcode`, `nodemailer`, `@aws-sdk/client-s3`, `cloudinary`, `canvas-confetti`

## Project Structure

```text
.
├── prisma/
│   ├── schema.prisma              # Database schema (User, RaceCategory, JerseyOption, Registration, Participant, etc.)
│   ├── migrations/                # SQL migration history
│   ├── seed.ts                    # Seed script
│   ├── createAdmin.ts             # Admin creation script
│   ├── removeDeclinedJerseys.ts   # Maintenance script
│   └── updateBibNumbers.ts        # Maintenance script
├── public/
│   ├── assets/                    # SVGs and jersey size charts
│   ├── homepage/                  # Homepage imagery and documentation photos
│   ├── images/                    # Logos, route maps (3k, 5k, 10k), sponsor logos, tutorials
│   ├── pdf/                       # Bazaar and parking layout PDFs
│   └── uploads/                   # Uploaded assets
├── next.config.ts                 # Configured with 50mb server action bodySizeLimit
├── package.json
├── prisma.config.ts
└── tsconfig.json                  # Path alias @/* -> ./src/*
```

## Setup and Run

1. Clone the repository (default branch: `master`):
   ```bash
   git clone https://github.com/E-Fredrik/ciputraColorRun.git
   cd ciputraColorRun
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure environment variables in `.env`. `prisma/schema.prisma` requires `DATABASE_URL` pointing to a PostgreSQL database. There is no `.env.example` in the repository, so check the codebase for any additional SMTP, S3, or Cloudinary variables needed at runtime.
4. Generate the Prisma client, apply migrations, and optionally seed the database:
   ```bash
   npx prisma generate
   npx prisma migrate deploy
   npm run db:seed
   ```
5. Start the development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production application |
| `npm run start` | Start the production server on port `10001` |
| `npm run lint` | Run ESLint |
| `npm run db:seed` | Run `tsx prisma/seed.ts` |

## Notes

- `prisma/schema.prisma` models race categories (with early bird, community tier, and 3K family bundle pricing), jersey sizes and extra-size charges, registrations, payments, QR codes, and participants.
