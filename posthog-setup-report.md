# PostHog post-wizard report

The wizard has completed the PostHog integration for the DevEvent Next.js App Router website. The following changes were made:

- **`instrumentation-client.ts`** (new): Initializes PostHog client-side using the Next.js 15.3+ `instrumentation-client` pattern. Enables session replay, autocapture, and exception tracking out of the box.
- **`next.config.ts`** (updated): Added reverse-proxy rewrites under `/ingest/*` so PostHog requests route through the Next.js server, bypassing ad blockers.
- **`components/exploreBtn.tsx`** (updated): Converted to a client component and added `posthog.capture('explore_events_clicked')` on button click.
- **`components/EventCard.tsx`** (updated): Converted to a client component and added `posthog.capture('event_card_clicked', { event_slug, event_title, event_location, event_date })` on card link click.
- **`.env.local`** (created/updated): Populated `NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN` and `NEXT_PUBLIC_POSTHOG_HOST` with the correct values.

## Events instrumented

| Event name | Description | File |
|---|---|---|
| `explore_events_clicked` | User clicks the "Explore Events" button to scroll to the featured events list. | `components/exploreBtn.tsx` |
| `event_card_clicked` | User clicks an event card to navigate to that event's detail page. Properties: `event_slug`, `event_title`, `event_location`, `event_date`. | `components/EventCard.tsx` |

## Next steps

We've built some insights and a dashboard for you to keep an eye on user behavior, based on the events we just instrumented:

- [Analytics basics (wizard) — Dashboard](https://us.posthog.com/project/501661/dashboard/1810498)
- [Explore Events button clicks](https://us.posthog.com/project/501661/insights/6CQEH4O2)
- [Event card clicks over time](https://us.posthog.com/project/501661/insights/9UuU5wxP)
- [Most clicked events by title](https://us.posthog.com/project/501661/insights/J1rFFcN2)
- [Unique users engaging with events](https://us.posthog.com/project/501661/insights/VCWPBgW9)
- [Event clicks by location](https://us.posthog.com/project/501661/insights/45CJWToB)

## Verify before merging

- [ ] Run a full production build (`npm run build`) and fix any lint or type errors introduced by the generated code.
- [ ] Run the test suite — call sites that were rewritten or instrumented may need updated mocks or fixtures.
- [ ] Add `NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN` and `NEXT_PUBLIC_POSTHOG_HOST` to `.env.example` and any monorepo/bootstrap scripts so collaborators know what to set.
- [ ] Wire source-map upload (`posthog-cli sourcemap` or your bundler's upload step) into CI so production stack traces de-minify.

### Agent skill

We've left an agent skill folder in your project. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.
