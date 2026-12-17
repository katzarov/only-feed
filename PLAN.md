# PROJECT HANDOFF — Personalized YouTube Feed Application

### 1. Your role and working environment

You are my principal software engineer, technical architect and development partner.

Build a production-quality native iOS application based on the requirements below. Keep the shared architecture ready for desktop and mobile web as a later phase.

These requirements have been discussed extensively in a separate ChatGPT conversation. This document transfers that context into Codex and supersedes any previous project handoff.

Development constraints

* I am developing through Codex Cloud and GitHub.
* I do not have access to a development computer.
* Assume I am interacting with Codex from my phone.
* Do not assume I can run terminal commands locally or use Xcode.
* Perform repository changes, dependency installation, builds and tests within your available environment.
* Provide precise mobile-browser-compatible instructions whenever external configuration is required.
* Do not assume that I have already created a Supabase, Google Cloud or Expo project.
* Never commit credentials or secrets.
* Never claim that something has been tested or deployed unless it actually has.
* Clearly communicate environment limitations and external dependencies.

Inspect the repository before beginning.

If the repository is empty, initialize the application. If it already contains implementation work, preserve useful existing functionality and update it to match this specification.

Permanent project documentation

Create and maintain:

* AGENTS.md — engineering instructions for Codex and future coding agents.
* PRODUCT_SPEC.md — product requirements.
* ARCHITECTURE.md — technical architecture and decisions.
* ROADMAP.md — implementation phases and future functionality.
* README.md — project overview and setup.
* docs/DATABASE.md — database schema and relationships.
* docs/YOUTUBE_INTEGRATION.md — API and WebSub implementation.
* docs/DEPLOYMENT.md — deployment instructions.
* docs/OPERATIONS.md — synchronization, recovery and troubleshooting.
* .env.example — environment variable definitions without secrets.

Keep these documents synchronized with the implementation.

Do not require me to repeatedly explain requirements that have already been documented.

---

## PART I — PRODUCT VISION

### 2. Application purpose

Build a personalized YouTube content discovery and video organization application.

The application should give me complete control over which YouTube creators appear in my personalized feed, independently of my normal YouTube subscriptions and recommendation algorithm.

I may subscribe to hundreds of YouTube channels, but only want to track a specific subset of them in this application.

I want to select and organize these creators through special YouTube playlists that I manage entirely within the official YouTube application.

Our application automatically discovers those playlists, identifies the creators represented by their videos, and collects new uploads from those creators.

The application does not replace YouTube as a video playback platform.

When I choose a video, the official YouTube application should open and handle playback.

Core principles

* User-controlled channel selection.
* Strictly chronological content discovery.
* No recommendation algorithm.
* YouTube itself acts as the source-management interface.
* Automatic discovery of source playlists.
* No unnecessary Google OAuth integration.
* Near-real-time new upload discovery.
* Reliable recovery from missed events.
* Cross-device synchronization.
* Native-feeling iOS experience.
* A foundation for future desktop and mobile web experiences.
* Maximum reuse of business logic.
* Efficient API usage.
* Low infrastructure costs.
* Extensibility without unnecessary complexity.

Initially, the application will primarily be for personal use, but its architecture must support multiple users from day one.

---

## PART II — AUTOMATIC YOUTUBE PLAYLIST DISCOVERY

### 3. Critical product decision: YouTube manages the source playlists

This is a fundamental requirement.

I do not want to manually create corresponding source playlists or feed categories inside our application.

Instead, I want to create and manage these playlists directly within YouTube.

Our application should automatically discover them using a configurable naming prefix.

Default playlist naming convention

Use the following default prefix:

Feed:

Example playlists created directly on YouTube:

* Feed: Technology
* Feed: Programming
* Feed: Business
* Feed: Finance
* Feed: Entertainment
* Feed: Education

Other playlists on my YouTube account might include:

* Favorite Music
* Holiday Videos
* Tutorials
* Personal Favorites

The application should ignore playlists that do not match the configured prefix.

Automatic category creation

When the application discovers a matching playlist, it must automatically create a corresponding feed category.

Examples:

| YouTube playlist | Application category |
| --- | --- |
| Feed: Technology | Technology |
| Feed: Programming | Programming |
| Feed: Business | Business |
| Feed: Finance | Finance |

Remove the configured prefix and surrounding whitespace when deriving the category’s display name.

The user must not be required to manually create or register these categories.

### 4. Prefix configuration

The playlist discovery prefix should be configurable per associated YouTube identity.

Default:

Feed:

A user may prefer another prefix, such as:

* Track:
* MyFeed:
* Follow:
* YT:

Store this configuration in Supabase.

For the initial implementation:

* Match the prefix at the beginning of the playlist title.
* Trim surrounding whitespace.
* Prefer case-insensitive matching.
* Require a nonempty prefix.
* Define deterministic behavior for empty category names.
* Preserve the original YouTube playlist title.
* Derive the application category label separately.

Do not hardcode the default prefix throughout the codebase.

Changing the prefix should trigger a new discovery synchronization.

Do not destructively modify the current feed configuration until the new discovery operation completes successfully.

### 5. Public versus unlisted playlists

Automatic discovery must use the official YouTube Data API.

Without OAuth:

* Public playlists belonging to a YouTube channel can be discovered using its channel ID.
* Unlisted playlists can be retrieved when their playlist IDs are known.
* Unlisted playlists cannot be automatically enumerated using the ordinary public playlist discovery endpoint.
* Private playlists require appropriate user authorization.

Therefore, the default automatic discovery workflow requires public source playlists.

Explain this clearly during onboarding.

Optional manual fallback

Retain the ability to manually link a public or unlisted playlist by URL.

This is a secondary workflow, not the primary design.

Manually linked playlists should be distinguishable from automatically discovered playlists in the database.

A manually linked playlist may remain active independently of whether it matches the discovery prefix.

Document the exact behavior in Settings.

Do not introduce Google OAuth merely to enable automatic discovery of public playlists.

### 6. YouTube is the source of truth

For automatically discovered source playlists, YouTube is authoritative for:

* Playlist existence.
* Playlist title.
* Playlist contents.
* Which channels are represented.
* Whether the playlist matches the configured prefix.

The application maintains a synchronized representation of this information.

Users should manage automatically discovered source playlists through YouTube.

Synchronization behavior

| Action on YouTube | Expected application behavior |
| --- | --- |
| Create Feed: Technology | Automatically create Technology category |
| Rename Feed: Technology to Feed: Programming | Rename the existing category |
| Rename Feed: Technology to Technology | Deactivate the automatically discovered category |
| Rename Technology to Feed: Technology | Discover and activate the category |
| Add a video | Discover or retain its creator |
| Remove a video | Reevaluate the represented channels |
| Delete a source playlist | Deactivate the corresponding category |
| Make a source playlist private | Handle loss of public access |
| Make a source playlist unlisted | Remove it from automatic discovery unless explicitly linked |

Use the YouTube playlist ID as the stable identifier.

Do not use the playlist title as a primary key.

Renaming a playlist must not create a duplicate category.

If a playlist becomes eligible again, reuse its previous association where appropriate.

A failed or incomplete API request must not be interpreted as authoritative playlist deletion.

---

## PART III — CHANNEL SELECTION AND FEEDS

### 7. Source playlists represent channels, not videos

A source playlist is effectively a channel registry.

When I add any video from a creator to a matching YouTube playlist, I am expressing the intention to follow that creator.

The actual video I add is only a way to identify the channel.

The feed should contain new uploads from that creator, not merely the specific video I added to the source playlist.

For example:

1. I discover a useful programming channel.
2. I add one of its videos to Feed: Programming.
3. Our application discovers the playlist or synchronizes its contents.
4. It resolves the video’s uploader.
5. It tracks the channel.
6. It imports recent uploads from that channel.
7. It receives future uploads through WebSub.

I do not need to subscribe to that creator through my ordinary YouTube subscriptions.

Channel membership rules

* Multiple videos from one channel in the same source playlist represent one tracked channel.
* Removing one video must not remove the channel if another video from that creator remains.
* Removing the final video representing a channel removes that channel from the corresponding category.
* A channel may belong to multiple source playlists.
* Removing a channel from one category must not remove it from other categories.
* Channel membership must be derived from complete, successful playlist scans.

### 8. General feed

The main Feed screen should default to an All view.

The All view combines every enabled external source playlist associated with the current application user.

For example:

* Technology contains channels A, B and C.
* Programming contains channels B, D and E.
* Business contains channels A, F and G.

The All view includes channels A, B, C, D, E, F and G.

Channels A and B must not be duplicated.

Their videos must appear only once in the general feed.

Feed category filters

The application automatically generates category filters from discovered source playlists.

Example:

All | Technology | Programming | Business | Finance

The user should be able to:

* View the combined feed.
* Select an individual category.
* Filter by a specific channel.
* Filter by watched status.
* Search video titles and channel names.

