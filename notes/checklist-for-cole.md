<!-- DRAFT — not legal advice; have a lawyer review before publishing. -->
> **DRAFT — not legal advice; have a lawyer review before publishing.**

# Legal pack: checklist for Cole

Branch: `legal/pack-2026-10` in `~/timeline-privacy` (not pushed, not merged). Drafts on it:
- `index.html`: the privacy policy
- `dmca.html`: new
- `tos/index.html`: the ToS
- `support.html`: links only

Notes: `notes/data-inventory.md`, `notes/app-store-privacy-label.md`.

## Before anything goes live

- [ ] **Decide which site is the real one.** The app links to **`https://join-timeline.com/privacy/` and `/terms/`** (`app/auth/welcome.tsx`, `app/auth/signup.tsx`, `components/vault/settings/AboutTab.tsx`). Those pages are the **Next.js website repo** (`~/Desktop/Timeline-All/TimeLineWebsite/TimeLine-Website/app/privacy/page.tsx`, `app/terms/page.tsx`), not this repo. That version is a different, generic policy: it says "analytics providers" and "crash reports", which the app doesn't use, and it names "Time-Line App LLC". This repo (GitHub Pages, `ctperry0301.github.io/timeline-privacy/`) is only linked from the old ToS. Either port this branch's text into the website repo's pages, or redirect `/privacy`, `/terms` and `/dmca` there. Also check which privacy URL App Store Connect lists. **Until then, merging this branch changes pages people mostly don't see.**
- [ ] **Register a DMCA designated agent** at https://dmca.copyright.gov (~$6, renew every 3 years). Use TimeLine App LLC as the service provider, `join-timeline.com` (and the github.io domain if it stays) as the website, and the TimeLine app name as an alternate name.
- [ ] **Fill in the placeholders** in `dmca.html`: `[AGENT NAME]` and `[POSTAL ADDRESS]`, exactly as registered. Then add the same address to the privacy policy's Contact section (there's a `REVIEW` comment there). A P.O. box or a registered-agent / virtual-mailbox address is fine for the DMCA directory.
- [ ] **Confirm support@join-timeline.com receives mail.** Custom email is still a TODO in CLAUDE.md, and every legal page now points there. Send a test from an outside address and check SPF / MX. If it isn't live yet, set up forwarding (Cloudflare Email Routing → Gmail) before publishing.
- [ ] **Confirm the legal entity name**: "TimeLine App LLC" vs "Time-Line App LLC", and use it everywhere. The privacy policy and DMCA page now say TimeLine App LLC. The ToS still says "property of Cole Perry" (§9) and "© 2026 TimeLine — Cole Perry" in the footer. Left alone on purpose; the lawyer should settle the entity wording.
- [ ] **Lawyer review** of all three pages, especially:
  - the repeat-infringer threshold (three strikes in 12 months)
  - the content-license wording in ToS §4
  - the U.S. state / EEA rights paragraphs and the legal bases
  - whether the 30-day deletion window and "backups" wording match Supabase's actual backup retention
  - the Texas governing-law clause (unchanged)
  - whether an arbitration / class-action waiver is wanted (not added)
- [ ] **Remove the DRAFT banners and the `<!-- DRAFT … -->` / `<!-- REVIEW … -->` comments** from `index.html`, `dmca.html` and `tos/index.html` once approved.
- [ ] **Keep `notes/` off the public site.** GitHub Pages publishes every file in the repo, and `notes/` lists the app's privacy gaps. This branch adds `_config.yml` with `exclude: [notes]` for the Jekyll build. If Pages is set to deploy another way (Actions / `.nojekyll`), move `notes/` out of the repo before merging, or verify `https://ctperry0301.github.io/timeline-privacy/notes/data-inventory` returns 404 after the merge.
- [ ] **Merge to `main` to publish.** The site may auto-publish from main, so only after the steps above.
- [ ] **Notify users of the material change** in the app; the policy promises an in-app notice before material changes take effect. Then bump the "Last updated" date to the actual publish date if it's not October 17.
- [ ] **Update the App Store Connect privacy label** from `notes/app-store-privacy-label.md` (App Store Connect → App → App Privacy). Decide the ⚠️ items: Contacts, Coarse Location, Phone Number, Product Personalization.

## App-side gaps found (timeline-app, nothing changed)

