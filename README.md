# Scribe Connect — Android accessible prototype

This is an early Android prototype built with Kotlin and Jetpack Compose.

## Included screens
- Home
- Student registration
- Scribe registration
- Find a scribe (fictional sample profiles)
- Exam scheduling
- Messages and notifications (demonstration only)
- Admin verification (demonstration only)

## Open in Android Studio
1. Install Android Studio (current stable version).
2. Extract this ZIP file.
3. In Android Studio, choose **Open** and select the `ScribeConnectPrototype` folder.
4. Allow Gradle to sync.
5. Run the `app` configuration on an Android emulator or connected Android phone.

## Accessibility
- Uses native Compose text, buttons, text fields and navigation components.
- Buttons have descriptive text and generous touch height.
- Form fields have visible labels.
- Intended to be tested with Android TalkBack enabled.

## Important prototype limitations
This is a UI prototype, not a production service. It does not yet include:
- User authentication or password recovery
- A database or cloud backend
- Real-time scribe search or matching
- Secure document upload and verification
- Live chat, push notifications or moderation
- Privacy policy, consent flows, abuse reporting or audit logs

All displayed people and statuses are fictional. Do not enter real personal or examination data. Before public use, add secure backend services, role-based access, encryption, consent, data retention controls and a verified admin workflow.

## Suggested next development milestone
Connect Firebase Authentication and Firestore (or a suitable secure backend), then implement role-based profiles, verified scribe discovery, request lifecycle, scheduling and notifications. Conduct TalkBack testing with blind and low-vision users before release.
