# Movie Matcher

> Collaborative movie discovery, voting and shared watch history · Web prototype

Create or join a room with a code, search for movies, propose titles, vote, and track watched films and ratings as a group.

## Architecture

Next.js 14, React 18, TypeScript and Tailwind. TMDB provides movie metadata and images; Supabase stores rooms, participants, movies and votes, with Realtime updates.

This is not a streaming service or an independent movie catalog. Participant names and room codes are not secure authentication.

## Getting started

Requires Node.js 20, npm, a dedicated Supabase project and TMDB API access.

```bash
git clone https://github.com/albertomx2/movie-matcher.git
cd movie-matcher
npm ci
```

Create `.env.local` with these exact variable names:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_public_key
NEXT_PUBLIC_TMDB_API_KEY=your_tmdb_key
```

```bash
npm run dev
```

Open http://localhost:3000 and restart after changing environment variables. Build with `npm run build` and run with `npm start`.

## Required database setup

**Reproducible SQL migrations are not included. Starting Next.js alone will not enable room creation.** Create a schema compatible with `src/lib/supabase.ts` and `src/hooks/useRoom.ts`:

- `rooms`: ID and unique room code.
- `users`: room participants, distinct from Supabase Auth.
- `movies`: TMDB ID and catalog metadata.
- `room_movies`: proposed movie, author and status.
- `votes`: participant votes for proposals.
- `ratings`: ratings of watched movies.

Define keys, relations, defaults and constraints compatible with inserts and upserts. Enable Realtime on tables subscribed to by `useRoom`. Do not disable RLS or grant unrestricted access to make the prototype work: real room authorization is required before public use.

See [Supabase's Next.js guide](https://supabase.com/docs/guides/getting-started/quickstarts/nextjs).

## Structure and verification

- `src/app`: home page and `/room/[code]`.
- `src/components/features`: search, voting, lists and decision flow.
- `src/hooks/useRoom.ts`: persistence and subscriptions.
- `src/lib/tmdb.ts`: catalog requests.

```bash
npx tsc --noEmit
npm run lint
npm run build
```

No automated test suite is included. Test a room from two browsers: join, propose, vote and mark as watched. Documentation does not verify your Supabase service or credentials.

## Privacy and limitations

All `NEXT_PUBLIC_` variables are exposed to the browser. Never include a secret or service-role key. The TMDB key is used by the client: review provider terms and move calls to the server if it needs to remain private. Never commit `.env.local` or real user data. Review outdated dependencies before public deployment.
