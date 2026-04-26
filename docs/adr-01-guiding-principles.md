## Context

Local Lift exists as a personal project for a workout tracking app with a high degree of customisation and with total data privacy. Privacy policy should be "No personal data is collected, stored, or shared" with no 'legitimate interests' justification for harvesting. 

## Decision

The following principles are non-negotiable.

### Privacy Comes First
- All data stays on the device. There are no network calls, analytics, telemetry, crash reporting, remote config, anything. Local forever.
- No user accounts, authentication, or identifiers of any kind.
- No request of permissions on first launch, including:
    - HealthKit
    - Notifications
    - Camera
    - Location
    - Contacts
- If a feature cannot be built entirely locally, it doesn't get built.

### Polish (not the language)
- The app will never compete with any commercial workout tracking apps in polish. It is a less refined application that competes on trust and privacy.
- No 'smart' behaviour, features do one thing clearly.
- KISS
- UI should be as basic as possible (non-technical girlfriend must approve)

### Robustness
- App must never crash
    - Edge cases must be considered
    - Rigorous testing of everything. Features are not considered 'delivered' without total confidence in testing suite.
- Data integrity must be guaranteed.
- All destructive actions must have an undo path or confirmation box.
- Boring is best

### Open-Source, Free, and Unmonetised
- AGPL 3.0, no contributor agreement
- Distributed free on the App Store
- No ads
- No in-app purchases
- No subscription
- No data harvesting

## Consequences
- No 3rd party SDKs that make network calls.
- No App Store review shortcuts that require server-side logic.
- App binary should be very small.
- Feature velocity will be slow.
- Some 'expected' quality of life features like cloud sync, leaderboards, etc. will never exist by design. 
- The app will function exactly the same way in airplane mode as with an internet connection.