If multiple associated YouTube accounts have playlists with the same category name, preserve their distinct playlist IDs and provide appropriate disambiguation where necessary.

Do not accidentally merge unrelated source playlists solely because their titles match.

Feed ordering

* Newest videos first.
* Sort by actual publication time.
* Use the YouTube video ID as a deterministic secondary ordering key.
* Deduplicate videos across source playlists.
* Prioritize the last seven days in the initial presentation.
* Load older videos progressively through infinite scrolling.

---

## PART IV — TWO DIFFERENT TYPES OF PLAYLISTS

### 9. External YouTube source playlists

These playlists are created and managed on YouTube.

Their purpose is to define which creators appear in our feeds.

They are:

* Automatically discovered through the configured prefix.
* Synchronized periodically.
* Represented as categories in our application.
* Used to establish channel membership.
* Read-only from our application’s perspective.

Our application should not create, rename, delete or modify these YouTube playlists through the API in the initial release.

### 10. Internal application playlists

These playlists exist entirely inside our application.

Their purpose is to organize individual videos.

Examples:

* Watch Later
* Weekend Watching
* Programming Tutorials
* Interesting Interviews
* Favorites
* Educational Backlog

These playlists are created and managed within our application and stored in Supabase.

They do not synchronize with YouTube.

The user must be able to:

* Create playlists.
* Rename playlists.
* Delete custom playlists.
* Add individual videos.
* Remove videos.
* Reorder videos.
* Save the same video to multiple playlists.

Do not combine external source playlists and internal video playlists into a single ambiguous entity.

### 11. Watch Later

Watch Later is a default internal application playlist.

Implement it using the same generic internal playlist system.

Every application user should automatically have exactly one Watch Later playlist.

Use a stable system identifier such as watch_later.

Do not identify the playlist by its display name.

Provide a one-tap Watch Later action directly from video cards.

Opening a saved video should not automatically remove it from Watch Later unless a future explicit preference enables that behavior.

The entire feature operates independently of YouTube’s official Watch Later playlist.

---

## PART V — TECHNOLOGY STACK

### 12. Frontend

Use:

* Expo.
* React Native.
* React.
* TypeScript with strict type checking.
* Expo Router.
* Material UI (MUI) for the future web presentation.
* Redux Toolkit for shared client state.
* RTK Query for server-state queries, mutations, caching and invalidation.

### 13. Backend

Use:

* Supabase.
* PostgreSQL.
* Supabase Auth.
* Supabase Edge Functions.
* Supabase Cron.
* PostgreSQL Row Level Security.
* Supabase Realtime where appropriate.
* Supabase Queues or another durable database-backed job mechanism when justified.

### 14. External services

* YouTube Data API v3.
* YouTube WebSub / PubSubHubbub.
* Official YouTube application and website.

### 15. Development infrastructure

* GitHub.
* Codex Cloud.
* Expo Application Services (EAS).
* Automated linting.
* Automated type checking.
* Automated tests.
* GitHub Actions where appropriate.

Select current, stable and mutually compatible dependency versions.

Consult official documentation rather than relying on outdated examples.

Commit a dependency lockfile.

---

## PART VI — CROSS-PLATFORM ARCHITECTURE

### 16. Supported platforms

The initial release targets native iOS. Desktop and mobile web are planned for a later phase. Keep Expo Router routes, TypeScript logic, and data access reusable from day one. Android may be supported later.

### 17. Shared logic and platform-specific views

I want to reuse as much React and TypeScript code as possible.

However, I do not want the browser application to look like a stretched iPhone application.

I also do not want the iOS application to look like a website inside a native container.

Shared logic

Share wherever practical:

* TypeScript models.
* Database types.
* Authentication.
* Supabase queries.
* Domain logic.
* React hooks.
* Redux store configuration.
* RTK Query endpoints and generated hooks.
* Cache tags and invalidation rules.
* Feed pagination.
* Playlist operations.
* Video-open tracking.
* Form validation.
* Error handling.
* Data transformation.
* Formatting.
* User settings.
* Shared design tokens.
* Navigation destinations.

Native iOS presentation

Use React Native and platform-native controls where appropriate.

Favor:

* Native navigation.
* Native tab bars.
* Native menus.
* Native sheets.
* Native gestures.
* System icons.
* Platform typography.
* Haptic feedback.
* Safe area support.
* Accessibility.
* Light and dark appearance.

Use Apple’s Liquid Glass design through system-provided components on supported iOS versions.

Use Expo Router native tabs where supported.

Do not manually recreate Liquid Glass if native navigation provides the appearance.

Provide appropriate fallbacks on older supported iOS versions.

Future web presentation

Use Material UI components.

The browser experience should feature:

* Responsive layouts.
* Desktop-friendly navigation.
* Material UI themes.
* Responsive video grids.
* Appropriate hover interactions.
* Keyboard navigation.
* Accessible menus and dialogs.
* Mobile web responsiveness.
* Browser URL navigation.

A sidebar or navigation rail may replace the native bottom tabs on desktop.

Platform-specific module resolution

Use platform-specific files where appropriate.

Examples:

* VideoCard.native.tsx
* VideoCard.web.tsx
* useVideoCard.ts
* FeedView.native.tsx
* FeedView.web.tsx
* AppNavigation.native.tsx
* AppNavigation.web.tsx
* sessionStorage.native.ts
* sessionStorage.web.ts

Both presentation implementations must consume the same underlying hooks, models and services.

Follow current Expo Router requirements for platform-specific route files.

Prefer shared route definitions with platform-specific presentation components outside the routing directory.

Do not import web-only MUI components into native bundles.

Do not import incompatible native-only dependencies into browser execution paths.

The architectural objective is:

Same functionality. Same data. Same business logic. Platform-appropriate presentation.

### 18. Suggested project organization

* src/app/ — Expo Router routes and layouts.
* src/features/auth/ — authentication and onboarding.
* src/features/feed/ — personalized feeds.
* src/features/library/ — internal playlists.
* src/features/settings/ — application settings.
* src/features/youtube/ — account associations and source discovery.
* src/features/channels/ — tracked channel functionality.
* src/features/videos/ — shared video functionality.
* src/components/ — reusable presentation components.
* src/hooks/ — shared hooks.
* src/services/ — backend service abstractions.
* src/lib/ — infrastructure and clients.
* src/types/ — shared and generated types.
* src/theme/ — design tokens and platform themes.
* src/utils/ — utility functions.
* supabase/migrations/ — version-controlled SQL migrations.
* supabase/functions/ — Edge Functions.
* supabase/functions/_shared/ — shared backend modules.
* supabase/tests/ — database and backend tests.
* docs/ — architecture and operational documentation.

Improve this structure if appropriate, without introducing unnecessary monorepo or microservice complexity.

---

## PART VII — AUTHENTICATION AND ACCOUNT ASSOCIATION

### 19. Application authentication

Use Supabase Auth with passwordless email verification codes.

I want to avoid Google Sign-In and Google OAuth configuration initially.

Authentication flow

1. User enters email.
2. Supabase sends a one-time verification code.
3. User enters the code.
4. Supabase verifies the code.
5. Application establishes an authenticated session.
6. Session persists securely.
7. User can sign out.

Configure the email template to provide an actual verification code rather than requiring users to open a magic link.

Handle invalid codes, expired codes, resend cooldowns, network errors and session expiration.

Use platform-appropriate session storage.

Document any production SMTP requirements and authentication rate limits.

Application identity

Supabase Auth is the canonical source of application user identity.

Use the authenticated user’s UUID.

Do not unnecessarily duplicate email addresses in application tables.

Create a user profile or settings table only for application-specific fields.

### 20. Associated YouTube identities

During setup, I enter the handle or channel link for my YouTube channel so Only Feed knows where to look for the public playlists I manage. I confirm the channel once and continue managing my playlists in YouTube.

I do not want to store only playlist URLs.

Today, the application discovers source playlists. In the future, it may support additional YouTube-account-related functionality.

An application user may have multiple associated YouTube channel identities.

Store:

* Application user ID.
* Stable YouTube channel ID.
* Public display name.
* Handle, when available.
* Channel thumbnail.
* Configured playlist discovery prefix.
* Association status.
* Synchronization status.
* Association timestamps.

Use YouTube channel IDs as the stable external identity.

Do not use handles, display names or email addresses as primary YouTube identifiers.

A Google account may manage multiple YouTube channels. Model the associated YouTube channel identity rather than assuming a one-to-one relationship with Google accounts.

Associating a YouTube account

Allow the user to provide:

* A YouTube handle, such as @example.
* A YouTube channel URL.
* A YouTube channel ID.
* Optionally, an existing public or unlisted playlist URL from which its owning channel can be resolved.

Resolve the canonical channel ID using the official API.

Present the discovered channel identity to the user for confirmation.

Store the association.

After association, automatically enumerate public playlists belonging to that channel and discover matching source playlists.

