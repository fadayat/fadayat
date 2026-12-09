<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img alt="Fadayat — Voice input, terminal tooling, and local-first software" src="assets/header-dark.svg" width="840">
  </picture>
</div>

<br>

I write desktop, mobile, and browser utilities focused on direct OS integration, clear data boundaries, and user-controlled execution. Most of my public work centers on speech input across Linux, Windows, and Android, plus small terminal and Chromium tools.

## Active projects

### [VoiceTyping](https://github.com/fadayat/voicetyping) · `Python · GTK3 · PipeWire · Win32`
Desktop dictation triggered by `F8`. Streams PCM audio to Gemini Live with complete-recording batch fallback, selects the microphone matching the active PipeWire output device, and inserts only the finalized transcript into desktop editors or AT-SPI terminals (`Ctrl+Shift+V`) without sending `Enter`.

- **Desktop:** Linux (`.deb`, AppImage, source installer) and Windows (`setup.exe`, portable ZIP)
- **Links:** [Website](https://voicetyping1.vercel.app/) · [Latest release](https://github.com/fadayat/voicetyping/releases/latest) · [Privacy model](https://github.com/fadayat/voicetyping/blob/main/PRIVACY.md)

### [VoiceTyping for Android](https://github.com/fadayat/voicetyping-android) · `Kotlin · Jetpack Compose · InputMethodService`
Voice keyboard built on Android's standard `InputMethodService` contract rather than floating overlays or Accessibility permissions. Streams 16 kHz mono PCM to Gemini Live, falls back to batch transcription when needed, blocks password fields, and encrypts user keys in Android Keystore.

- **Status:** `v2.0.2` beta published; `v3.1.1` core rewrite open in [PR #6](https://github.com/fadayat/voicetyping-android/pull/6)
- **Links:** [Download APK](https://github.com/fadayat/voicetyping-android/releases/latest) · [Privacy notes](https://github.com/fadayat/voicetyping-android/blob/main/PRIVACY.md)

### [Sor](https://github.com/fadayat/sor-terminal-assistant) · `Python · Bash · PTY · VTE`
Terminal companion (`sor` means *ask* in Azerbaijani) that captures command boundaries from the active interactive Bash session and explains failures or suggests commands for review without executing anything automatically. Routes queries through local Codex sign-in or an OpenAI Responses API profile.

- **Status:** `v0.4.0` package & multi-provider profiles on `main`
- **Links:** [Quick start](https://github.com/fadayat/sor-terminal-assistant#quick-start) · [Roadmap](https://github.com/fadayat/sor-terminal-assistant/blob/main/ROADMAP.md)

### [Voice Note Transcriber](https://github.com/fadayat/whatsapp-voice-transcriber) · `JavaScript · Chromium MV3 · Node.js`
Brave/Chromium extension that adds an on-demand **Transcript** control to individual WhatsApp Web voice notes without scanning chats. Mutes audible playback while preparing audio, sends only the selected note to a local `127.0.0.1` helper, and stores credentials in the native OS keyring.

- **Links:** [Interactive demo](https://whatsapp-voice-transcriber-website.vercel.app/) · [Privacy & release plan](https://github.com/fadayat/whatsapp-voice-transcriber/blob/main/docs/PRIVACY_AND_RELEASE.md)

## How these tools are structured

- **Native credential storage:** API keys stay in `libsecret` (`secret-tool`), Android Keystore, Windows Credential Manager, or macOS Keychain — never inside browser extension storage or repository files.
- **Explicit triggers:** No background chat scraping, no automatic command execution, and no Accessibility or editor-reading workarounds.
- **Reproducible verification:** Each repository maintains isolated unit/integration checks, wheel/APK/package verification harnesses, and documented privacy boundaries.

## Stack

`Python` · `Kotlin` · `Jetpack Compose` · `JavaScript / Node.js` · `Bash / PTY` · `GTK3 / Wayland / PipeWire` · `Cloudflare Workers & D1`
