# Pocket TTS Green Plus — 0.2.8

Local Kyutai Pocket TTS 4.0.1 for Home Assistant. This is the expanded successor project, with its own add-on slug, private data directory and Wyoming port. It does not replace or upgrade the preserved Pocket TTS Green 0.1.3 installation.

- Model: `english_18m_refl_2026-10` only, unquantised for production.
- Image: `ghcr.io/sovrrin/pocket-tts-green-plus:0.2.8` (multi-architecture).
- Architectures: `aarch64` and `amd64`.
- Dashboard: Home Assistant ingress on port `8099`.
- Wyoming: TCP `10223`.
- Optional OpenAI-compatible speech API: TCP `8098`, disabled by default.

The app's Supervisor-facing files (`config.yaml`, `Dockerfile`, `README.md`, `DOCS.md`, `CHANGELOG.md` and `translations/en.yaml`) are tracked directly in this directory. Runtime source is kept in the versioned `pocket-tts-green-plus-0.2.8.tar.xz` archive; CI extracts it for tests, and the Dockerfile extracts the same package during image build. Supervisor does not unpack arbitrary source archives itself, which is why the manifest and user-facing documentation are also present directly here.

See the project-root `README.md`, this directory’s `DOCS.md`, and `BUILD_REPORT.md` in the source archive for installation prerequisites, migration, security and the hardware-acceptance checklist.