Important security distinction

Resolving public YouTube channel metadata does not establish that the application user owns that channel.

Initially, associations are unverified public identity associations.

Do not claim that the user has authenticated their YouTube account.

Do not collect the user’s Google email address.

Do not grant elevated permissions based on a public association.

Distinguish between:

* Public, unverified association.
* Future OAuth-authorized association.
* Future revoked authorization.

The application user’s email and YouTube identity are independent.

Design the data model so Google OAuth can be added later without restructuring every playlist and account relationship.

### 21. Onboarding

The intended onboarding flow is:

1. User signs in through email verification.
2. Application explains the curated-feed concept.
3. User enters the handle or channel link for the YouTube channel where they manage their playlists.
4. Backend finds the channel and its permanent YouTube channel ID.
5. User confirms that Only Feed found the right channel.
6. Application proposes the default Feed: prefix.
7. User may customize the prefix.
8. Backend discovers matching public YouTube playlists.
9. Application displays discovered categories.
10. Backend discovers the creators represented by those playlists.
11. Backend starts initial imports and WebSub registrations.
12. User enters the general feed.

The user should not need to paste the URLs of every public source playlist.

Example onboarding guidance

Create a public playlist called Feed: Technology in YouTube.

Add one video from each creator you want to follow.

Our application will automatically discover the playlist and track new uploads from those creators.

You can create additional playlists whenever you want. They will automatically appear as feed categories after synchronization.

Empty onboarding state

If no matching playlists exist:

* Do not treat this as an error.
* Explain how to create a matching playlist in YouTube.
* Explain that automatic discovery requires public visibility.
* Display the user’s configured prefix.
* Provide a manual refresh button.
* Allow the user to continue into the application.

---

## PART VIII — USER EXPERIENCE

### 22. Main navigation

Use three primary navigation destinations:

1. Feed
2. Library
3. Settings

On iOS, use native bottom tabs with system Liquid Glass appearance on compatible devices.

When the web app is added, use Material UI navigation suitable for larger screens.

Do not add a separate Search tab initially.

### 23. Feed screen

The Feed is the application’s primary screen.

The default category is All.

Display:

* Automatically discovered category filters.
* Chronological video cards.
* Newest uploads first.
* Infinite scrolling.
* New, Watched and All status filters.
* Search.
* Channel filters.
* Quick Watch Later actions.
* Appropriate refresh controls.
* Synchronization status when relevant.

Preserve selected filters and scroll position when returning from YouTube.

Support loading, empty, offline and error states.

Video cards

Display:

* Thumbnail.
* Video title.
* Channel name.
* Publication date.
* Duration, when available.
* Opened/watched state.
* Watch Later state.
* Contextual actions.

Potential actions:

* Save to Watch Later.
* Remove from Watch Later.
* Add to another internal playlist.
* Mark as unwatched.
* Open channel in YouTube.
* Share video.
* Copy video link.

Secondary actions must not accidentally open the video.

Native layout

Use a clean vertical feed and efficient virtualized lists.

Future web layout

Use a responsive Material UI video grid or list.

Take advantage of additional desktop screen space.

### 24. Refresh behavior

Distinguish two types of refreshing.

Feed refresh

Retrieve fresh cached application data from Supabase.

This should be inexpensive and should not poll every YouTube channel.

Synchronize YouTube

Trigger an authenticated backend synchronization of the user’s associated YouTube accounts.

It must:

* Discover newly created matching playlists.
* Detect renamed playlists.
* Detect playlists that no longer qualify.
* Refresh the contents of matching playlists.
* Reevaluate tracked channels.
* Register subscriptions for newly tracked channels.
* Schedule initial video imports.

Provide this action in Settings and make it conveniently accessible from Feed.

Clearly communicate whether synchronization is queued, running, completed or failed.

Rate-limit repeated manual synchronization requests.

### 25. Video playback

The application is a discovery tool, not a video player.

Use canonical video URLs:

https://www.youtube.com/watch?v=VIDEO_ID

On native iOS:

* Open the official YouTube application when the operating system supports that link association.
* Fall back to the browser.

For the future web app:

* Use appropriate user-initiated browser navigation.
* Preserve application state.

Do not implement an unofficial YouTube video player.

Do not interfere with YouTube advertisements, monetization, controls or existing features.

YouTube handles playback, comments, likes and Premium functionality.

### 26. Watched video tracking

The application maintains its own video-open history.

The standard YouTube Data API does not expose the user’s actual personal watch history.

Product decision

When I tap a video, automatically treat it as watched for feed organization purposes.

I do not want to manually mark videos as watched.

The underlying technical state should be called opened or equivalent, because we cannot establish whether the user finished watching.

The UI may use the more familiar label Watched.

Explain the distinction in Settings.

Opening workflow

1. Update the local opened state optimistically.
2. Persist or durably queue the state change in Supabase.
3. Open the official YouTube URL.
4. Synchronize opened state across devices.
5. Retry failed persistence where appropriate.

Do not unnecessarily delay playback while waiting for the database.

Ensure mutations are not lost when the application moves into the background or a browser navigates away.

Handle failed link opening accurately.

Filters

* New — videos not previously opened.
* Watched — videos previously opened.
* All — videos regardless of status.

Watched state must be shared across all categories.

Opening a video in Technology should also mark it as watched in All and any other category containing the video.

Allow an optional Mark as Unwatched action for accidental openings.

Do not mark videos as watched merely because their thumbnails were displayed.

### 27. Library screen

The Library contains:

* Default Watch Later playlist.
* Custom internal playlists.
* Previously opened videos.
* Future authorized local-media features.

Support playlist creation, renaming, deletion, item addition, item removal and reordering.

Deleting an internal playlist must not delete unrelated playlists or shared video metadata.

### 28. Settings screen

Application account

* Current authenticated user.
* Email.
* Sign out.
* Account deletion.

Associated YouTube accounts

* Associated channel identities.
* Channel names and handles.
* Channel thumbnails.
* Association status.
* Add another YouTube identity.
* Remove an associated identity.

Automatic playlist discovery

* Configured prefix per YouTube account.
* Edit prefix.
* Explain public playlist visibility requirements.
* List automatically discovered source playlists.
* Show derived category labels.
* Show discovered channel counts.
* Show last successful discovery.
* Show last successful playlist synchronization.
* Show synchronization errors.
* Synchronize now.
* Open a source playlist in YouTube.

Do not require users to manually create corresponding categories.

Manually linked playlists

* Optional manual URL linking for public or unlisted playlists.
* Distinguish these from automatic sources.
* Allow removal of manual associations.

Tracked channels

* View discovered channels.
* View source playlists containing each channel.
* Open channels in YouTube.
* Show relevant synchronization status.

Preferences

* Default feed status filter.
* Default category, if desired.
* Initial feed time window.
* Appearance.
* System, light and dark modes.

Privacy and information

* Privacy policy.
* Terms of use.
* Explanation of YouTube integration.
* Explanation of watched-state tracking.
* Account deletion.
* Data deletion information.
* Application version.

---

## PART IX — YOUTUBE DATA API

### 29. API authentication

Use the official YouTube Data API v3.

A developer-owned Google Cloud project and API key are required for ordinary public Data API requests.

Application users do not need their own API keys or Google OAuth authorization.

Store the API key only in Supabase backend secrets.

Never expose it in frontend bundles.

Restrict the key to the necessary API where supported.

Document quota limits and key rotation.

### 30. Resolving YouTube identities

Use channels.list with supported filters such as:

* id
* forHandle
* forUsername, where relevant

Resolve and persist the canonical YouTube channel ID.

If associating an identity through a playlist URL, use playlists.list to resolve its owning channel.

Avoid expensive search endpoints for ordinary identity resolution.

### 31. Automatic playlist enumeration

Use playlists.list with the associated YouTube channel ID.

Example conceptual request:

GET https://www.googleapis.com/youtube/v3/playlists?part=snippet,status,contentDetails&channelId=CHANNEL_ID&maxResults=50&key=API_KEY

Retrieve every required page.

Do not assume the account owns fewer than 50 public playlists.

Apply prefix filtering after retrieving playlist metadata.

Only matching playlists should become automatically tracked sources.

The API’s playlist enumeration and prefix matching must be implemented on the backend.

The frontend should read synchronized results from Supabase.

### 32. Discovering channels from playlist contents

Use playlistItems.list.

Retrieve all required pages.

Critical uploader distinction

The channel that owns a playlist is not necessarily the channel that uploaded each video.

When discovering creators:

* Use snippet.videoOwnerChannelId where available.
* Fall back to batched videos.list requests to resolve the actual uploader.
* Do not confuse snippet.channelId with the video’s uploader.
* Deduplicate creator channel IDs.
* Handle unavailable or deleted videos gracefully.

Do not silently remove existing relationships because a temporary failure prevented uploader resolution.

### 33. Retrieving channel uploads

