# Pocket TTS Green Plus 0.2.8

## Changes
- Explicit Global speech settings and separate, local save feedback for global and voice writes.
- Confirmed reset of global speech controls, tail padding and model EOS defaults; reset uses the server's existing default values and does not replace the saved default voice, profile overrides, recordings, credentials or other settings. The request requires explicit JSON confirmation and dashboard ingress.
- Hide model controls that the loaded model/library does not support; keep their underlying capability negotiation.
- Saved effective voice settings show a source label for each control (voice override, global, or neutral/default custom value), without treating unsaved edits as applied.
- Full-width expandable Activity rows with compact value grids; preserve pagination, recorded values and older-record fallback.
- Versioned Windows upgrade from 0.2.7 reuses the corrected JSON-based Docker inspection, copies data locally after confirmation and retains the original directory. The 0.2.7 rollback kit is not modified.
- No changes to model, inference, audio processing, dependency pins, settings defaults or storage schema.

## Verification
- 87 Python tests passed, including scoped global reset, explicit confirmation, preservation of overrides/default voice/pronunciation/credentials, and ingress restrictions. One existing test-dependency deprecation warning.
- Node dashboard function-level tests pass for effective settings, confirmed reset, capability visibility, settings history details, pagination and sample application. Browser test scripts parse.
- Automated Playwright rendering could not run in the build environment. The 0.2.8 Settings and expanded Activity views were manually verified on Windows.
- Windows 0.2.8 smoke tests passed: normal and streaming Wyoming, optional HTTP authentication, WAV/PCM/MP3, isolated backup restoration, and dashboard reset. Test listeners confirmed clear normal/streaming and HTTP WAV/MP3 playback.
- Windows Docker upgrade and optional HTTP API were checked on the test installation. The public package changes only examples, documentation, and test fixtures; the inference engine and audio DSP remain identical. Native ARM64/AMD64 CI image builds and actual Home Assistant Green inference/playback still need testing.
- Native container publishing and hardware acceptance remain separate verification steps.

- Release CI correction: explicitly flush buffered history in the low-level backup unit test (matching the dashboard export path), install FFmpeg for audio tests, and identify the new source repository through the OCI image label. No speech engine or audio changes.
