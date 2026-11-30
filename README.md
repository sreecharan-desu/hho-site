# hho-site

I built this for Helping Hands Organization (HHO) — a student-led nonprofit at RGUKT Ongole. The site covers about, announcements, fundraising, urgent help, impact stories, and a photo gallery.

**Live:** https://hho.sreecharandesu.in

![HHO site](public/og-image.webp)

## Run locally

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build && npm start
```

No env vars required. Page content is static data in `lib/api.ts`. See [SETUP.md](SETUP.md) for planned admin variables.

## Stack

Next.js 15 · React 19 · TypeScript · Tailwind CSS 4 · Framer Motion

## Tests

None.

## License

MIT — see [LICENSE](LICENSE).
