# DevEvent

A site for finding developer events: browse hackathons, meetups and conferences, open one to
see its agenda, and book a place with your email. I built it by following JavaScript Mastery's
[Next.js 16 crash course](https://github.com/adrianhajdin/dev-events-nextjs16-crash-course),
to learn Next.js 16 with a database behind it.

**Live:** <https://dev-events-nextjs16.vercel.app>

![The DevEvent home page: "The Hub For Every Dev Event You Cant Miss" above a row of featured events](docs/images/home.jpg)

## What works

- The home page lists every event, newest first.
- Each event has its own page with the details, the agenda, and other events that share a tag.
- Booking saves your email against the event in MongoDB.

**What doesn't yet:** there's no form for adding an event, so events are added through the
API. The number of bookings shown on an event page is fixed, not counted. If a
booking can't be saved, the page still says thank you.

## Tech stack

- Next.js 16 (App Router), React 19 and TypeScript
- MongoDB, through Mongoose
- Cloudinary for event images
- PostHog for analytics
- Tailwind CSS 4

## Run it

You need a MongoDB database. Install the dependencies:

```bash
npm install
```

Create `.env.local`:

```bash
MONGODB_URI=mongodb://localhost:27017/dev-events
NEXT_PUBLIC_BASE_URL=http://localhost:3000
NEXT_PUBLIC_POSTHOG_KEY=your_posthog_key
CLOUDINARY_URL=cloudinary://key:secret@cloud_name
```

| Variable | Needed for |
| --- | --- |
| `MONGODB_URI` | Everything. Without it the pages can't load any events, and `npm run build` fails |
| `NEXT_PUBLIC_BASE_URL` | The pages, which load events from the app's own API |
| `NEXT_PUBLIC_POSTHOG_KEY` | Analytics. It must belong to a PostHog project in the EU region |
| `CLOUDINARY_URL` | Uploading an image when an event is added |

Then start it and open http://localhost:3000:

```bash
npm run dev
```

## API

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/api/events` | Lists every event |
| GET | `/api/events/:slug` | Returns one event |
| POST | `/api/events` | Adds an event, from form data that includes an image |