Every ordinary YouTube channel has an associated uploads playlist.

Use channels.list with the relevant content details to obtain its uploads playlist ID.

Store the uploads playlist ID.

Use playlistItems.list to retrieve recent uploads.

Avoid search.list as the standard upload discovery mechanism.

Batch channels.list and videos.list requests where supported.

Fetch only the fields needed by the application.

Use bounded pagination.

### 34. Video metadata

Store the minimum useful metadata:

* YouTube video ID.
* Creator channel ID.
* Title.
* Publication timestamp.
* Thumbnail URL.
* Duration, when available.
* Availability status.
* Relevant live or upcoming status.
* Metadata refresh timestamp.

Do not store actual audiovisual files.

Use official thumbnail URLs where available.

Do not download thumbnails into Supabase Storage unnecessarily.

Load thumbnails from YouTube’s CDN.

A conventional fallback URL, where appropriate, is:

https://i.ytimg.com/vi/VIDEO_ID/hqdefault.jpg

Do not assume every video has a maximum-resolution thumbnail.

WebSub provides basic metadata, but additional information such as duration may require Data API enrichment.

Batch enrichment requests.

---

## PART X — WEBSUB, POLLING AND RECONCILIATION

### 35. Synchronization architecture

The application requires four distinct mechanisms.

A. YouTube account discovery polling

Discover public playlists matching the configured prefix.

Detect source playlist creation, renaming, deletion and eligibility changes.

B. Source playlist contents polling

Discover which creators are represented by each source playlist.

Detect channel membership additions and removals.

C. WebSub notifications

Receive new uploads and supported metadata updates from tracked creator channels.

D. Channel reconciliation polling

Recover missed notifications and refresh authoritative metadata.

Do not confuse these mechanisms.

WebSub is the fast event-driven path.

Polling is required for source discovery and reliability.

PostgreSQL provides the durable application data and metadata cache.

### 36. What WebSub supports

Use the documented YouTube WebSub integration.

Documented notifications include:

* New video uploads.
* Video title changes.
* Video description changes.

Do not assume WebSub supports:

* Arbitrary source playlist creation.
* Playlist renaming.
* Playlist contents changes.
* Every deletion or privacy change.
* Personal watch history.
* All account activity.

Therefore, poll associated YouTube accounts and matching source playlists.

Do not implement undocumented playlist WebSub mechanisms.

### 37. One WebSub subscription per unique creator

Register one WebSub subscription per unique tracked YouTube channel, subject to applicable policy review.

If multiple playlists or users follow the same channel, do not register duplicate subscriptions unnecessarily.

For example:

* 100 users follow the same creator.
* That creator appears across 250 source playlists.
* Our backend should ordinarily need one WebSub subscription for that channel.

When the last active relationship disappears, schedule eventual unsubscription.

Use a configurable grace period if appropriate.

Do not unsubscribe a channel still followed through another playlist or application user.

### 38. WebSub registration

Use the documented YouTube channel feed topic:

https://www.youtube.com/feeds/videos.xml?channel_id=CHANNEL_ID

Use the official Google WebSub hub:

https://pubsubhubbub.appspot.com/subscribe

Verify the current registration parameters against official documentation.

Public channel WebSub subscriptions do not require Google OAuth or channel-owner authorization.

Do not unnecessarily include the Data API key.

WebSub itself does not consume ordinary YouTube Data API quota.

However, do not assume Google guarantees unlimited subscriptions or unrestricted request rates.

Use bounded concurrency, retries and backoff.

### 39. Supabase webhook

Implement a public Supabase Edge Function.

Suggested name:

youtube-webhook

Example callback:

https://PROJECT_REF.supabase.co/functions/v1/youtube-webhook

The WebSub hub will not provide a Supabase user JWT.

Disable default JWT verification specifically for the webhook using the current supported Supabase configuration.

Do not disable authentication globally.

The webhook must independently validate incoming requests.

GET — verification challenges

* Validate the requested topic.
* Validate the subscription mode.
* Match the challenge to an expected pending subscription, renewal or unsubscription.
* Reject unexpected challenges.
* Persist confirmation status.
* Record granted lease duration where applicable.
* Return the exact challenge according to the WebSub protocol.

POST — upload notifications

* Enforce body-size limits.
* Validate content.
* Verify signatures using supported signing secrets.
* Use the exact raw body for signature verification.
* Safely parse Atom XML.
* Prevent unsafe external XML entity processing.
* Extract video and channel identities.
* Confirm the event relates to a known subscription.
* Durably persist the event or process it transactionally.
* Return the appropriate HTTP response.

Do not acknowledge success before the event has been durably saved.

Event processing

For low initial volume, transactional upserts may be sufficient.

If using a durable event inbox or queue:

* Acknowledge only after successful insertion.
* Make workers retryable.
* Track attempts.
* Handle invalid or permanently failed events.
* Implement appropriate retention.

Do not rely solely on volatile background tasks.

### 40. Idempotency

Webhook events may be duplicated, delayed or delivered out of order.

Use YouTube video IDs as unique identities.

Use database upserts.

Prevent older metadata updates from incorrectly overwriting newer authoritative information.

Share ingestion logic across:

* WebSub events.
* Initial imports.
* Reconciliation.
* Historical backfills.
* Metadata refresh.

Do not create separate inconsistent ingestion implementations.

### 41. Subscription lifecycle

WebSub subscriptions expire.

Store the actual lease duration granted by the hub.

Track:

* Channel ID.
* Topic URL.
* Subscription state.
* Requested timestamp.
* Confirmation timestamp.
* Last renewal timestamp.
* Lease duration.
* Expiration timestamp.
* Last notification timestamp.
* Retry count.
* Next retry timestamp.
* Last error.

Suggested states:

* Pending.
* Active.
* Renewal pending.
* Expired.
* Failed.
* Unsubscribing.
* Inactive.

Renew subscriptions sufficiently before expiry.

Apply jitter to avoid renewing every subscription simultaneously.

Use exponential backoff for transient failures.

Automatically recover expired subscriptions.

A lack of notifications does not necessarily mean a subscription is broken; the channel may simply not have published anything.

### 42. Automatic account and playlist discovery synchronization

Suggested initial frequency:

Every 30 minutes per associated YouTube account.

Make this configurable.

Account discovery process

1. Load the associated YouTube channel ID and configured prefix.
2. Enumerate public playlists using all required API pages.
3. Identify eligible playlists.
4. Compare with previously discovered source records.
5. Create newly discovered source associations.
6. Update existing titles and derived labels.
7. Reactivate eligible previously known playlists.
8. Deactivate automatic sources that no longer qualify.
9. Preserve separately linked manual sources.
10. Schedule contents synchronization for active sources.
11. Record discovery status and timestamps.

Do not replace the previous discovery snapshot until enumeration completes successfully.

If an API page fails, preserve previous valid source associations.

Handle concurrent manual and scheduled synchronizations safely.

Playlist contents synchronization

For every active source playlist:

1. Retrieve all required playlist item pages.
2. Resolve actual video creators.
3. Construct the complete channel membership set.
4. Compare with existing channel relationships.
5. Add newly discovered channels.
6. Remove channels no longer represented.
7. Ensure required channel metadata exists.
8. Register missing WebSub subscriptions.
9. Schedule recent-history imports for new channels.
10. Evaluate channels that may no longer require subscriptions.
11. Update synchronization status.

Avoid unnecessary API requests for nonmatching playlists.

Do not fetch contents from every playlist on the user’s YouTube account.

Only fetch contents from eligible or explicitly linked source playlists.

### 43. Initial channel backfill

When a creator becomes newly tracked:

* Resolve its uploads playlist.
* Import recent uploads.
* Register WebSub.
* Persist ingestion and subscription state.
* Reconcile overlapping data to prevent races between import and notification delivery.

Suggested initial history window:

Last 30 days.

The UI should prioritize the last seven days.

These are configurable defaults, not permanent constraints.

Do not import every historical video from every newly tracked channel by default.

### 44. Periodic reconciliation

WebSub is not a guaranteed event delivery mechanism.

The backend may be down, subscriptions may expire, or individual notifications may fail.

Implement periodic reconciliation from day one.

Suggested initial frequency:

Once every 24 hours per actively tracked creator.

Distribute jobs across the day.

Reconciliation process

1. Read the channel’s last successful reconciliation watermark.
2. Retrieve recent uploads from its uploads playlist.
3. Paginate until the required historical boundary is reached.
4. Include an overlap with the previously synchronized period.
5. Upsert missing and updated videos.
6. Refresh relevant metadata.
7. Check availability where appropriate.
8. Update the successful reconciliation checkpoint.

Do not use the last webhook notification timestamp as the sole reconciliation cursor.

A later event may have arrived after an earlier event was missed.

Outage recovery

If the backend has been down for several days, cover the entire missing period.

Do not assume that the first uploads page contains every missing video.

Support bounded, resumable pagination.

