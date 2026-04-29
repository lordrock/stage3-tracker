# Habit Tracker PWA

A mobile-first Habit Tracker Progressive Web App built from a technical requirements document.

The app allows users to sign up, log in, log out, create habits, edit habits, delete habits, complete habits for today, view streaks, persist state with localStorage, and run automated tests across unit, integration, and end-to-end levels.

## Git Repo
https://github.com/lordrock/stage3-tracker

## Live Url
https://stage3tracker.vercel.app/

## Video Link URL
https://drive.google.com/file/d/1_6xEiPA_TwUtsan3iEpOmv9Cytw8qCo2/view?usp=drive_link

## Tech Stack

- Next.js App Router
- React
- TypeScript
- Tailwind CSS
- localStorage
- Vitest
- React Testing Library
- Playwright
- PWA support with manifest and service worker

## Features

- Splash screen on `/`
- Signup with email and password
- Login with email and password
- Logout
- Protected dashboard route
- Create daily habits
- Edit habits
- Delete habits after confirmation
- Complete/uncomplete habits for today
- Current streak calculation
- User-specific habit storage
- State persistence after reload
- Basic offline app-shell support
- Mobile-first responsive layout
- Keyboard-accessible controls
- Automated test coverage

## Routes

- `/` — splash route that redirects based on session
- `/signup` — signup page
- `/login` — login page
- `/dashboard` — protected habit dashboard

## localStorage Structure

The app uses the exact required localStorage keys:

```txt
habit-tracker-users
habit-tracker-session
habit-tracker-habits

## Tree

src/
├── app/
│   ├── page.tsx
│   ├── login/page.tsx
│   ├── signup/page.tsx
│   └── dashboard/page.tsx
├── components/
│   ├── auth/
│   ├── dashboard/
│   └── shared/
├── lib/
├── test/
└── types/

tests/
├── unit/
├── integration/
└── e2e/


This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.



---

## 2. Run all tests again

Run these one after the other.

### Unit tests

```bash
npm run test:unit

## Author

Oyewumi Isaac
Frontend Developer