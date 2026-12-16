# Gulch: Atlanta art events on your phone

Shows the art events coming up in Atlanta as a stack of cards: swipe right to save one, left to skip it, tap to read more.
It is for anyone looking for a show to see, with no account needed. It also has a calendar, a map of venues and a newsletter reader.

<img src="docs/images/home-swipe.jpg" width="300" alt="The Home screen on an iPhone: the top event card is being swiped to the right and shows a green Favorite label. Below the cards is a row of trending events, and tabs for Home, Calendar, Map, Favorites and Newsletter.">

## Status

**Live.** [On the App Store](https://apps.apple.com/us/app/gulch-atlanta-art-events/id6785846203) (free, iPhone, iOS 16.4 or later) and [on Google Play](https://play.google.com/store/apps/details?id=com.gulch.mobile). It reached the App Store on 19 September 2026; version 1.0.2 came out on 20 October 2026.

I built it for a client: the phone app, the admin site and the backend.

## Run it

```sh
git clone https://github.com/appdaddystudios/gulch.git && cd gulch
pnpm install
pnpm test                                       # needs PostgreSQL installed, but no account
pnpm --filter @gulch/mobile exec expo run:ios   # needs a Mac with Xcode, and the variables below
pnpm --filter @gulch/admin dev                  # needs Supabase and Clerk accounts
```

CI uses Node 24 and pnpm 11.9. Expo 56 does not compile with Xcode 27.3, so the iOS build needs an earlier version. Without a local PostgreSQL, set `DATABASE_URL` to a throwaway database; the tests wipe it.

| Where | Variables |
| --- | --- |
| Phone app, in `apps/mobile/.env` | `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`, `EXPO_PUBLIC_MAPBOX_TOKEN` (for the map), `EXPO_PUBLIC_POSTHOG_KEY` and `EXPO_PUBLIC_POSTHOG_HOST` (optional) |
| Admin site, in `apps/admin/.env` | the names in [`.env.example`](apps/admin/.env.example) |
| Supabase functions | `GULCH_WEBFLOW_API_KEY`, `GULCH_WEBHOOK_SECRET`, `GULCH_WEBFLOW_SIGNING_SECRET`, `GULCH_REFRESH_SECRET`, `MAPBOX_TOKEN` |

## How it is tested

`pnpm test` runs 527 tests in 54 files. They cover event dates, the rules of the card deck, calendar export, admin access and the import from the CMS. The database tests start a temporary PostgreSQL, apply every migration and check that the public role can read but not write. Every package with tests fails if coverage of its logic files drops below 90%.

`deno test --config supabase/functions/deno.json supabase/functions/` runs 87 more for the sync functions. [CI](.github/workflows/ci.yml) runs both sets, the linter, the type check and a build. The phone screens and the swipe gesture have no automated tests.

## How it is built

A pnpm monorepo in TypeScript: Expo 56 and React Native 0.85 for the phone app, Next.js 16 and Clerk for the admin site, Supabase for the data.

- **The CMS stays the source.** Events are edited in Webflow, and the app reads a copy in Postgres. Webhooks copy changes as they are published. A full comparison, scheduled every six hours, catches what they missed. ([`supabase/functions`](supabase/functions))
- **An old message cannot undo a newer one.** Webhooks can overlap or arrive twice. Each event write carries the time its state was read, and is skipped if the row already holds something newer. ([`db.ts`](supabase/functions/_shared/db.ts))
- **A bad reply from the CMS does limited damage.** One comparison can hide at most 25 events or 10% of them, whichever is more. Hidden events keep their row, so the next good run brings them back. ([`reconcile.ts`](supabase/functions/_shared/reconcile.ts))
- **An event stays listed until midnight in Atlanta after its last day.** The phone's own time zone does not matter. The tests include the 23-hour and 25-hour days when the clocks change. ([`visibility.ts`](apps/mobile/lib/visibility.ts))
- **Saving needs no account.** Favorites are stored on the phone. For the save counts, the server keeps one row per event and install, under a random ID, so sending the same save twice counts once. ([migration](supabase/migrations/20260903000010_save_ledger_repair.sql))
- **A swipe does not wait for the app.** The card deck is my own component. It moves to the next card on the UI thread and tells the rest of the app afterwards, so slow JavaScript cannot hold the old card in place. ([`packages/swipedaddy`](packages/swipedaddy))

## License

[BSD 3-Clause](LICENSE).

Part of [appDaddy Studios](https://www.appdaddystudios.com)