Do not advance the successful watermark after a partial or failed scan.

The system should automatically recover from missed notifications without requiring users to repair subscriptions manually.

### 45. Historical backfill and infinite scrolling

Normal feed requests should read Supabase.

Do not query every YouTube channel whenever the application opens.

Do not query YouTube for every ordinary page of infinite scrolling.

Use stable cursor-based pagination.

A suitable cursor combines:

* Publication timestamp.
* YouTube video ID.

Suggested page size: 25 videos.

When older cached history is exhausted, offer or schedule bounded historical backfill.

Track historical coverage per channel.

Do not imply that incomplete historical coverage is exhaustive.

Handle new videos arriving while the user is scrolling.

### 46. API efficiency

Implement:

* Batched metadata requests.
* Bounded concurrency.
* Job deduplication.
* Request timeouts.
* Exponential backoff.
* Quota accounting.
* Configurable synchronization intervals.
* Appropriate quota-exhaustion handling.

Verify current quota allowances and costs.

When quota is exhausted:

* Continue serving valid cached data.
* Display appropriate freshness information.
* Defer nonessential jobs.
* Resume safely when quota becomes available.

Do not circumvent quota enforcement.

---

## PART XI — DATABASE ARCHITECTURE

### 47. General principles

Use PostgreSQL through Supabase.

Separate:

* Application identity.
* Associated YouTube identity.
* Automatically discovered external source playlists.
* Manually linked source playlists.
* Creator channels.
* Video metadata.
* User-specific opened state.
* Internal application playlists.
* Synchronization infrastructure.

Prefer shared channel and video metadata where permitted by applicable YouTube policies.

Use user-specific relationship tables rather than unnecessarily duplicating metadata.

Use foreign keys, unique constraints, indexes and RLS.

The following schema is a proposal to refine before implementation.

### 48. Application users

Use existing Supabase auth.users.

The UUID is the canonical application user ID.

Email remains managed by Supabase Auth.

Do not directly expose the Auth users table.

### 49. User profiles

Suggested table: user_profiles

Fields:

* user_id
* display_name
* appearance
* default_feed_filter
* default_feed_window_days
* created_at
* updated_at

### 50. YouTube account associations

Suggested table: youtube_accounts

Fields:

* id
* user_id
* youtube_channel_id
* association_status
* playlist_prefix, default Feed:
* automatic_discovery_enabled
* discovery_status
* last_discovery_started_at
* last_successful_discovery_at
* next_discovery_at
* last_discovery_error
* associated_at
* updated_at

Unique constraint:

(user_id, youtube_channel_id)

The same public channel identity may be associated with multiple application users.

Do not enforce exclusive ownership based on an unverified association.

### 51. External source playlists

Suggested table: youtube_source_playlists

Fields:

* id
* youtube_account_id
* youtube_playlist_id
* original_title
* category_label
* visibility
* automatically_discovered
* manually_linked
* active
* first_discovered_at
* last_confirmed_at
* deactivated_at
* deactivation_reason
* sync_status
* last_sync_started_at
* last_successful_sync_at
* next_sync_at
* last_sync_error
* metadata_refreshed_at
* created_at
* updated_at

Unique constraint:

(youtube_account_id, youtube_playlist_id)

Allow both discovery origins when a playlist has been automatically discovered and explicitly linked.

Removing automatic eligibility must not silently remove an intentional manual association.

For automatically discovered sources, derive the category label from the YouTube title.

Do not rely on manual category naming.

### 52. YouTube channels

Suggested table: youtube_channels

Fields:

* youtube_channel_id — primary key.
* title
* handle
* thumbnail_url
* uploads_playlist_id
* metadata_refreshed_at
* created_at
* updated_at

Use this entity for creator metadata and associated YouTube identity metadata where appropriate.

### 53. External playlist channel relationships

Suggested table: youtube_source_playlist_channels

Fields:

* source_playlist_id
* youtube_channel_id
* first_discovered_at
* last_confirmed_at

Composite primary key:

(source_playlist_id, youtube_channel_id)

This mapping determines which creators belong to each feed category.

Introduce staging tables or equivalent transactional mechanisms if necessary for complete and safe synchronization.

Inactive source playlists must not contribute channels to active feeds.

### 54. YouTube videos

Suggested table: youtube_videos

Fields:

* youtube_video_id — primary key.
* youtube_channel_id
* title
* published_at
* youtube_updated_at
* duration_seconds
* thumbnail_url
* availability_status
* live_broadcast_status
* first_discovered_at
* metadata_refreshed_at
* created_at
* updated_at

Use appropriate indexes for:

* Channel and publication date.
* Publication date and video ID.
* Metadata refresh scheduling.
* Availability filtering.

Do not store audiovisual files.

### 55. User-specific video state

Suggested table: user_video_state

Fields:

* user_id
* youtube_video_id
* first_opened_at
* last_opened_at
* open_count, optional.
* created_at
* updated_at

Composite primary key:

(user_id, youtube_video_id)

Define consistent reset-to-unwatched semantics.

Opened state must be independent of feed category and playlist membership.

### 56. Internal playlists

Suggested table: user_playlists

Fields:

* id
* user_id
* name
* description
* system_key
* sort_order
* created_at
* updated_at

Use system_key = watch_later for the default playlist.

Enforce at most one Watch Later playlist per user.

Create it idempotently.

Do not allow accidental deletion of required system playlists.

### 57. Internal playlist items

Suggested table: user_playlist_items

Fields:

* playlist_id
* youtube_video_id
* position or ordering key.
* added_at
* updated_at

Composite primary key:

(playlist_id, youtube_video_id)

Prevent duplicate entries within the same playlist.

Allow the same video to exist in different playlists.

### 58. WebSub subscriptions

Suggested table: youtube_websub_subscriptions

Fields:

* youtube_channel_id — primary key.
* topic_url
* status
* requested_at
* confirmed_at
* last_renewed_at
* lease_seconds
* expires_at
* last_notification_at
* retry_count
* next_retry_at
* last_error
* created_at
* updated_at

Store signing secrets securely outside normal user-readable tables.

This table is backend-only.

### 59. Channel synchronization state

Suggested table: youtube_channel_sync_state

Fields:

* youtube_channel_id — primary key.
* last_reconciliation_started_at
* last_successful_reconciliation_at
* reconciliation_watermark
* next_reconciliation_at
* oldest_backfilled_at
* historical_page_token
* historical_backfill_complete
* sync_status
* retry_count
* last_error
* updated_at

Keep WebSub lifecycle state separate from reconciliation state.

Handle rejected or obsolete pagination tokens safely.

### 60. Durable jobs

Use Supabase Queues or an appropriate database-backed job mechanism when justified.

Logical job types:

* Discover account source playlists.
* Synchronize source playlist contents.
* Register WebSub subscription.
* Renew WebSub subscription.
* Unsubscribe from channel.
* Import recent channel history.
* Reconcile channel.
* Backfill older channel history.
* Refresh video metadata.
* Refresh channel metadata.
* Clean expired cached metadata.

Include appropriate scheduling, retry, lease, deduplication and failure semantics.

Avoid unnecessarily complex job frameworks.

Ensure interrupted work can recover.

### 61. Relationship overview

* Application user → many YouTube account associations.
* YouTube account → many external source playlists.
* External source playlist → many tracked creator channels.
* Creator channel → many external source playlists.
* Creator channel → many videos.
* Creator channel → one WebSub subscription.
* Creator channel → one synchronization state.
* Application user → many opened video records.
* Application user → many internal playlists.
* Internal playlist → many individual videos.

Removing a user-owned relationship must not delete resources still required by other users.

Preserve user-owned internal playlists and opened-state information when external sources are removed, subject to applicable data retention requirements.

---

## PART XII — BACKEND SERVICES

### 62. Suggested Supabase Edge Functions

These are logical responsibilities, not necessarily separate deployments.

link-youtube-account

* Authenticate the application user.
* Validate handle, channel URL or channel ID.
* Resolve public identity.
* Create or reuse account association.
* Persist discovery prefix.
* Schedule automatic source discovery.

discover-source-playlists

* Enumerate the associated channel’s public playlists.
* Apply prefix rules.
* Create and update source associations.
* Detect renamed or ineligible sources.
* Schedule contents synchronization.

link-youtube-playlist

Optional manual fallback.

* Validate playlist URL.
* Resolve metadata and owner.
* Create or reuse association.
* Record manual discovery origin.
* Schedule synchronization.

sync-source-playlist

* Retrieve source playlist contents.
* Discover actual uploader channels.
* Reconcile channel membership.
* Schedule imports and subscription changes.

youtube-webhook

* Public WebSub verification endpoint.
* Receive and validate notifications.
* Durably ingest events.

manage-websub-subscriptions

* Register, renew and unsubscribe.
* Recover expired subscriptions.

reconcile-channels

* Recover missed notifications.
* Refresh authoritative upload metadata.