Ordered by how much they matter for what the policy promises.

1. **Account deletion leaves private media behind.** `deleteOwnAccount` (`lib/profile.ts` l.182) never touches the `moments-private` bucket (`<uid>/dm|group|capsule/…`), and it only removes the first 1000 files in `moments/<uid>/` and `avatars/<uid>/`. Fix: page through every bucket, or better, do it server-side in an Edge Function with the service role, recursively.
2. **Account deletion probably fails for anyone who referred someone.** `profiles.referred_by` and `gem_ledger.source_user_id` reference `profiles(id)` with no ON DELETE action (`20260814000002_invite_friends_referrals.sql` l.16, l.142). Fix: a migration with `ON DELETE SET NULL` on both. Test on a staging account first. The `creator_payout_accounts` / `creator_payouts` RESTRICT FKs would do the same once payouts exist.
3. **Sign in with Apple tokens aren't revoked on deletion** (Apple Guideline 5.1.1(v)). Add a call to `https://appleid.apple.com/auth/revoke` from a server function on deletion. This needs the Apple refresh token saved at sign-in.
4. **Video files may keep their location.** `compressVideo` needs `react-native-compressor`, which isn't installed, so videos upload as picked, with any QuickTime GPS atom. **DM photos** skip `compressImage` too (`lib/messages.ts` `sendImageMessage`), and so do some game photos (`lib/posts.ts` ~l.1160). Verify with a geotagged file, then strip metadata on every path. The privacy policy only claims stripping for photos posted as moments, and carries a `REVIEW` comment on the video sentence.
5. **Contacts usage string overstates it.** "Your contacts are never uploaded or stored": hashed numbers *are* uploaded (not stored). Suggested string: "TimeLine scrambles the phone numbers in your contacts on this device and checks them against TimeLine accounts to find friends. Your contacts are never stored." (`app.json` → the `expo-contacts` plugin.)
6. **Speech usage string says "on your phone".** `SpeechTranscribeModule.swift` falls back to Apple's servers when the locale has no on-device model. Either require on-device (refuse otherwise) or reword the string ("…using Apple's speech recognition…").
7. **Generic or unused permission strings get injected by plugins**: Location Always and Always-and-When-In-Use (`expo-location`), Motion (`expo-location`), Face ID (`expo-secure-store`). Pass `false` for the unused ones in the plugin options so they're dropped. App Review can flag vague purpose strings.
8. **Microphone string**: the `expo-image-picker` plugin's `microphonePermission` ("…record video moments.") probably overrides the fuller `app.json` string. Make both say video, audio moments and voice comments.
9. **Location string** mentions only tagging places. Location is also used for nearby radio, weather and maps. Consider: "TimeLine uses your location to show nearby places, stations and weather when you add them to a moment."
10. **Phone-hash pepper is public** (`EXPO_PUBLIC_PHONE_HASH_PEPPER` ships in the JS bundle), so the hashes are only obscured, not protected. The policy says "hash" and avoids promising more. Long-term: an HMAC with a server-only key inside the Edge Functions.
11. **Device ID is kept after deletion** (`device_accounts.user_id` → NULL, on purpose). It's now disclosed in the policy; just know the policy depends on it staying that way.
12. **Link previews go through jsonlink.io** (a third party sees every URL people paste). This is already roadmap item 2 in CLAUDE.md. The policy names jsonlink.io, so update the policy when it's replaced.
13. **Local draft files** (`documents/drafts/`) survive account deletion on the device. Minor; delete the folder in `deleteAccount`.
14. **Support page and ToS emails.** `support.html` still uses ctperry0301@gmail.com for general support; I left it so support mail keeps arriving. Switch it once support@ is confirmed. The ToS and privacy policy now use support@.
15. **Sports feed licensing** (CLAUDE.md legal TODO, not in this pack): ESPN's API is unlicensed while `SPORTS_ENABLED` is on. Unrelated to these pages, but still open.

## Nice to have later
- A "Download my data" export, to back the access / portability rights the policy lists. Today it's "email us".
- An in-app "Copyright" option on the report sheet that points to `dmca.html`.
- An internal DMCA log (notice received → removed → poster notified → counter-notice → restored), to track strikes for the repeat-infringer policy. An `admin_dmca_notices` table, or a spreadsheet to start.
