# hho-site

I built the public website for Helping Hands Organization (HHO) — about the org, announcements, fundraising, urgent help requests, impact stories, and a photo gallery.

**Live:** https://hho.sreecharandesu.in

## How to run

```bash
npm install
npm run dev          # http://localhost:3000
npm run build && npm start
```

Page content is static data in `lib/api.ts`. No env vars required for the public site. [SETUP.md](SETUP.md) lists variables for planned admin features.

## Stack

Next.js 15 · React 19 · Tailwind CSS 4 · Framer Motion · TypeScript

## License

MIT