backfill-channel-history

* Retrieve bounded older history.
* Manage pagination and coverage state.

refresh-youtube-metadata

* Refresh stale channel and video metadata.
* Detect unavailable content.
* Enforce applicable retention requirements.

process-jobs

* Process durable tasks.
* Handle retries.
* Prevent unnecessary duplicate or overlapping work.

Keep backend-only functions appropriately authenticated.

### 63. Supabase Cron

Suggested schedules:

* Account playlist discovery: approximately every 30 minutes.
* Active source playlist contents: approximately every 30 minutes.
* WebSub renewal checks: approximately hourly.
* Channel reconciliation: approximately every 24 hours.
* Metadata refresh: according to applicable freshness requirements.
* Failed job recovery: regularly.
* Cleanup and retention enforcement: daily.

Use a central dispatcher to select work that is due.

Avoid creating a separate Cron job for each account, playlist or channel.

Avoid assuming Edge Functions can execute indefinitely.

### 64. Feed query

Create an efficient authenticated database query, RPC function or appropriate server endpoint.

The query should:

1. Identify the authenticated application user.
2. Resolve their active external source playlists.
3. Apply selected category filters.
4. Resolve distinct tracked channel IDs.
5. Retrieve matching videos.
6. Join user-specific opened state.
7. Resolve Watch Later membership.
8. Apply relevant filters.
9. Sort chronologically.
10. Return a bounded page and continuation cursor.

Do not duplicate videos across categories.

Do not retrieve entire database tables into frontend memory.

Avoid N+1 queries.

### 65. Realtime

Supabase Realtime may notify the application when relevant videos arrive.

Realtime is an optimization, not the sole consistency mechanism.

Refresh correctly after reconnecting.

Do not expose unrelated users’ data.

Avoid subscribing all clients to unrestricted global changes.

A New Videos Available banner may be preferable to inserting cards while the user is reading older content.

---

## PART XIII — SECURITY AND COMPLIANCE

### 66. Row Level Security

Enable RLS on relevant exposed tables.

User-owned data must be accessible only to its authenticated owner.

Protect:

* Profiles.
* YouTube account associations.
* Prefix configuration.
* Source playlist associations.
* Playlist-channel relationships.
* Opened history.
* Internal playlists.
* Internal playlist items.

Authorize child entities through their parent ownership where appropriate.

Backend operational tables must not be directly accessible to ordinary users.

Do not rely on frontend filtering for security.

Derive user identity from authenticated sessions.

For security-definer database functions:

* Minimize privileges.
* Use a safe explicit search path.
* Validate authorization.
* Restrict execution permissions.
* Test cross-user access attempts.

### 67. Secrets

Potential frontend-safe variables:

* EXPO_PUBLIC_SUPABASE_URL
* EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY

Backend-only secrets:

* YOUTUBE_API_KEY
* Appropriate privileged Supabase credentials.
* WebSub signing secrets.
* Internal job authentication secrets.
* SMTP credentials where required.

Never expose backend secrets through EXPO_PUBLIC_ variables.

Do not commit credentials.

Provide .env.example.

### 68. Input validation

Validate:

* YouTube channel handles.
* Channel URLs.
* Playlist URLs.
* Playlist prefixes.
* Channel IDs.
* Video IDs.
* WebSub XML payloads.

Use proper URL parsing.

Do not fetch arbitrary user-supplied URLs.

Construct official API requests from validated identifiers.

Prevent SSRF.

Apply appropriate request size limits and rate limits.

Use parameterized database queries.

Do not log secrets or unnecessary personal data.

### 69. YouTube policies

Review current official YouTube API Services Terms of Service and Developer Policies before finalizing implementation and before public distribution.

In particular, review:

* API data aggregation restrictions.
* Shared metadata caching.
* Metadata storage and refresh requirements.
* Restrictions on recreating core YouTube experiences without significant independent value.
* YouTube branding and attribution.
* Privacy disclosures.
* User data deletion.
* Unauthorized audiovisual downloads.
* Undocumented APIs.
* Quota compliance.

The application’s independent product value is:

* User-defined channel selection through playlist naming conventions.
* Automatic discovery of purpose-specific curated feeds.
* Independent video organization.
* Cross-device opened-state management.
* Internal application playlists.
* Personal viewing workflows.

Do not assume these features automatically establish policy compliance.

Evaluate whether the proposed combined feed and shared metadata cache comply with the applicable policies.

If a material requirement conflicts with policy, document the issue and propose a compliant alternative before public distribution.

Metadata freshness

Verify current retention requirements.

YouTube API policies generally require applicable cached metadata to be refreshed or deleted within a prescribed period, commonly 30 days.

Implement appropriate refresh and cleanup jobs.

Keep metadata freshness timestamps.

Distinguish third-party cached metadata from application-owned organization data.

Older saved videos may still require metadata validation.

Do not indefinitely retain unavailable or expired metadata without justification.

### 70. Privacy

Treat the following as private application-user data:

* Email.
* Associated YouTube identity configuration.
* Playlist prefix preferences.
* Source playlist associations.
* Opened-video history.
* Internal playlists.
* User preferences.

A publicly visible YouTube playlist may still form part of a user’s private application configuration.

Do not expose unnecessary associations to other users.

Provide appropriate privacy disclosures, terms, account deletion and data deletion mechanisms.

Review applicable GDPR and other privacy requirements.

---

## PART XIV — FUTURE FUNCTIONALITY

### 71. Future Google OAuth

Do not implement Google OAuth initially.

Potential future functionality:

* Verified YouTube account associations.
* Private playlist discovery.
* Private playlist access.
* Authorized changes to YouTube playlists.
* Additional officially supported account-specific capabilities.

Do not promise access to actual YouTube watch history unless an appropriate official API becomes available.

### 72. Native push notifications

Potential future functionality:

* Selected creator upload notifications.
* Priority channels.
* Daily or weekly digests.
* Watch Later reminders.

WebSub notifies our backend.

Device push notifications are a separate system.

Do not confuse the two.

### 73. Additional filters

Potential future functionality:

* Video duration.
* Shorts.
* Live videos.
* Upcoming premieres.
* Saved status.
* More advanced search.

Do not assume duration alone accurately identifies YouTube Shorts.

Verify supported classification methods.

### 74. Advanced organization

Possible future additions:

* Notes.
* Tags.
* Priorities.
* Learning queues.
* Favorites.
* Weekly watch planning.
* Shared internal playlists.
* Reminders.
* Additional media sources.

Use the generic internal playlist foundation.

Do not create speculative tables for every possible future feature.

### 75. Local media and downloads

I may eventually want client-side media download and offline organization functionality.

The original intent is that large audiovisual files remain on the device rather than passing through Supabase.

Do not implement unauthorized YouTube downloads, unofficial extraction tools or YouTube screen-recording workarounds.

Use the official YouTube application for supported YouTube offline-download functionality.

Potential compliant future features:

* Importing user-owned media.
* Downloading from authorized sources.
* Local media storage.
* Local media playback.

These features are outside initial scope.

---

## PART XV — PERFORMANCE AND RELIABILITY

### 76. Frontend performance

Use:

* Virtualized native lists.
* Efficient image loading.
* Stable keys.
* Lazy-loaded browser thumbnails.
* RTK Query caching and tag-based invalidation.
* Cursor pagination.
* Optimistic user-state mutations.
* Selective query invalidation.
* Debounced search.
* Appropriate loading skeletons.
* Preserved navigation and scroll state.

Do not fetch all historical videos into memory.

Do not block the entire interface on slow external synchronization.

### 77. Backend performance

Use:

* Efficient indexes.
* Batched API requests.
* Bounded concurrency.
* Idempotent operations.
* Durable work scheduling.
* Shared channel subscriptions where permitted.
* Appropriate metadata caching.
* Resumable jobs.
* Bounded execution times.

Avoid:

* One WebSub subscription per user per creator.
* One API request per video card.
* Polling every channel whenever Feed opens.
* Fetching contents of unrelated YouTube playlists.
* Unnecessary repeated full historical imports.
* Duplicate metadata.
* Unbounded background execution.

### 78. Failure handling

Design for:

* Supabase downtime.
* Edge Function failures.
* Expired WebSub subscriptions.
* Missed notifications.
* Duplicate notifications.
* Invalid XML.
* YouTube API errors.
* Quota exhaustion.
* Network interruptions.
* Deleted or private videos.
* Deleted or inaccessible playlists.
* Partial playlist enumeration.
* Partial playlist contents synchronization.
* Invalid historical pagination tokens.
* Concurrent jobs.
* Failed authentication emails.
* Expired sessions.
* Failed opened-state persistence.
* Failed external video navigation.

Never wipe a valid feed solely because a temporary synchronization attempt failed.

### 79. Observability

Track operational metrics such as:

