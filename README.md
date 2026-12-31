# Nexus Remote (core build, not yet compiled)
## App
Open this folder in Android Studio (JDK 17, SDK 35) and let it sync. No Gradle wrapper is included; with Gradle 8.9+ run `gradle wrapper`.
Debug APK: `./gradlew assembleDebug` -> app/build/outputs/apk/debug/
Release: Build > Generate Signed App Bundle / APK (keep the keystore out of git).
## Server
`cd server && npm install && npm test && npm start`
Put it behind a TLS reverse proxy (Caddy, nginx) so the app can use wss://.
Behind a proxy, all clients share one IP, so the 5-per-minute join limit applies to everyone together.
## TURN
Run coturn with `use-auth-secret`, `static-auth-secret=<secret>`, a realm and a public IP; open 3478 and the relay port range.
Start the server with TURN_URL=turn:host:3478 and the same TURN_SECRET.
## Security limits
Anyone can reach the server; access relies on the one-time code and the sender's approval. There is no device identity verification: the shown name is self-reported. The server is trusted for signalling.
## Not included
QR, Room (history, devices, settings), revocation, Keystore, reconnection, quality indicator, welcome WebView, other screens, Inter font, Android tests.
