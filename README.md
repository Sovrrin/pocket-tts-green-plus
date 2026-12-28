# Pocket TTS Green Plus

**Version 0.2.8**

A local, voice-cloning text-to-speech add-on for Home Assistant, built around Kyutai Pocket TTS. It is designed for CPU-only operation, including Home Assistant Green, without requiring a separate PC or a cloud speech API after model setup.

## Features

- Wyoming discovery, normal synthesis and streaming synthesis for Home Assistant Assist.
- Custom voice profiles, recording import, section selection, preparation and previews.
- Editable pronunciation dictionary, English text normalisation and delivery-style mappings.
- Global speech settings and independent per-voice overrides, with saved effective settings and a scoped reset to defaults.
- A/B quality comparison with a shared text and seed, WAV downloads and optional application of tested settings.
- Optional audio enhancement presets and custom warmth, vocal presence, brightness, de-essing, harshness reduction, compression and peak protection.
- Excessive leading-silence trimming and one automatic retry for invalid or near-silent fragments.
- Performance dashboard, resource use and detailed rolling activity history without storing full speech text by default.
- Selective backup and restore of user data, plus a legacy compatibility export.
- Optional bearer-authenticated OpenAI-compatible speech API supporting WAV, PCM and MP3.

## Model and architecture

| Component | Value |
|---|---|
| Pocket TTS | 4.0.1 |
| Production model | `english_18m_refl_2026-10` (unquantised) |
| Container architectures | ARM64 (aarch64), AMD64 |
| Add-on slug | `pocket_tts_green_plus` |
| Wyoming | TCP 10223 |
| Dashboard | Home Assistant ingress, port 8099 |
| Optional HTTP speech API | TCP 8098, disabled by default |
| User data | Private `/data` |

Production is fixed to the 18M REFL model. Smaller models and quantisation are not automatic fallbacks. Optional int8 benchmarking is separate from production. Extra sampler steps and chunk continuation are not supported by the pinned model/library.

## Installation

The repository and its GHCR container package must be accessible to Home Assistant Supervisor. Standard custom-repository installation does not authenticate to private repositories. Confirm that the versioned multi-architecture image has been published successfully before installing.

1. Accept the gated Kyutai model terms on Hugging Face and create a read token.
2. In Home Assistant, open the add-on store and add this repository: `https://github.com/Sovrrin/pocket-tts-green-plus`.
3. Install **Pocket TTS Green Plus**. Enter your Hugging Face token in the add-on configuration, then start it.
4. Check the logs for successful model loading and Wyoming discovery.
5. Open the dashboard. Select a built-in voice or import your own recording in **Voices**. Set your preferred default voice in **Settings** and save.
6. Select the Wyoming speech engine and desired voice in your Assist pipeline. Test normal playback on your actual device.

For voice-specific tuning, save settings in **Per-voice quality**, not **Global speech settings**. Blank overrides inherit global settings. A/B previews do not change live settings unless explicitly applied.

## Your data and privacy

Custom recordings, prepared voices, model caches, personal settings, API credentials and user backups belong to the local installation, not this repository. Keep independent backups of original recordings. The selective backup ZIP contains user configuration and recordings, but excludes model weights, generated embeddings and API secrets. Store it privately.

The HTTP API is optional and disabled by default. Enable it only if needed, configure a private API key and map its port in the add-on network settings. Do not forward its port from your router.

## Legacy migration

This add-on is separate from the legacy Pocket TTS installation. It copies supported WAV recordings and pronunciation rules from the read-only legacy share without changing the original files. Reselect your default voice in the new dashboard. Keep an independent backup before migration; do not run both speech models at the same time on a 4 GB Green.

## Build and validation

The versioned runtime archive, `pocket_tts_green/pocket-tts-green-plus-0.2.8.tar.xz`, contains the source, tests and benchmark scripts. Supervisor-facing metadata and documentation remain directly in the add-on directory. GitHub Actions tests the exact archive and builds architecture-specific images and a multi-architecture GHCR manifest.

Version 0.2.8 passed 87 Python tests, dashboard logic tests, and Windows Docker checks for Wyoming normal and streaming synthesis, authenticated HTTP WAV/PCM/MP3, isolated backup restoration and the dashboard reset. Playback was checked by listening. **Native Home Assistant Green performance and end-to-end Assist playback are not yet verified.** See [BUILD_REPORT.md](BUILD_REPORT.md) and [add-on documentation](pocket_tts_green/DOCS.md) for details.

To benchmark on target hardware, extract the source archive and follow the benchmark prerequisites in its documentation:

```bash
python scripts/benchmark_model.py --max-tokens 24 --runs 3 --output-dir benchmark-24
python scripts/benchmark_model.py --max-tokens 50 --runs 3 --output-dir benchmark-50
```

Keep 24 tokens as the production default unless hardware measurements and listening tests justify changing it.

## Licence

See [LICENSE](LICENSE). Upstream Pocket TTS and model weights are subject to their own terms.
