# Calendar Cleanup

A macOS, iPhone, and iPad app that finds duplicate calendar events and removes the ones you confirm.

## Features

- Find duplicate events across one or more writable calendars when title, start, end, and all-day setting all match.
- Filter scans with optional keywords, look-back/look-ahead date ranges (up to 1,460 days), and duplicate rules (same calendar, across calendars, or both).
- Review matches, uncheck anything you want to keep, and export the list as CSV.
- Safely remove only confirmed duplicates: events with attendees are skipped, repeating events only remove the matching occurrence, and read-only calendars are excluded.
- Undo the most recent removal with **Undo Last Removal** (even after quitting).
- Optional **Clean up automatically** on launch using your saved settings.
- Direct macOS builds check for updates automatically via [Sparkle](https://sparkle-project.org); App Store builds target macOS, iPhone, and iPad.

## Download

Get the latest Mac release from the [Releases page](https://github.com/donavanbecker/CalendarCleanup/releases/latest). Unzip it, move **Calendar Cleanup** to your Applications folder, and open it. It needs macOS 14 or later, and it asks for calendar access the first time.

The direct Mac app checks for new versions on its own and installs them when you quit. You can also choose **Calendar Cleanup > Check for Updates…**.

## How it works

1. Add keywords if you want to check only some events, such as "Birthday". With no keywords, every event is checked.
2. Choose the calendars to clean and how far back and ahead to look, up to 1,460 days in total.
3. Choose the rules: remove duplicates on the same calendar, keep shared events on one calendar, or both.
4. Click **Find Duplicates** and uncheck anything you want to keep. Click **Export CSV…** to save the list.
5. Click **Remove … Events** and confirm.

Removals sync to everyone who uses those calendars. To put the last removal back, click **Undo Last Removal**. It's available until your next removal, even after you quit. A removed date of a repeating event comes back as a single event.

## Requirements

- **macOS**: macOS 14 or later
- **iOS / iPadOS**: iOS 17 or later (App Store target)
- **Xcode**: Xcode 26 (generated from `CalendarCleanupApp/project.yml` with [XcodeGen](https://github.com/yonaskolb/XcodeGen))

## Privacy

Your calendar data stays on your device. Calendar Cleanup doesn't collect, store, or share any personal information. See [PRIVACY.md](PRIVACY.md) for the full privacy policy.

## Build from source

Regenerate the Xcode project if you change `CalendarCleanupApp/project.yml`, then open it in Xcode:

```bash
cd CalendarCleanupApp
xcodegen generate
open CalendarCleanup.xcodeproj
```

Choose your team under **Signing & Capabilities** and run the `CalendarCleanup` (macOS direct) or `CalendarCleanup App Store` (macOS / iOS) scheme.

## Publish a release

Pushing a tag like `v1.2.0` builds, signs, and notarizes the app, then publishes it as a GitHub release with the signed `appcast.xml` that [Sparkle](https://sparkle-project.org) reads to offer the update, and triggers TestFlight uploads via the shared workflows:

```bash
git tag v1.2.0
git push origin v1.2.0
```

### Required repository secrets

| Secret | Value |
|---|---|
| `DEVELOPER_ID_CERTIFICATE_P12` | Your Developer ID Application certificate, exported as `.p12` and base64-encoded |
| `DEVELOPER_ID_CERTIFICATE_PASSWORD` | The password you set when exporting the `.p12` |
| `NOTARY_KEY_P8` | An App Store Connect API key (`.p8`), base64-encoded |
| `NOTARY_KEY_ID` | That API key's ID |
| `NOTARY_ISSUER_ID` | Your App Store Connect issuer ID |
| `SPARKLE_PRIVATE_KEY` | The private update signing key. It's in the login Keychain under the Sparkle account `calendar-cleanup`, and `generate_keys --account calendar-cleanup -x <file>` exports it |

Keep a safe backup of that key. Without it, you can't sign updates that existing copies of the app will accept.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## Command-line tool

`CalendarDedupe/` holds an earlier command-line version with the same matching rules. Run it with no options to see how to use it.
