# The Blog

A blog application built with Next.js, React and TypeScript. The project explores server-side data access, asynchronous components and reusable editorial UI, combining the Next.js App Router with a responsive layout styled using Tailwind CSS.

## Features

- Featured article and a responsive grid of published posts.
- Reusable components for cover images, titles, excerpts and publication dates.
- Asynchronous React Server Components with Suspense loading boundaries.
- Cached data queries using React's cache function.
- Typed repository interface with a JSON-backed implementation and publication filtering.
- Next.js Image and Link components for cover images and article navigation.
- Shared page layout with a header, footer and metadata configuration.
- Localized date formatting for Brazilian Portuguese.

The interface is currently in Brazilian Portuguese.

## Tech stack

| Technology | Purpose |
| --- | --- |
| Next.js 15 | App Router, server components and metadata |
| React 19 | Component-based UI, Suspense and caching |
| TypeScript | Typed components, models and data contracts |
| Tailwind CSS 4 | Responsive layout and styling |
| date-fns | Localized date formatting |
| clsx | Conditional CSS class composition |
| Node.js file system | Local JSON data access on the server |
| ESLint | Static code analysis |

## Getting started

Install a compatible Node.js version and npm, then run:

```bash
git clone https://github.com/Tavares-Patrick/the-blog-next-react.git
cd the-blog-next-react
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the blog.

The JSON repository supports an optional `SIMULATE_WAIT_IN_MS` environment variable to simulate data-loading latency during development. This can be used to explore the Suspense loading states; it is not required for normal use.

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create the production build |
| `npm run start` | Run the production build |
| `npm run lint` | Run ESLint |

## Architecture

```text
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
├── components/
│   ├── PostFeatured/
│   ├── PostList/
│   ├── PostCoverImage/
│   └── PostSummary/
├── db/seed/
├── lib/post/
├── models/post/
├── repositories/post/
└── utils/
```

The home page uses independent Suspense boundaries for the featured post and article grid. Both consume a cached query that reads published posts through the repository interface. The JSON repository separates data access from the UI and includes methods for creating, updating and deleting records at the data layer.

## Current limitations and future improvements

- The data layer uses a local JSON file rather than a production database or CMS.
- The featured article still includes placeholder content; replace it and handle an empty post collection gracefully.
- Article links are generated from slugs; verify the article detail routes before deployment.
- Repository mutation methods do not by themselves constitute a complete content management interface.
- Add automated tests, verified screenshots and a live demo link.

## Author

**Patrick Tavares** — Front-End Developer

[GitHub](https://github.com/Tavares-Patrick) · [LinkedIn](https://www.linkedin.com/in/patrick-tavares-62046a160/) · [Portfolio / TwoT](https://twot.com.br/)
