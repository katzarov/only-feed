# Only Feed

Build a personal, chronological YouTube feed. I choose which creators to follow by organizing playlists in the official YouTube app. Only Feed discovers those playlists, follows the creators they represent, and opens videos in YouTube for playback. It works independently of my YouTube subscriptions and recommendations.

The first release targets native iOS. Desktop and mobile web are future targets.

## YouTube playlists become feed categories

Sign in to Only Feed with an email verification code. During setup, enter your YouTube handle (such as **@yourname**) or paste your channel link so Only Feed knows where to look for the public playlists you manage. Confirm the channel once, then keep managing your playlists in YouTube. You can add other channels you use to manage playlists. A channel ID also works. This setup uses public YouTube information. Google OAuth can come later if we need private playlist access.

Automatically discover public playlists with a configurable prefix per YouTube identity. The default is **Feed:**, so **Feed: Technology** becomes **Technology**. Match the prefix case-insensitively and use the YouTube playlist ID to preserve category identity across renames. A category drops out of automatic discovery when its playlist disappears, becomes nonpublic, or loses the prefix. Allow manual linking of public or unlisted playlists by URL. An explicit manual link can remain active independently of prefix matching.

Adding one video to a source playlist means following its actual uploader. The category shows that creator's uploads. Several videos from the same creator count as one membership. Removing the last one removes the creator from that category, while other categories that follow the creator keep working. YouTube is the source of truth for these playlists and memberships.

## App experience

- **Feed** defaults to **All**, newest first, with one entry per video across all categories. Users can select a category or channel, search by title or channel, and filter by **New**, **Watched**, or **All**. Start with recent uploads and load older videos progressively from the database.
- **Playback** opens the official YouTube app when available, with a browser fallback. Opening a video marks it **Watched** across categories and devices. This records the open action. Users can undo it with **Mark as Unwatched**. Returning from YouTube should preserve filters and scroll position.
- **Library** has one built-in **Watch Later** playlist per user, a quick-save action from each video card, custom playlists with editable ordering, and opened-video history. These are app-owned and sync across devices.
- **Settings** manages account associations, prefixes, manual playlist links, appearance, and account deletion. Show sync status and offer a manual **Sync YouTube** action. Ordinary feed refresh reads cached data from Supabase.

## Technology decisions

- **Expo, React Native, strict TypeScript, and Expo Router** for iOS. Use native navigation and system Liquid Glass where supported. Keep routes, domain logic, hooks, and data access reusable so a future web interface can use them with **Material UI**.
- **Redux Toolkit** for shared client state and **RTK Query** for server requests, mutations, and caching. Design Expo Router and Redux coordination when implementing the first routed screens.
- **Supabase** for passwordless email codes, PostgreSQL, Edge Functions, and scheduled work. Start with multi-user isolation through Row Level Security. Store the YouTube Data API key only in the backend.

## YouTube sync

Use the official YouTube Data API to discover playlists, scan their contents, and import recent uploads. Apply category or membership removals after a complete, successful scan so temporary failures leave the last working feed available.

Poll for playlist changes. Use WebSub for timely uploads, renew subscriptions, and reconcile channel uploads periodically so outages and missed events recover. Make ingestion idempotent and background work retryable. Review YouTube's current policies for metadata caching, retention, and distribution before finalizing those designs.

## Delivery

1. Build the native iOS shell for Feed, Library, and Settings. Set up strict TypeScript and automated checks, and verify navigation on iOS.
2. Add email sign-in, user isolation, and one complete workflow from YouTube association through automatic category discovery to a usable feed.
3. Add reliable scheduled sync and WebSub, then finish Watch Later, custom playlists, and iOS distribution. Verify user isolation and sync recovery.

Develop in Codex Cloud and review changes through GitHub PRs. Assume I work from an iPhone. Give me mobile-browser instructions when external accounts need setup, and use Expo Application Services for iOS builds. Document setup and operational details as they become relevant.
