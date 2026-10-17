<!-- DRAFT — not legal advice; have a lawyer review before publishing. -->
> **DRAFT — not legal advice; have a lawyer review before publishing.**
> Internal notes for filling in App Store Connect → App Privacy. Derived from `notes/data-inventory.md` (timeline-app build 94, v1.1.5).

# App Store privacy label: suggested answers

App Store Connect asks:
1. **"Do you or your third-party partners collect data from this app?"** → **Yes.**
2. For each data type you tick: **purposes** · **is it linked to the user's identity?** · **is it used for tracking?**

Apple's definitions, which drive these answers:
- **Collect** means sending data off the device in a way that lets you or a partner access it for longer than it takes to serve the request in real time.
- **Tracking** means linking data from this app with data from other companies' apps or websites for advertising, or sharing it with data brokers.

**Tracking: No for every type.** There are no ad, analytics or attribution SDKs, no ATT prompt (none is needed), and nothing goes to brokers. This means the **"Data Used to Track You"** section stays empty.

Purposes used below:
- **App Functionality (AF):** includes authentication, security, fraud prevention and customer support.
- **Product Personalization (PP).**
- **Analytics.**
- **Other Purposes.**

No type here is used for Third-Party Advertising or Developer's Advertising or Marketing.

Legend: ✅ collect / declare · ❌ not collected · ⚠️ uncertain (see the note).

---

## Contact Info
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| Name | ✅ | Yes | No | AF | First / last name at sign-up, also from Apple / Google sign-in. Public on the profile |
| Email Address | ✅ | Yes | No | AF | Sign-in, account recovery, support |
| Phone Number | ✅ ⚠️ | Yes | No | AF | Stored only as a **peppered SHA-256 hash** (`profiles.phone_hash`) when a person opts into "discoverable by phone". Apple doesn't exempt hashed data, the pepper ships in the app, and phone numbers are brute-forceable, so **declare it** to be safe |
| Physical Address | ❌ | | | | |
| Other User Contact Info | ❌ | | | | |

## Health & Fitness
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| Health | ✅ | Yes | No | AF | Heart rate (avg / max) from a workout the person chooses to post. Read on device; only the posted values are uploaded |
| Fitness | ✅ | Yes | No | AF | Workout type, distance, duration, pace, calories, elevation, steps, route, on posted Workout moments |

## Financial Info
| Data type | Collected? | Notes |
|---|---|---|
| Payment Info | ❌ | Apple processes IAP. Stripe Connect payouts are shelved (`TIMESTAMPS_ENABLED = false`) |
| Credit Info | ❌ | |
| Other Financial Info | ❌ ⚠️ | **Revisit if TimeStamps payouts ever ship** (Stripe account IDs, payout amounts → declare it) |

## Location
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| Precise Location | ✅ | Yes | No | AF | Place tags with lat/lng on moments, workout routes, Trip stops, the weather lookup point, Pinpoint answers (from photo GPS or a map tap). It's precise (better than 3 decimal places) and stored with the post |
| Coarse Location | ✅ ⚠️ | Yes | No | AF | Device location is **not stored by us**. It goes from the device straight to Apple Maps, Nominatim, radio-browser and Open-Meteo for real-time lookups. Those are lookup services, not partners, so this could arguably be ❌. Declaring it is harmless and safer, since Precise is declared anyway |

## Sensitive Info
| Data type | Collected? | Notes |
|---|---|---|
| Sensitive Info | ❌ ⚠️ | We don't ask for it. People may post it in free text, but Apple's guidance is to declare what the app collects by design. Lawyer to confirm |

## Contacts
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| Contacts | ⚠️ suggest ✅ | Yes | No | AF | Hashed phone numbers from the address book are sent to `contacts-match`, compared, and **discarded in the same request** (not stored). Under Apple's definition that's arguably "real-time only" → not collected. But the request carries the user's auth, and the hashes are reversible. **Conservative call: declare it.** If the lawyer agrees it's real-time-only, it can come off |

