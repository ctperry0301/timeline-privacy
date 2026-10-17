<!-- DRAFT — not legal advice; have a lawyer review before publishing. -->
> **DRAFT — not legal advice; have a lawyer review before publishing.**
> Internal working notes. Not linked from the site.

# TimeLine data inventory (as of October 17, 2026)

I read the code in `~/timeline-app` (main @ `17d74a7`, "Build 94", app version 1.1.5) and didn't change it. The paths below are relative to that repo. "Supabase" means our Supabase Pro project: Postgres, Auth, Storage and Edge Functions.

"Delete" columns:
- **Acct** = removed when the person deletes their account in the app (Settings → Account → Delete account → `deleteOwnAccount` in `lib/profile.ts`, then `delete_account()` in `supabase/migrations/022_delete_account.sql`, which deletes `auth.users` and relies on FK cascades).
- **Item** = they can delete that one thing in the app.
- **Device** = it never leaves the phone.

## 1. Permissions the app asks for (iOS)

The source is `app.json` → `ios.infoPlist` plus the plugin options. The local `ios/` folder is a gitignored, stale prebuild from Sep 29, so I read the config and not that folder.

| Permission | Usage string (as configured) | Used by | Notes |
|---|---|---|---|
| Photo library (read) | "TimeLine needs access to your photos and videos to share moments." | `expo-image-picker` (`lib/pickImage.ts`, `components/momentos/forms/UploadForm.tsx`), `expo-media-library` (`lib/overlayContext.ts` reads a photo's creation time) | OK |
| Photo library (add) | "…save moments to your photo library." | `components/PostCard.tsx` (save a moment) | OK |
| Camera | "TimeLine needs camera access to capture moments." | `lib/pickImage.ts`, composer | OK |
| Microphone | `app.json` says "…record video moments and audio moments." The `expo-image-picker` plugin's `microphonePermission` says "…record video moments." and probably wins at prebuild (the stale `ios/` Info.plist shows the shorter one) | Audio moments (`components/momentos/audio/AudioCapture.tsx`), voice comments (`components/feed/VoiceCommentComposer.tsx`), video | **Gap (minor):** the final string probably doesn't mention audio moments or voice comments. Make the plugin string match |
| Location (when in use) | "…show nearby places first when you tag a moment." | `lib/geocoding.ts` `getBiasCoords`; `lib/reviewLookup.ts`, `FoodConfig`, `TripConfig`, `WorkoutConfig`, `WorkoutDrawRoute`, `RadioPicker`/`RadioMap`, `LocationSheet` | **Gap (minor):** location is also used for the nearby-radio map, weather and the workout/trip maps, so the string undersells it |
| Location (always) | Not set in `app.json`. The `expo-location` plugin fills in its default, "Allow $(PRODUCT_NAME) to access your location" (seen in the stale Info.plist) | Never requested | **Gap (minor):** a generic string for a permission that's never used. Pass `locationAlwaysAndWhenInUsePermission: false` / `locationAlwaysPermission: false` to the plugin to drop it |
| Motion | The `expo-location` plugin default ("…device motion") | Never requested (`expo-sensors` is installed but not imported anywhere) | Same: generic default string, unused |
| Face ID | The `expo-secure-store` plugin default ("Allow $(PRODUCT_NAME) to access your Face ID biometric data.") | Not used (the Keychain item has no biometric gate, `lib/deviceId.ts`) | Same: set `faceIDPermission: false` or write a real string |
| Speech recognition | "TimeLine turns the speech in your audio moments into captions, on your phone, so people can read along." | `modules/speech-transcribe/ios/SpeechTranscribeModule.swift` | **Gap:** on-device recognition is *required only when the locale supports it* (`if onDevice { request.requiresOnDeviceRecognition = true }`). Otherwise iOS sends the audio to Apple's speech servers, so "on your phone" isn't always true. Either refuse when `!supportsOnDeviceRecognition` or reword the string |
| Contacts | "TimeLine checks your contacts on this device to find friends already using the app. Your contacts are never uploaded or stored." | `app/find-friends.tsx` → `lib/referrals.ts` → Edge Function `contacts-match` | **Gap:** each contact's phone number is SHA-256 hashed with a pepper and the **hashes are uploaded** to `contacts-match`. They're compared and thrown away, not stored. The pepper ships in the app bundle (`EXPO_PUBLIC_PHONE_HASH_PEPPER`), and a 10-digit number space is easy to brute-force, so "never uploaded" overstates it. Suggested string: "…sends scrambled (hashed) phone numbers to match them, and never stores them." |
| HealthKit (read) | `NSHealthShareUsageDescription`: workouts and steps you choose: distance, time, pace, heart rate, calories, route | `lib/workouts.ts` | OK, and it says nothing is written |
| HealthKit (write) | `NSHealthUpdateUsageDescription` says nothing is written | Not used | OK |
| Notifications | System prompt (`expo-notifications`) | `lib/pushNotifications.ts` | OK |
| Tracking (ATT) | Not present | No tracking SDKs | Consistent with "no tracking" |

Other config: `associatedDomains: applinks:join-timeline.com` (Universal Links), the share extension (`expo-share-intent`), `NSAllowsArbitraryLoadsForMedia`, a privacy manifest with required-reason APIs only (UserDefaults, file timestamp, disk space, boot time). No analytics or crash SDKs are in `package.json` (no Sentry, Firebase, Amplitude, Mixpanel, PostHog or Segment).

## 2. Data inventory

| Data | Purpose | Where stored | Shared with | Linked to identity | User can delete | Source |
|---|---|---|---|---|---|---|
| **Email address** | Sign-in, account recovery, support | Supabase Auth + `profiles.email` (owner-only, not in `public_profiles`) | Supabase (processor) | Yes | Acct | `lib/profile.ts`, `types/database.ts` (profiles) |
| **First + last name, username** | Profile and display | `profiles` | **Public:** `public_profiles` is granted to `anon` + `authenticated` (`20260816000001_public_profiles_view.sql`), so anyone in the app and visitors to shared web links can see it | Yes | Edit in app; Acct | `components/vault/settings/AccountTab.tsx` |
| **Date of birth** | 18+ age gate, Calendar birthday | `profiles.birthday` (owner-only, not in `public_profiles`) | Supabase | Yes | Acct | `types/database.ts`, `docs/features/calendar.md` |
| **Password** (email accounts) | Sign-in | Supabase Auth (hashed by Supabase) | Supabase | Yes | Acct | `app/auth/*`, Edge Function `username-sign-in` |
| **Apple / Google sign-in identity** (name, email or Apple relay email, provider ID; Google also a profile photo) | Sign-in | Supabase Auth identities | Apple, Google (OAuth providers) | Yes | Acct. **Gap:** the Sign in with Apple token is not revoked through Apple's REST API on deletion (no call in `store/authStore.ts` `deleteAccount` or any Edge Function). Apple asks for this (Guideline 5.1.1(v)) | `expo-apple-authentication`, `expo-auth-session` |
| **Profile content** (photo, bio, card / hero styles, theme, pinned chips, badges) | TimeVault | `profiles`, Storage `avatars/<uid>/…` (public bucket) | Public (in-app + web) | Yes | Edit; Acct | `lib/profile.ts`, `lib/vaultChips.ts` |
| **Moments** (text, photos, videos, audio, polls, every Glimpse format, games, reviews, OOTD links, recipes, rankings…) | The core product | `posts` (+ `glimpse_style`, `game_meta`, `audio_meta` jsonb); media in Storage `moments/<uid>/<file>` (**public bucket**, public URLs) | **Public:** every user, plus anyone with the `join-timeline.com/m/<id>` link (`lib/shareLinks.ts`). Group / scheduled / capsule moments differ (rows below) | Yes | Item (`lib/posts.ts` deletes the row + its storage objects, ~l.2115); Acct | `lib/posts.ts`, `lib/media.ts`, `lib/composerPosts.ts` |
| **Photo metadata (EXIF)** | Photo overlays (capture date, exposure, ISO, focal length, camera model) | Only the kept fields, in `glimpse_style` / the snapshot settings on the post | Public with the moment | Yes | Item; Acct | `lib/photoCapture.ts` (**GPS dropped here**: only date, f-number, shutter, ISO, focal length and model are kept) |
| **Photo files: embedded EXIF / GPS** | n/a (we don't want it) | Moment photos are re-encoded by `compressImage` → `expo-image-manipulator` before upload (`lib/mediaUtils.ts` l.57, called from `lib/posts.ts` `uploadMedia`). A re-encode writes a new JPEG without the original metadata. Game photos are also resized (`lib/games.ts` `pickGameShots`) | — | — | — | **Uncertain (verify on device):** (a) **DM photos** go straight from `expo-image-picker` (quality 0.85) to `putFile` with no manipulator pass (`lib/messages.ts` `sendImageMessage`, `lib/pickImage.ts`); (b) some game / poster uploads call `putFile` directly (`lib/posts.ts` ~l.1160). Whether expo-image-picker's re-compressed file keeps EXIF / GPS hasn't been checked. Upload one geotagged photo through each path and inspect the stored file |
| **Video files: embedded location metadata** | n/a | Uploaded as picked. `compressVideo` needs `react-native-compressor`, which **isn't installed** (`package.json`), so `lib/mediaUtils.ts` returns the original file | — | — | — | **Gap (likely):** iPhone videos can carry a QuickTime location atom, and nothing strips it. Uploaded videos may include where they were shot. Verify, and strip it (an AVAssetExportSession passthrough with metadata cleared, in a native module or the existing `modules/audio-transcode` pattern) |
| **Place tags on moments** (name, city, lat/lng, region, country) | Location on a moment, Food / Review / Trip places, the map | `posts` location fields + format styles (Trip stops etc.) | Public with the moment | Yes | Item; Acct | `lib/geocoding.ts` (`PostLocation`), `types/post.ts` |
| **Device location** (last-known or current, coarse accuracy) | Rank nearby places first, find nearby radio stations, weather "here", map start positions | **Not stored by us.** Sent in real time to: Apple MapKit (`modules/mk-local-search`), or OpenStreetMap Nominatim as a ~65 km viewbox (`lib/geocoding.ts`); radio-browser.info (`lib/radio.ts` `stationsNear` sends lat/lng); Open-Meteo (`lib/weather.ts`) | Apple, OSM Nominatim, radio-browser.info, Open-Meteo | Not linked by us (sent from the device with its IP) | Device / real time | `lib/geocoding.ts`, `lib/radio.ts`, `lib/weather.ts` |
| **Weather at a moment** (temp, code, day/night) | Weather overlay / workout extra | Stored on the post (`FrameSettings.context.weather`, `workoutWeather`) | Public with the moment; Open-Meteo gets the coordinates and time | Yes | Item; Acct | `lib/weather.ts` |
| **Health / workouts** (type, distance, time, pace, heart rate, calories, elevation, steps, GPS route) | Workout moments, Run HUD overlay | Read **on device** from HealthKit. Only what the person posts is uploaded: stats, the simplified route (**start and end trimmed ~200 m by default**, "Hide start & end"; `workoutRouteFull` stays local), step week | Public with the moment | Yes | Item; Acct | `lib/workouts.ts` (`WORKOUT_READ` l.131), `docs/features/workouts.md` |
| **Workout kudos** | Social reaction | `workout_kudos` | Visible to users | Yes | Acct | `supabase/migrations/20261008230208_workouts.sql` |
| **Voice / audio recordings** (Voice Memo, Podcast, Conversation, Freestyle, Studio vocals, voice comments) | Audio moments | Storage `moments` (public) and the post's `audio_meta` | Public with the moment | Yes | Item; Acct | `lib/posts.ts` (audio upload ~l.1208), `lib/studio/save.ts`, `components/feed/VoiceCommentComposer.tsx` |
| **Speech transcripts** (words + timings, language) | Captions | `post_transcripts` | Visible with the moment. **Apple** when on-device recognition isn't available for the locale (see the permissions table) | Yes | Item (`lib/transcripts.ts` `deleteTranscript`); Acct (FK to post) | `modules/speech-transcribe`, `lib/transcribe.ts`, `lib/transcripts.ts` |
| **Contacts (phone numbers)** | Find friends | **Not stored.** Normalized to E.164 on device, peppered SHA-256, hashes sent to `contacts-match`, compared against `profiles.phone_hash`, discarded at the end of the request. Names and numbers stay on device; inviting someone opens Messages on the device | Supabase (Edge Function) | Sent with the user's auth token (rate limited 15/hr via `rate_limit_events`) | Real time | `app/find-friends.tsx`, `lib/referrals.ts`, `supabase/functions/contacts-match/index.ts` |
| **Own phone number (hashed), "discoverable by phone"** | Let friends find you from their contacts | `profiles.phone_hash` (client SELECT revoked) | Supabase | Yes | Turn off: Settings → Privacy → Discoverability (`clearDiscoverablePhone`); Acct | `components/DiscoverabilityCard.tsx`, `supabase/functions/set-phone-hash/index.ts` |
| **`contacts_synced_at`** | Find Friends state | `profiles` | — | Yes | Acct | `types/database.ts` |
| **Referrals** (code, who referred you, gifts) | Invite rewards | `profiles.referral_code`, `referred_by`, `referred_at`; `referrals`; `gem_ledger` (legacy) | Visible to both people involved | Yes | Acct. **Gap (likely, verify):** `profiles.referred_by` and `gem_ledger.source_user_id` reference `profiles(id)` with **no ON DELETE action** (`20260814000002_invite_friends_referrals.sql` l.16, l.142), so deleting a person who referred someone probably fails with an FK error. Fix: a migration making them `ON DELETE SET NULL` | `lib/referrals.ts`, Edge Function `redeem-referral` |
| **Direct messages** (text, photos, shared moments; typing indicators are realtime only) | DMs | `messages` / conversations; images in **private** bucket `moments-private/<uid>/dm/<conversation>/…` (signed URLs) | The other participants. **Not end-to-end encrypted**: stored readable to the service (Supabase / admins) | Yes | Acct (rows by cascade). **Gap:** `deleteOwnAccount` never clears `moments-private`, so DM / group / capsule *files* stay in Storage after deletion | `lib/messages.ts`, `lib/media.ts` |
| **Groups** (membership, group moments, group settings) | Group timelines | `groups`, members, `posts` with `group_id`; media in `moments-private/<uid>/group/…` | Group members only (`can_see_group` in `posts_read`) | Yes | Item; Acct (files: same gap as above) | `lib/groups.ts`, `20261009024136_security.sql` |
| **TimeCapsules** | Moments sealed until a date | `capsule_contents` (owner-only until it surfaces), `posts` row blanked; media in `moments-private/<uid>/capsule/…` | No one until it surfaces, then the audience | Yes | Item; Acct (files: same gap) | `lib/capsule.ts`, `20261009024136_security.sql` |
| **Scheduled moments / Blips / Premieres** | Timing features | `posts` (hidden from others until the time; Blips expire) | Audience after the time | Yes | Item; Acct | `lib/postTiming.ts`, `lib/blip.ts`, `lib/premieres.ts` |
| **Comments, likes, dislikes, verdicts, reactions, poll votes, bookmarks, @mentions, tags** | Social features | `comments`, `likes`, `dislikes`, `post_verdicts`, `poll_votes`, `bookmarks`… | Mostly visible to users (bookmarks are private) | Yes | Item; Acct | `lib/comments.ts`, `lib/lastTapWins.ts`, `lib/verdicts.ts`, `lib/bookmarks.ts`, `lib/mentions.ts` |
| **Follows / BFFs / blocks** | Social graph | `follows`, blocks | Follows are visible; blocks are private | Yes | Item; Acct | `lib/follows.ts`, `lib/moderation.ts` |
| **Reports** | Moderation | Reports table (reporter, reported user / content, reason) | Admins | Yes | Acct (cascade, presumably) | `lib/moderation.ts`, `20260814000004_admin_panel_report_context.sql` |
| **Private personal entries**: Calendar entries, private habits + check-ins, bucket list | Personal tools | `calendar_entries` (private), `habits` (`is_private`), bucket list tables | Owner only (or public where the person shares, e.g. a non-private habit) | Yes | Item; Acct | `lib/calendar.ts`, `lib/habits.ts`, `lib/bucketList.ts` |
| **Predictions, countdowns, vision boards, rankings, reviews, milestones** (format content) | Moment formats | `posts`, `predictions`, `rankings`, watchers tables | Public with the moment | Yes | Item; Acct | `lib/predictions.ts`, `lib/rankings.ts` |
| **Games: plays, scores, sessions, hidden answers** (incl. a Pinpoint photo's GPS location as the answer, confirmed by the creator) | Games, Charts | `game_sessions`, `game_plays`, `game_secrets` (hidden until played / closed) | Scores on Charts; answers revealed after play | Yes | Acct | `lib/games.ts` (`pickGameShots` reads EXIF GPS l.161–176), `lib/posts.ts` l.1176 |
| **Daily Bots plays + streaks** | Bot games, streaks, Charts → Daily | `bot_plays`, `bot_streaks` | Others' plays hidden until the game closes; streaks / averages on Charts | Yes | Hide bots: Settings → Privacy → Daily Bots; Acct | `docs/features/daily-bots.md`, `lib/bots.ts` |
| **TrailBlazers: being added to friends' trails, tombstones** | Game crew / epitaphs show your name / avatar | Trail tables | Friends | Yes | Settings → Privacy → "Let friends add me to TrailBlazers" off, "Remove my tombstones" | `components/vault/settings/PrivacyTab.tsx`, `lib/trailblazers.ts` |
| **Community library uploads** (memes, trivia packs, levels, beats, challenges, recipes, bucket ideas) | Shared libraries | Library tables + `moments` storage | Public | Yes | Item; Acct | `lib/community.ts` |
| **Gamification** (XP, level, medals, streaks, login streaks, `last_login_date`, `last_post_date`, `xp_log`, milestones, ruler counts) | Rewards, Charts | `profiles` (most in `public_profiles`), medals tables | Public (most fields) | Yes | Acct | `lib/gamification.ts`, `public_profiles` |
| **Quests / Passport / Shop entitlements / gifts** | Rewards, unlocks | `quest_*`, entitlements, gifts tables; `quest_track` events counted in `rate_limit_events` | Gift sender / recipient see gifts | Yes | Acct | `lib/quests.ts`, `lib/shop.ts`, `lib/passport.ts` |
| **Usage data** (total time in app, login streaks, server-counted quest events, rate-limit events) | Features (streaks, time shown to the user), abuse limits | `profiles.total_time_in_app`, `rate_limit_events` (trimmed daily), `rate_limit_trips` | — | Yes | Acct (profile); **`rate_limit_events` rows are keyed by text, not FK**, so they stay until the daily trim | `lib/profile.ts` l.92, `lib/rateLimits.ts`, `20261017054255_quest_track_limit.sql` |
| **In-app purchases** | Shop / gifting (`IAP_LIVE = false`: **no real purchases yet**); TimeStamps auctions shelved (`TIMESTAMPS_ENABLED = false`, IAP listener gated, `app/_layout.tsx` l.223) | When live: Apple handles payment; we'd keep transaction IDs + entitlements (`verify-timestamp-purchase`, `apple-notifications`) | Apple | Yes | — | `lib/iap.ts`, `lib/shop.ts`, `constants/featureFlags.ts` |
| **Stripe (creator payouts)** | Shelved TimeStamps payouts | `creator_payout_accounts`, `creator_payouts` (`ON DELETE RESTRICT`), `profiles.stripe_customer_id` | Stripe | Yes | **Would block account deletion for anyone with a payout row** (RESTRICT). Inactive today (flag off) | `20261002021223_creator_payouts.sql`, Edge Functions `stripe-connect*` |
| **Push token** (Expo push token) + notification preferences | Deliver push notifications | `profiles.push_token`, `notif_prefs` | Expo push service (`exp.host`) → Apple APNs. **Notification text, e.g. a DM preview of up to 60 chars, passes through Expo and Apple** | Yes | Turn off in iOS Settings / in-app Alerts; Acct | `lib/pushNotifications.ts`, `supabase/functions/notify/index.ts`, `lib/messages.ts` l.241 |
| **In-app notifications** (Activity) | Activity tab | `notifications` | Recipient | Yes | Acct | `lib/notifications.ts` |
| **Device ID** (random UUID in the iOS Keychain; survives reinstall, not synced) | Account-creation limit (anti-abuse / fraud) | `device_accounts` (device_id, user_id, created_at) and `profiles.device_id` | — | Yes | **Kept after account deletion**: `device_accounts.user_id` is `ON DELETE SET NULL` (`20260825000001_rate_limits_and_timeout.sql` l.110), so the device ID and creation time stay on purpose. The Keychain item stays on the phone | `lib/deviceId.ts`, `lib/rateLimits.ts` `claimDevice`, `store/authStore.ts` l.398 |
| **iOS identifierForVendor** | Sent with referral redemption (anti-abuse) | Passed to `redeem-referral` → `p_device_id` | — | Yes | — | `lib/referrals.ts` l.39, l.159 |
| **App preferences** (haptics, user prefs, theme, DM permission) | Settings | `profiles.haptic_prefs`, `user_prefs`, `theme_id` | — | Yes | Acct | `components/vault/settings/*` |
| **Drafts, caches, saved accounts** | Composer drafts (30 max, 30 days), offline caches, account switcher | Device only: AsyncStorage + `documents/drafts/<id>/` files | — | — | Device. Account deletion runs `AsyncStorage.clear()` but **doesn't delete `documents/drafts/` files** (minor, local only) | `store/draftsStore.ts`, `lib/drafts.ts`, `store/authStore.ts` l.538–560 |
| **Server / request logs** (IP, user agent, timestamps) | Security, debugging | Supabase platform logs; Cloudflare (join-timeline.com) | Supabase, Cloudflare | Potentially | Provider retention | Supabase / Cloudflare defaults |
| **EAS Update requests** | Over-the-air updates | Expo (u.expo.dev): runtime version, platform, a random per-install EAS client ID | Expo | Not linked by us | — | `app.json` `updates.url`, `expo-updates` |
| **Support email** | Support | Inbox (support@join-timeline.com / ctperry0301@gmail.com) | Email provider | Yes | On request | `support.html`, `expo-mail-composer` |

## 3. Third parties the app or server talks to

| Service | What it gets | Called from | Role |
|---|---|---|---|
| **Supabase** | Everything above that's stored | All of `lib/` | Processor (hosting, auth, storage, functions) |
| **Expo** (push via `exp.host`, EAS Build / Update) | Push token, notification title / body, update requests | `supabase/functions/notify`, migrations calling `exp.host` | Processor |
| **Apple** | Sign in with Apple, APNs, HealthKit (on device), Speech (sometimes server-side), MapKit / MKLocalSearch / map snapshots (search text, region), StoreKit (later), App Store review prompt | Native SDKs, `modules/mk-local-search` | Platform |
| **Google** | OAuth sign-in | `expo-auth-session` | Sign-in provider |
| **Cloudflare / our website** (`join-timeline.com`) | Visitors to shared moment links; the Twitch embed page `join-timeline.com/embed/twitch/` | `lib/shareLinks.ts`, `lib/richEmbed.ts` l.158 | Hosting |
| **OpenStreetMap Nominatim** | Place search text, ~65 km viewbox around the device | `lib/geocoding.ts` | Lookup (non-iOS fallback) |
| **Open-Meteo** | Lat/lng + time | `lib/weather.ts` | Lookup |
| **radio-browser.info** | Lat/lng (nearby stations), station IDs | `lib/radio.ts`, Edge Function `radio-now-playing` | Lookup |
| **jsonlink.io** | URLs people paste for link previews | `lib/posts.ts` `fetchOGData` l.1100 | Lookup (third-party proxy; CLAUDE.md wants it replaced) |
| **Any website a person links** (OOTD products, recipes, link previews) | A request from the device (IP, mobile UA) | `lib/htmlMeta.ts`, `lib/ootdLinks.ts`, `lib/recipeImport.ts`, `lib/richEmbed.ts` HEAD | Direct fetch |
| **oEmbed / metadata endpoints**: YouTube, Reddit, X/Twitter (publish.twitter.com), Bluesky, TikTok, Vimeo, SoundCloud, GitHub API, Wikipedia | The linked URL, device IP | `lib/oembedCache.ts`, `components/feed/*Card.tsx`, `lib/posts.ts` | Lookup |
| **Embedded players (WebView)**: YouTube (youtube-nocookie), Spotify, SoundCloud, Vimeo, TikTok, X, Apple Music / Podcasts, Twitch | Loaded when a person views / plays an embed; those services may set cookies / collect under their own policies | `lib/richEmbed.ts`, `react-native-webview` | Third-party content |
| **Apple iTunes Search** | Song search text | `lib/songLookup.ts` | Lookup |
| **TMDB** | Movie search text (server-side, via Edge Function `movie-search`) | `lib/reviewLookup.ts` | Lookup |
| **Open Library** | Book search text | `lib/reviewLookup.ts` | Lookup |
| **imgflip, memegen.link** | Template list requests | `components/momentos/MemeTemplatePicker.tsx` | Lookup |
| **gleitz.github.io (GitHub Pages)** | Studio sample downloads (fallback mirror) | `lib/studio/instruments.ts` | Static files |
| **ESPN** (`site.api.espn.com`) | No user data; server-side sync from Postgres | `supabase/migrations/*sports*` | Data source (unlicensed, per CLAUDE.md) |
| **Wikimedia Commons, Library of Congress, NASA** | No user data; Daily Bots photo imports (admin) | `scripts/bots/import-photos.mjs`, Edge Function `bot-media` | Content source |
| **Self-hosted stitch worker** | Post ID only | `lib/stitch.ts` (off unless `EXPO_PUBLIC_STITCH_WORKER_URL` is set, and it isn't in `.env`) | Inactive |
| **Stripe** | Creator payout onboarding (shelved) | Edge Functions `stripe-connect*`, `run-creator-payouts` | Inactive (flag off) |

## 4. Account deletion: what actually happens

`store/authStore.ts` `deleteAccount` → `lib/profile.ts` `deleteOwnAccount(userId)`:
1. Lists `moments/<uid>/` (up to **1000** files, top level) and removes them. Public moment media is stored flat at `<uid>/<file>` (`lib/media.ts` l.54), so this covers it **up to 1000 files**. More than that is left behind.
2. Lists and removes `avatars/<uid>/` (up to 1000).
3. Calls `delete_account()`: `DELETE FROM auth.users WHERE id = auth.uid()`. The cascade (129 `ON DELETE CASCADE` clauses across migrations) removes `profiles` and the rows hanging off it.
4. Clears local AsyncStorage and saved accounts.

What deletion **doesn't** remove, or may fail on:
- **Private-bucket files** (`moments-private/<uid>/dm|group|capsule/…`): never listed or removed.
- **Public files past the first 1000.**
- **`device_accounts`**: the device ID stays, user ID nulled (intentional, anti-abuse). Disclose it.
- **`rate_limit_events`**: text keys stay until the daily trim.
- **Likely FK failure** for anyone who referred someone (`profiles.referred_by`, `gem_ledger.source_user_id`, NO ACTION), and for anyone with a payout row (RESTRICT; inactive).
- **Sign in with Apple token** not revoked.
- **Local draft files** in `documents/drafts/`.
- **Backups**: Supabase's own backup retention (Pro plan daily backups). The policy says "up to 30 days"; confirm against the plan.

Nothing above could be checked against the live database: I had no DB access, by design. **Test it:** delete a staging account that has referred someone, sent a DM photo and buried a capsule, then check Storage and the tables.