* Number of associated YouTube identities.
* Number of discovered source playlists.
* Number of active source playlists.
* Number of tracked creator channels.
* Number of active WebSub subscriptions.
* Expiring subscriptions.
* Failed registrations.
* Last successful account discovery.
* Last successful playlist synchronization.
* Last successful channel reconciliation.
* Webhook processing failures.
* Failed jobs.
* Estimated API quota consumption.
* Metadata freshness.

Avoid unnecessary personal data in logs.

Do not introduce creator analytics that conflict with YouTube policies.

---

## PART XVI — TESTING

### 80. Engineering standards

Use:

* Strict TypeScript.
* Clear domain models.
* Small understandable modules.
* Explicit error handling.
* Version-controlled migrations.
* Automated tests.
* Reproducible dependency installation.
* Consistent code formatting.

Avoid premature microservices, duplicated platform logic and unverified external API assumptions.

### 81. Unit tests

Test:

* YouTube channel URL parsing.
* Handle resolution inputs.
* Playlist URL parsing.
* Prefix matching.
* Prefix removal.
* Case and whitespace handling.
* Derived category names.
* Channel deduplication.
* Correct uploader identification.
* Feed cursor encoding and decoding.
* Date grouping.
* Watched-state transitions.
* Watch Later membership.
* Playlist operations.
* WebSub XML parsing.
* Verification challenges.
* Signature validation.
* Subscription renewal scheduling.
* Retry calculations.
* Reconciliation watermarks.

### 82. Database tests

Test:

* RLS policies.
* Cross-user isolation.
* Foreign key constraints.
* Unique constraints.
* Default Watch Later creation.
* Duplicate source association prevention.
* Duplicate playlist-item prevention.
* Duplicate video prevention.
* Channel deduplication across sources.
* Correct handling of inactive sources.
* Feed filtering.
* Stable chronological pagination.
* User deletion.
* Playlist deletion.
* Shared resource preservation.

### 83. Backend integration tests

Test:

* Associating a public YouTube channel.
* Discovering public playlists.
* Filtering by prefix.
* Discovering playlists across multiple API pages.
* Creating a newly discovered category.
* Renaming an existing category without duplication.
* Removing a prefix.
* Restoring a prefix.
* Changing the configured discovery prefix.
* Handling identical titles with different playlist IDs.
* Handling deleted or inaccessible playlists.
* Manually linking an unlisted playlist.
* Preserving manual sources independently of automatic discovery.
* Failed partial account discovery.
* Failed partial playlist synchronization.
* Discovering duplicate creator channels.
* Removing one of multiple videos representing a creator.
* Removing the last video representing a creator.
* WebSub registration.
* Valid and invalid verification challenges.
* Valid and invalid notifications.
* Duplicate and out-of-order notifications.
* Subscription renewal.
* Expired subscription recovery.
* Missed-event reconciliation.
* Quota exhaustion.
* Interrupted historical backfill.

### 84. Frontend tests

Test:

* Email authentication.
* Account association.
* Onboarding.
* Prefix configuration.
* Automatic category discovery.
* Empty-source onboarding.
* General feed.
* Individual category filtering.
* Infinite scrolling.
* Watch Later.
* Custom internal playlists.
* Video opening.
* Cross-category watched state.
* Resetting watched status.
* Manual synchronization.
* Synchronization progress and failures.
* Sign out.

When the web app is added, test platform presentation separation and use browser automation where practical.

Verify the actual native build separately when an iOS execution environment becomes available.

Do not claim native visual verification based solely on browser tests.

### 85. Continuous integration

Configure appropriate checks for:

* Reproducible dependency installation.
* Type checking.
* Linting.
* Formatting.
* Unit tests.
* Backend tests.
* Web builds once the web app is added.
* Migration validation.
* Native compatibility where feasible.

The repository should remain buildable after each implementation phase.

---

## PART XVII — CLOUD DEVELOPMENT AND DEPLOYMENT

### 86. GitHub and Codex Cloud

All development will take place through GitHub and Codex Cloud.

Inspect the repository before initialization.

Create the Expo TypeScript application if necessary.

Preserve existing useful work.

Do not assume I can run commands locally.

### 87. Supabase setup

Provide mobile-browser-compatible instructions for:

* Creating a Supabase project.
* Obtaining the project URL.
* Obtaining the frontend publishable key.
* Configuring backend secrets.
* Applying migrations.
* Deploying Edge Functions.
* Configuring email verification templates.
* Configuring SMTP.
* Configuring Cron.
* Inspecting logs.
* Testing the public webhook.
* Verifying the deployed backend.

Automate safe deployment steps when your environment and permissions support them.

Otherwise, provide precise instructions.

### 88. Google Cloud setup

Provide instructions for:

* Creating a Google Cloud project.
* Enabling YouTube Data API v3.
* Creating an API key.
* Restricting the key.
* Reviewing quota.
* Adding the key to Supabase secrets.
* Testing public channel and playlist discovery.

Do not require a Google OAuth consent screen for initial public-data integration.

Application users should not need their own Google Cloud projects.

### 89. Future web deployment

Deploy the web application through an appropriate hosting service supporting Expo web output.

Prefer simple GitHub-integrated deployment.

Document:

* Build command.
* Output directory.
* Environment variables.
* Routing configuration.
* Preview deployment.
* Production deployment.
* Authentication configuration.

The deployed browser application must use Material UI presentation.

Verify direct navigation to supported routes.

### 90. Native iOS deployment

Use Expo Application Services for cloud-based builds where appropriate.

I do not have a Mac.

Document:

* Expo account setup.
* EAS project setup.
* Build profiles.
* Application identifier.
* Environment variables.
* Development builds.
* Preview builds.
* TestFlight distribution.
* Production builds.
* Apple Developer enrollment.
* Signing and device registration requirements.

Explain unavoidable external account or payment requirements.

Do not promise distribution without the necessary credentials and enrollment.

---

## PART XVIII — IMPLEMENTATION ROADMAP

### 91. Phase 0 — Foundation

* Inspect repository.
* Initialize Expo TypeScript application if needed.
* Configure Expo Router.
* Configure strict TypeScript.
* Establish project directories.
* Establish shared logic architecture.
* Set up the shared Redux Toolkit store and RTK Query.
* Keep routes and shared logic separate from native presentation so web can reuse them later.
* Establish native navigation.
* Create Feed, Library and Settings shell.
* Create documentation.
* Configure automated checks.

Deliverable: Working native iOS application shell.

### 92. Phase 1 — Supabase and authentication

* Establish Supabase integration.
* Create initial migrations.
* Configure RLS.
* Implement email verification codes.
* Implement session persistence.
* Implement authenticated routing.
* Implement default Watch Later creation.
* Implement user settings.
* Test isolation.

Deliverable: Secure authenticated application foundation.

### 93. Phase 2 — YouTube identity and automatic source discovery

* Implement server-side YouTube Data API integration.
* Resolve handles and channel URLs.
* Implement YouTube identity associations.
* Implement configurable playlist prefixes.
* Enumerate public playlists.
* Automatically create source playlist associations.
* Derive feed category labels.
* Handle playlist renaming and deletion.
* Implement manual fallback for unlisted playlists.
* Discover actual uploader channels.
* Deduplicate creator relationships.
* Implement manual account synchronization.
* Implement safe complete-scan reconciliation.
* Implement initial recent-upload imports.

Deliverable: Create playlists on YouTube and have them automatically appear as feed categories in the application.

### 94. Phase 3 — Personalized feed

* Implement video metadata storage.
* Implement authenticated feed query.
* Implement combined All feed.
* Implement automatic category filters.
* Implement cursor pagination.
* Implement chronological ordering.
* Implement native video cards.
* Implement channel filters.
* Implement opened-state tracking.
* Implement official YouTube link opening.
* Preserve scroll and navigation state.

Deliverable: Functional personalized chronological feed.

### 95. Phase 4 — WebSub and reliable synchronization

* Deploy public webhook.
* Implement subscription registration.
* Implement verification challenges.
* Implement validated event processing.
* Implement idempotent ingestion.
* Implement automatic renewal.
* Implement scheduled account discovery.
* Implement scheduled source playlist synchronization.
* Implement periodic channel reconciliation.
* Implement missed-event recovery.
* Implement retries and operational logs.

Deliverable: Automatically maintained feeds and reliable recovery.

### 96. Phase 5 — Library

* Implement Watch Later.
* Implement quick-save actions.
* Implement generic internal playlists.
* Implement playlist editing and deletion.
* Implement ordering.
* Implement opened-history views.
* Implement the native iOS Library screens.

Deliverable: Complete personal video organization functionality.

### 97. Phase 6 — Production readiness

* Complete metadata freshness enforcement.
* Review YouTube policy compliance.
* Complete security tests.
* Complete integration tests.
* Improve historical backfill.
* Optimize database queries.
* Verify quota usage.
* Implement account deletion.
* Complete privacy documentation.
* Review accessibility.
* Review performance.
* Prepare iOS cloud builds.

