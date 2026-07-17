# Moto AI Clone — AI Assistant Mobile App

A Kotlin + Jetpack Compose Android app inspired by the Moto AI assistant on the
Moto G Stylus 2025, built on Gemini 1.5 Flash. Clean MVVM architecture, dark
glassmorphism UI, floating overlay bubble, system automation, screen OCR, and
live voice translation.

## How to open the project
1. Open Android Studio (Koala/2024.1+ recommended).
2. `File > Open` and select this folder (`MotoAIAssistant/`).
3. Let Gradle sync — it will pull Compose, Retrofit, ML Kit, and
   `androidx.security:security-crypto` automatically.
4. Run on a device/emulator with **API 26+** (min SDK 26 is required for
   `EncryptedSharedPreferences` and `TYPE_APPLICATION_OVERLAY`).

No API key is ever bundled with the app — you'll paste your own Gemini key
into the onboarding screen the first time you launch it (get one free at
`aistudio.google.com/apikey`).

## Architecture (MVVM)

```
data/
  local/SecureKeyStore.kt          -> EncryptedSharedPreferences (AES256-GCM) for the API key
  remote/GeminiApiService.kt       -> Retrofit interface -> generativelanguage.googleapis.com
  remote/GeminiModels.kt           -> Request/response DTOs
  repository/GeminiRepository.kt   -> Single source of truth + typed error mapping

domain/
  AssistantIntent.kt               -> Sealed class of everything the assistant can DO
  IntentParser.kt                  -> Prompts Gemini to classify free text into an AssistantIntent

ui/
  onboarding/                      -> API key entry + live validation ping
  dashboard/                       -> Chat-style command center (glassmorphism)
  theme/                           -> Color.kt, Theme.kt, GlassComponents.kt
  MainActivity.kt                  -> NavHost + runtime permission orchestration
  PermissionRationaleDialog.kt     -> Pre-permission "why we need this" explanation UI

service/
  OverlayService.kt                -> Persistent floating bubble (SYSTEM_ALERT_WINDOW) +
                                       compact quick-input bottom panel
  ScreenCaptureService.kt          -> Foreground service hosting MediaProjection for "Read Screen"

util/
  AppLauncher.kt                   -> PackageManager-based "Open [App]" resolution + launch
  CommunicationHelper.kt           -> ACTION_CALL/ACTION_DIAL + WhatsApp deep link builder
  OcrHelper.kt                     -> ML Kit Text Recognition wrapper
  ScreenCaptureManager.kt          -> MediaProjection -> VirtualDisplay -> Bitmap
  VoiceManager.kt                  -> SpeechRecognizer (STT) + TextToSpeech (TTS)
  PermissionHelper.kt              -> Centralized permission checks + overlay-settings intent
```

## Feature walkthrough

### 1. Onboarding & secure storage
`OnboardingViewModel.validateAndSaveKey()` calls `GeminiRepository.validateApiKey()`,
which pings `gemini-1.5-flash:generateContent` with a trivial prompt. Only on a
`200 OK` is the key written to `SecureKeyStore`, which itself is backed by
`EncryptedSharedPreferences` + a Keystore-derived `MasterKey`. The raw key is
never logged, hardcoded, or stored in plaintext.

### 2. UI — Moto AI–style dashboard
`DashboardScreen.kt` renders a dark gradient background with translucent
"glass" cards (`GlassCard` in `theme/GlassComponents.kt`) for the chat log and
input bar — matching the frosted, premium aesthetic of Moto AI's bottom sheet.

`OverlayService` draws a small draggable circular bubble via `WindowManager`
with `TYPE_APPLICATION_OVERLAY`. Tapping (not dragging) it toggles a compact
bottom panel with its own text field wired directly to Gemini — so users can
fire off a quick command from inside any other app, without opening the
full Moto AI Clone activity.

### 3. Core AI + system automation
`IntentParser` sends the user's raw utterance to Gemini with a strict
"return only JSON" instruction prompt, classifying it into one of:
`OPEN_APP`, `CALL`, `WHATSAPP_MESSAGE`, `READ_SCREEN`, `TRANSLATE`, `GENERAL_CHAT`.
`DashboardViewModel.handleIntent()` then dispatches to the matching helper:

- **Open App** → `AppLauncher` scans `PackageManager.getInstalledApplications()`,
  fuzzy-matches the label, and fires the launcher intent.
- **Call** → `CommunicationHelper.call()` resolves a contact name to a number
  via the Contacts provider (if `READ_CONTACTS` granted) and fires
  `ACTION_CALL` (direct dial, needs `CALL_PHONE`) or falls back to
  `ACTION_DIAL` (no permission needed) automatically.
- **WhatsApp** → builds `https://api.whatsapp.com/send?phone=...&text=...`
  and opens it via `ACTION_VIEW`.
- **Read Screen** → `MainActivity` requests the `MediaProjectionManager`
  capture intent; on approval, `ScreenCaptureService` (a `mediaProjection`
  type foreground service, required on Android 10+) grabs one frame via
  `ScreenCaptureManager`, runs it through `OcrHelper` (ML Kit), and the
  extracted text + the user's pending question are sent to Gemini via
  `DashboardViewModel.submitScreenContext()`.
- **Live Translation** → `VoiceManager` wraps `SpeechRecognizer` (STT) and
  `TextToSpeech` (TTS); recognized speech is sent to Gemini with a
  "translate to `<language>`" prompt, and the result is both displayed and
  spoken back via TTS in the target locale.

### 4. Error handling
`GeminiRepository` maps every HTTP/network failure into a typed `GeminiError`
(`MissingKey`, `InvalidKey`, `RateLimited`, `NoInternet`, `ServerError`,
`Unknown`) with a user-facing message. `DashboardViewModel` surfaces a
`NeedsApiKeyRedirect` event whenever a key is missing so the UI layer can
route the user straight back to Settings/Onboarding instead of failing
silently.

### 5. Permissions
`PermissionHelper.REQUIRED_RUNTIME_PERMISSIONS` lists everything requested
via the standard runtime dialog (`RECORD_AUDIO`, `CALL_PHONE`,
`READ_CONTACTS`, `POST_NOTIFICATIONS` on API 33+). `SYSTEM_ALERT_WINDOW`
is handled separately (`PermissionHelper.overlayPermissionIntent`) since
Android requires the special `ACTION_MANAGE_OVERLAY_PERMISSION` settings
screen rather than a runtime dialog. `PermissionRationaleDialog.kt` shows a
plain-language explanation before any system prompt fires, and every
call site degrades gracefully (e.g. `ACTION_DIAL` instead of `ACTION_CALL`)
if the user declines.

## Notes / production TODOs
- Wire `VoiceManager` into `MainActivity`'s mic button and a dedicated
  live-translate screen (stubs are left as TODO comments in `MainActivity.kt`
  and `DashboardScreen.kt` for brevity).
- Add a `LocalBroadcastManager` receiver in `MainActivity`/`DashboardViewModel`
  for `ScreenCaptureService.ACTION_SCREEN_TEXT_READY` to complete the "Read
  Screen" round-trip end to end.
- Replace the vector launcher icon with final brand art before shipping.
- True background blur (vs. the current translucency-based glass effect)
  can be added with `RenderEffect.createBlurEffect` on API 31+ behind a
  version check.
