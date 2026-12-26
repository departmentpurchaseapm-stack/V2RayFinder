# V2Ray Finder (Android / Kotlin)

An Android Studio starter project that discovers public VLESS and VMess links in public GitHub repositories, performs a basic TCP reachability check, stores unseen entries, and exports the saved list to TXT.

## Build
1. Open this folder in Android Studio (Giraffe or newer).
2. Allow Gradle sync and install Android SDK 35.
3. Run the `app` configuration on an Android 8.0+ device.

## Important limitations
- The "healthy" filter currently means **TCP port reachable**. It does not prove that the VLESS/VMess handshake, TLS, Reality, WebSocket, gRPC, or actual proxy traffic works. True validation requires integrating and invoking a compatible Xray/V2Ray core.
- GitHub unauthenticated API requests are rate-limited. The repository-search approach is best-effort and may miss files or stop early when rate-limited. Use a user-supplied GitHub token stored securely for higher-volume operation; do not hardcode a token.
- WorkManager is inexact: Android battery optimization and Doze can delay the daily 8:00 run. It is not an exact-alarm guarantee.
- This starter performs network checks against public servers. Use only public sources and comply with each repository's terms and applicable law.
- The app stores configs locally using SharedPreferences. For production, migrate to Room and encrypt sensitive local data if needed.
