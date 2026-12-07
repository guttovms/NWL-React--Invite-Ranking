# Invite Ranking — event sign-up with referral leaderboard

Frontend for a tech event landing page where attendees sign up, get a personal invite link and climb a referral ranking. Built during Rocketseat's NLW (Next Level Week) event.

## Features

- Sign-up form with schema validation
- Personal invite link with copy button
- Stats for each subscriber: link clicks, accepted invites and ranking position
- Referral leaderboard

## Stack

- **Next.js 15** (App Router) · **React 19** · **TypeScript**
- **React Hook Form** + **Zod** for form validation
- **Orval**: generates the typed API client (`src/http/api.ts`) from the backend's OpenAPI spec
- **Tailwind CSS 4** · **Biome** for linting and formatting

## Running locally

This repository is the web client only. It expects the event API running at `http://localhost:3333`.

```bash
npm install
npx orval        # regenerate the API client from http://localhost:3333/docs/json
npm run dev      # http://localhost:3000
```

## Project structure

```
src/app/(home)                  landing page and sign-up form
src/app/invite/[subscriberId]   invite link, stats and ranking
src/components                  button, input and icon button
src/http/api.ts                 generated API client
```
