# Samarcal

Samarcal is a scheduling and booking web app: create event types, set weekly availability with timezone, share a public booking link, and manage meetings (upcoming, past, cancel).

## Tech stack

- **Frontend:** Next.js 14 (App Router), React 18, Tailwind CSS, shadcn/ui
- **Auth:** Clerk
- **Backend:** Next.js Server Actions
- **ORM / database:** Prisma with **PostgreSQL** (e.g. Neon)

## Prerequisites

- Node.js 18+
- A PostgreSQL database URL
- A [Clerk](https://clerk.com) application (publishable + secret keys)

## Setup

1. Clone the repository, change into the directory that contains `package.json`, and install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root:

   ```
   DATABASE_URL=
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
   CLERK_SECRET_KEY=

   NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
   NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
   ```

3. Apply the database schema and generate the Prisma client:

   ```bash
   npx prisma migrate dev
   ```

   Or, for a quick local setup without migrations:

   ```bash
   npx prisma db push
   ```

   `postinstall` runs `prisma generate` automatically after `npm install`.

4. Start the dev server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000).

## Production build

```bash
npm run build
npm start
```

## Assumptions

- **Authentication:** Users sign in with Clerk. Host-facing pages (dashboard, events, availability, meetings) expect a signed-in user; public booking uses `/{username}` and `/{username}/{eventId}` without requiring the invitee to log in.
- **Sample data:** Seed event types and meetings through the UI after signing up, or insert records directly in the database if you need fixed demo data for evaluation.

## License

Private / assignment use unless otherwise specified.
