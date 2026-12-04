# GitHub content server

The running app uses this public, token-free endpoint:

https://raw.githubusercontent.com/akhileshgulia72-dotcom/gta6-companion-data/main/v1/catalog.json

Edit `v1/catalog.json` in the `akhileshgulia72-dotcom/gta6-companion-data` GitHub repository and commit changes to `main`. Open the app and pull down on News or Tips, or use Preferences → Refresh GitHub content. GitHub caching can delay visibility of a new commit. The app downloads once at startup and on explicit refresh, not every second. Existing top-level `news.json` is a legacy file and is not used by this app.

## What is controlled by JSON

- `news`: dated editorial briefings with title, summary, body, category, source and HTTPS sourceUrl.
- `tips`: practical reading tips with stable IDs, titles, categories and bodies.
- `guides`: article bodies and stable bookmark/history IDs.
- `heists`: planning templates, default crew size (1–4), available roles, and preparation steps with stable IDs. These are editorial game-session plans, not claims of confirmed GTA VI missions.
- `quiz`: question-set ID plus exactly five questions, each with an ID, question, 2–6 answer options, zero-based correctAnswer index and explanation.
- `poll`: question and choices. This is a local preference, not an aggregate online vote.
- `vehicles`: original fictional vehicle-concept names.
- `rewards`: six task values, seven check-in values, eight spin values and eight probability weights totaling 100.
- `announcement`: a short home briefing, and `version` / `updatedAt` metadata.

## Editing questions

Keep `schemaVersion` at 1. Change `version` and `updatedAt` when publishing an update. **Change `quiz.id` whenever any question, option, answer or explanation changes.** This prevents an in-progress submission from being scored against a changed question set. Existing daily completion remains completed until the next local UTC day, even if a new set is published.

Example question:

```json
{
  "id": "budget-check",
  "question": "What is deducted before splitting a payout?",
  "options": ["Shared costs", "Crew names", "Timer minutes"],
  "correctAnswer": 0,
  "explanation": "Deduct the shared costs before splitting the remainder."
}
```

Exactly five questions are required by this version's daily-five UI. Correct answers are public, as is all JSON content. There is no secure quiz competition or paid quiz economy.

## Reliable updates

Every update is validated before replacing the current library. Unsupported schemas, duplicate IDs, invalid answer indices, invalid dates, non-HTTPS source links, bad reward weights and oversized responses are rejected. The app keeps its last usable offline cache, with an included catalog for a first offline launch. The maximum catalog size is 1 MiB. Empty news/tip/template collections display explicit empty states.

Keep IDs stable when reordering content. Changing a guide ID creates a new bookmark/history identity; changing a preparation step ID resets that step's completion for saved plans. A saved plan retains crew names and notes, while completion is reconciled to the current template's step IDs.

To point to a different public raw GitHub catalog at build time:

```powershell
flutter run --dart-define=GITHUB_CONTENT_URL=https://raw.githubusercontent.com/OWNER/REPO/BRANCH/v1/catalog.json
```

No GitHub token belongs in the app or JSON. Personal profile, coins, notes and plans are never committed to the public repository.

## Firebase boundary

The app entry point does not initialize Firebase Authentication, Firestore, Functions, App Check or Remote Config. Firebase Core and Messaging initialize only when notifications are enabled (or restored from previously enabled preferences). Topic names include `companion_news`, `companion_guides`, `companion_quiz` and `companion_checkin`. No coin or plan data is sent to Firebase. The earlier Firebase reward backend remains historical source and is not constructed by the app entry point.

Send notification payloads using your Firebase project's messaging tools / trusted Admin SDK, targeting the chosen topic. Optional data field `route` accepts `/news`, `/tips`, `/heists`, `/home`, `/explore`, `/tasks`, `/quiz`, `/draw` or `/checkin`. Do not embed Firebase server credentials in the app or public repository. Existing Android `google-services.json` must match package `com.agdevelops.gta6onlinecompanion`. Real delivery requires a physical device / valid Google Play services and project messaging setup; unit tests do not prove delivery.

Sharing is through the device share sheet; it does not use Firebase. Local plans and coin balances have no cloud backup and can be erased by uninstalling or clearing app storage. Local clocks and storage are user-controlled, so daily rewards are not suitable for competitive ranking or valuable prizes.