## User Content
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| Emails or Text Messages | ✅ | Yes | No | AF | Direct messages (text, photos, shared moments) |
| Photos or Videos | ✅ | Yes | No | AF | Moments, avatars, DM photos, group / capsule media |
| Audio Data | ✅ | Yes | No | AF | Voice memos, podcasts, Studio vocals, voice comments; speech transcripts are saved too |
| Gameplay Content | ✅ | Yes | No | AF | Game levels, plays, scores, Daily Bots plays, TrailBlazers runs |
| Customer Support | ✅ | Yes | No | AF | Support / DMCA emails, in-app reports |
| Other User Content | ✅ | Yes | No | AF | Captions, comments, polls, reviews, rankings, profile bio, Calendar entries, habits, bucket lists, community-library items |

## Browsing History
| Data type | Collected? | Notes |
|---|---|---|
| Browsing History | ❌ | Links people post are content, not browsing history. `openLink` uses the system browser sheet, and we don't record visits |

## Search History
| Data type | Collected? | Notes |
|---|---|---|
| Search History | ❌ ⚠️ | Place / song / movie / book / user searches are sent for real-time results and **not stored by us** (TMDB goes through our `movie-search` Edge Function, which doesn't persist queries; confirm the function logs don't keep them long). Mark ❌ unless a search log gets added |

## Identifiers
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| User ID | ✅ | Yes | No | AF | Account UUID, username |
| Device ID | ✅ | Yes | No | AF | Keychain UUID (`device_accounts`, account-creation limit = fraud prevention), identifierForVendor sent with referral redemption, Expo push token. **Not** the IDFA |

## Purchases
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| Purchase History | ❌ now · ✅ when `IAP_LIVE` ships | Yes | No | AF | `IAP_LIVE = false`: no real purchases in the current build (mock prices, "Coming soon"). **Update the label in the same release that turns on real IAP** (transaction IDs, entitlements, gifts) |

## Usage Data
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| Product Interaction | ✅ | Yes | No | AF ⚠️(+ Analytics?) | Login / post streaks, `total_time_in_app`, server-counted quest events, rate-limit counters. They power features (streaks, rewards) and abuse limits. Add **Analytics** if Cole ever reads these in aggregate to make product decisions |
| Advertising Data | ❌ | | | | |
| Other Usage Data | ❌ | | | | |

## Diagnostics
| Data type | Collected? | Notes |
|---|---|---|
| Crash Data | ❌ | No crash SDK. Apple's own crash reports (opt-in, through Apple) aren't counted |
| Performance Data | ❌ | |
| Other Diagnostic Data | ❌ ⚠️ | Supabase / Cloudflare request logs (IP, user agent) are standard server logs. Apple doesn't ask about them unless they're used beyond serving and securing requests. Expo's EAS Update client ID is a random install ID used for update delivery; arguably Device ID (already declared) |

## Surroundings / Body
| Data type | Collected? | Notes |
|---|---|---|
| Environment Scanning, Hands, Head | ❌ | |

## Other Data
| Data type | Collected? | Linked? | Tracking? | Purposes | Notes |
|---|---|---|---|---|---|
| Other Data Types | ✅ | Yes | No | AF | Date of birth (18+ age gate, Calendar birthday) |

---

## Product Personalization: should anything carry it?
⚠️ The feed is chronological, and "suggested users" on Explore → People may draw on follows / mutuals. If suggestions are tailored to the person, add **Product Personalization** to *User ID* and *Product Interaction*. If they're the same for everyone (popular / new), leave it off. Check how `components/explore` builds the suggestions before submitting.

## Summary card as it should appear
- **Data Used to Track You:** none.
- **Data Linked to You:** Contact Info · Health & Fitness · Location · Contacts · User Content · Identifiers · Usage Data · Other Data (+ Purchases once IAP is live).
- **Data Not Linked to You:** none. Everything we collect is tied to the account.

## Things that would change these answers
- `IAP_LIVE` → true: add Purchase History.
- TimeStamps / Stripe payouts ship: add Financial Info (Other Financial Info), maybe Payment Info.
- Any analytics or crash SDK (Sentry etc.): add Crash / Performance Data, and Analytics as a purpose.
- `react-native-compressor`, or anything else that changes media handling: no label change, but recheck the "location stripped" claim in the policy.
- Apple's speech recognition always on-device: no label change (it's Apple's processing either way), but the policy sentence can get simpler.