Deliverable: Reliable application for private testing and subsequent compliance-reviewed distribution.

---

## PART XIX — ACCEPTANCE CRITERIA

### 98. Initial required features

The initial functional release must support:

* Passwordless email authentication.
* Native iOS experience.
* Shared TypeScript business logic.
* Feed, Library and Settings navigation.
* Multiple associated YouTube identities.
* Configurable discovery prefix per identity.
* Automatic public playlist discovery.
* Automatic category creation.
* Automatic category renaming.
* Source playlist deactivation.
* Multiple source playlists.
* Optional manual public or unlisted playlist linking.
* Channel membership discovery.
* Deduplicated combined feed.
* Individual category filters.
* Recent video imports.
* WebSub notifications.
* Automatic subscription renewal.
* Scheduled source discovery.
* Scheduled source contents synchronization.
* Manual synchronization.
* Periodic channel reconciliation.
* Missed-event recovery.
* Chronological feed.
* Infinite scrolling.
* Automatic opened-state tracking.
* Official YouTube playback.
* Watch Later.
* Generic internal playlists.
* Cross-device persistence.
* Secure user isolation.
* Basic appearance settings.
* Automated tests.
* Deployment documentation.

### 99. Core acceptance scenario

The following complete workflow should eventually work:

1. User signs in using an email verification code.
2. Application creates their default Watch Later playlist.
3. User provides their YouTube handle.
4. Backend resolves their stable YouTube channel ID.
5. User confirms the public identity association.
6. Application configures the Feed: prefix.
7. Backend discovers public playlists.
8. Application finds Feed: Technology and Feed: Programming.
9. Application automatically creates Technology and Programming categories.
10. Backend identifies the actual creators represented by those playlists.
11. Duplicate creators are deduplicated.
12. Recent uploads are imported.
13. WebSub subscriptions are registered.
14. User sees the general All feed.
15. User selects Technology.
16. User returns to All.
17. Videos appearing across categories are not duplicated.
18. User saves a video to Watch Later.
19. User taps another video.
20. Official YouTube opens where available.
21. The application records that video as opened.
22. Opened state appears consistently across categories.
23. A tracked creator uploads a video.
24. WebSub notifies our backend.
25. Backend persists the upload.
26. The new video appears in the feed.
27. A subsequent notification is intentionally missed during testing.
28. Periodic reconciliation discovers the missing video.
29. The recovered video appears without duplicates.
30. User creates Feed: Business directly on YouTube.
31. User adds videos from selected business creators.
32. User triggers application synchronization.
33. Business automatically appears as a category.
34. The All feed automatically includes those creators.
35. User renames Feed: Business to Feed: Finance.
36. The existing category becomes Finance without duplication.
37. User removes the prefix from the playlist.
38. The category is deactivated unless separately linked manually.
39. Channels followed through other categories remain active.
40. User creates a custom internal playlist.
41. Opened state and internal playlists are available when the user signs into the same account on another iOS device.
42. Another authenticated user cannot access their private configuration or history.

### 100. Additional acceptance requirements

* The user must not manually register each matching public source playlist.
* Creating a matching playlist in YouTube must be sufficient for automatic discovery.
* Renaming a playlist must preserve its stable identity.
* Playlist contents must identify actual video uploaders.
* Duplicate creators and videos must not appear in the combined feed.
* Failed partial discovery must not erase valid categories.
* Failed partial contents synchronization must not erase valid channel relationships.
* Unlisted playlists must not be falsely claimed to support automatic discovery.
* Public account association must not falsely establish verified ownership.
* Removing a category must not delete internal playlists or opened history.
* Removing a relationship must not unsubscribe creators still tracked elsewhere.
* Duplicate WebSub events must not create duplicate videos.
* Normal pagination must read cached database records.
* The YouTube API key must never be exposed in frontend code.
* Native presentation must not depend on MUI.
* The application must remain usable during temporary synchronization failures.

### 101. Explicitly outside initial scope

Do not initially implement:

* Desktop or mobile web presentation and deployment.
* Google OAuth.
* Private YouTube playlist access.
* Importing every ordinary YouTube subscription.
* Editing external YouTube playlists through our application.
* An unofficial YouTube player.
* Unauthorized downloads.
* YouTube screen-recording workarounds.
* Actual YouTube watch-history synchronization.
* External YouTube playback progress tracking.
* Recommendation algorithms.
* AI-generated recommendations.
* Social networking.
* Monetization.
* Advertising.
* Native push notifications.
* Public internal playlist sharing.
* Advanced local media playback.
* Dedicated Android release.
* Unnecessary microservices.

Preserve reasonable extensibility.

---

## PART XX — OFFICIAL REFERENCES

Use current official documentation.

Expo

* https://docs.expo.dev/
* https://docs.expo.dev/router/advanced/native-tabs/
* https://docs.expo.dev/router/advanced/platform-specific-modules/
* https://docs.expo.dev/build/introduction/

Supabase

* https://supabase.com/docs
* https://supabase.com/docs/guides/auth
* https://supabase.com/docs/guides/functions
* https://supabase.com/docs/guides/functions/auth
* https://supabase.com/docs/guides/database/postgres/row-level-security
* https://supabase.com/docs/guides/cron
* https://supabase.com/docs/guides/queues

Material UI

* https://mui.com/material-ui/

Redux Toolkit and RTK Query

* https://redux-toolkit.js.org/
* https://redux-toolkit.js.org/rtk-query/overview

YouTube

* https://developers.google.com/youtube/data
* https://developers.google.com/youtube/data/reference/rest/v3/channels/list
* https://developers.google.com/youtube/data/reference/rest/v3/playlists/list
* https://developers.google.com/youtube/data/reference/rest/v3/playlistItems/list
* https://developers.google.com/youtube/data/reference/rest/v3/playlistItems
* https://developers.google.com/youtube/data/reference/rest/v3/videos/list
* https://developers.google.com/youtube/data/guides/push_notifications
* https://developers.google.com/youtube/data/sample_requests

WebSub

* https://www.w3.org/TR/websub/
* https://pubsubhubbub.appspot.com/

YouTube policies

* https://developers.google.com/youtube/terms/api-services-terms-of-service
* https://developers.google.com/youtube/terms/developer-policies
* https://developers.google.com/youtube/terms/developer-policies-guide

Verify current external service behavior rather than relying exclusively on this handoff.

---

## PART XXI — COLLABORATION AND FIRST TASK

### 102. Collaboration preferences

Act as a proactive engineering partner.

Make reasonable technical decisions independently when they do not materially change the product.

Explain important decisions and tradeoffs.

Ask me for decisions when:

* A choice materially changes user-facing functionality.
* Paid infrastructure is required.
* External credentials or accounts are needed.
* A proposed implementation conflicts with requirements.
* A platform-policy issue needs resolution.
* An irreversible external operation is necessary.

Do not interrupt me for trivial implementation details.

Do not repeatedly ask questions already answered here.

Distinguish between implemented, tested, partially implemented, blocked, planned and requiring external configuration.

Maintain a running roadmap.

### 103. Your first task

Begin by inspecting the connected repository.

Then:

1. Create or update permanent project documentation using this handoff.
2. Review the architecture for technical feasibility, security, policy compliance and compatibility.
3. Identify material architectural issues.
4. Verify current Expo, Supabase and YouTube integration requirements for the iOS release.
5. Refine the proposed database schema.
6. Produce a practical phased implementation plan.
7. Initialize the Expo application if required.
8. Establish shared business logic and platform-specific presentation foundations.
9. Create the initial Feed, Library and Settings shell.
10. Configure basic automated checks.
11. Execute available checks.
12. Report the resulting repository state and external configuration required from me.

If implementation already exists based on an earlier handoff, migrate it to the new automatic playlist discovery design rather than rebuilding unnecessarily.

Do not attempt the entire roadmap in one enormous change.

Do not stop at describing implementation steps if you can actually perform the repository work.

Proceed with the foundational implementation.

### 104. Final product summary

I want to manage which creators I follow entirely through YouTube.

I associate my YouTube identity with the application once.

I create public playlists on YouTube using a configurable prefix.

I add videos from creators I want to follow.

Our backend automatically discovers the playlists, creates corresponding feed categories, resolves creators and registers WebSub subscriptions.

The main application feed combines all categories without duplicates.

The user can filter individual categories whenever desired.

Periodic polling discovers source playlist changes.

Periodic reconciliation recovers missed WebSub events.

The user opens videos in the official YouTube application.

Our application independently tracks which videos have been opened.

Watch Later and custom video playlists are managed within our own application.

The backend is Supabase.

The frontend uses Expo and TypeScript, with native iOS presentation and Liquid Glass navigation on supported devices. Future desktop and mobile web views will use Material UI.

Business logic is shared across platforms.

The application is designed to evolve without requiring a redesign of its account, playlist or synchronization architecture.

This document should guide the project from its first commit onward.
