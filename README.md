# Twikky

A responsive Next.js App Router frontend using React, TypeScript, Tailwind CSS and Lucide icons. The backend is an empty directory scaffold.

## Run locally

Use Node.js 22 or newer. From the repository root run

    npm ci --prefix frontend
    npm run dev

Open http://localhost:3000. Run npm run lint and npm run build at the root to verify changes. Use npm start after building.

## Explore the demo

- The app opens on the signed-in feed. Use Settings → Log out to try registration, verification (123456), onboarding and recovery with fictional details.
- Use Friends to find members and respond to requests. Open a profile to message or block a member.
- Create a post with a local image up to 5 MB. Public posts can be shared. The bookmark icon adds a post to Saved.
- Report a post through its options menu. Open Settings → Admin demo to review reports, simulate actions and inspect the session audit history.
- Screens use hash navigation. State lives in memory and resets on reload. Sign-in, account requests, moderation, roles, privacy and delivery indicators are UI simulations. No real authentication, access enforcement, email, persistence, upload service or live messaging is connected.

## Source map

- frontend/app — root layout, client navigation, shared demo state and responsive styles
- frontend/components — reusable photo, upload and dialog controls
- frontend/features — account and feed components
- frontend/lib — typed sample posts and member data
- frontend/public — local demo images from Unsplash
- backend/src/modules — planned NestJS feature modules with DTO and entity placeholders
- backend/src/common, config, database, events, worker — shared infrastructure, migrations, seeds, outbox and background job placeholders
- backend/test — unit and end-to-end test placeholders

No backend process is needed. Later releases such as groups, pages, advertising and mobile apps are outside this initial web demo.
