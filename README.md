<div align="center">

# Pocket TTS Green Plus

**Natural, customisable, local speech for Home Assistant.**

[![Version](https://img.shields.io/badge/version-0.2.8-25a18e)](pocket_tts_green/CHANGELOG.md)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-add--on-41BDF5?logo=homeassistant&logoColor=white)
![CPU architectures](https://img.shields.io/badge/CPU-ARM64%20%7C%20AMD64-475569)
[![Licence](https://img.shields.io/badge/licence-MIT-25a18e)](LICENSE)

Give your Home Assistant voice assistant a voice of its own — with local voice cloning, a browser-based control panel and individual voice settings, powered by [Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts).

Designed for CPU-only systems, including Home Assistant Green. No dedicated GPU, always-on external PC or paid speech API is required once the model is set up.

[Features](#-key-features) · [Installation](#-installation) · [Voices](#-voices-and-voice-cloning) · [Sound tuning](#-speech-quality) · [FAQ](#-frequently-asked-questions)

</div>

> **Release status:** 0.2.8 has passed automated tests, multi-architecture container builds and Windows Docker speech checks. Native Home Assistant Green performance and end-to-end Assist playback still need hardware validation. The repository and container package are currently private.

## ✨ Key features

- **Local streaming speech** — use Pocket TTS with Home Assistant Assist via Wyoming. Speech is generated in bounded text fragments and audio is delivered as each fragment is ready.
- **Easy voice cloning** — import a recording, select the clearest section, prepare it and preview your new voice, all from the dashboard.
- **Make each voice your own** — tune speech temperature, warmth, brightness, clarity and more separately for every voice.
- **A/B voice comparison** — compare two generations using the same text and starting seed, then apply the settings you prefer.
- **Pronunciation correction** — teach the engine how to say names, device brands and acronyms without editing JSON files.
- **Delivery styles** — map text markers to different voice recordings for a gently spoken response, a cheerful greeting or another delivery style.
- **Speech recovery** — trim excessive leading silence and automatically retry invalid or near-silent fragments once.
- **Performance and activity dashboard** — see how quickly speech is generated, which voice and settings were used, and the current CPU and memory usage.
- **Private backups** — export your voices, settings and other user data, or verify a backup without touching live files.
- **Optional HTTP API** — use the same engine from supported OpenAI-compatible speech clients, with bearer authentication.

## 🖥️ Your control panel

Open **Pocket TTS Green** from Home Assistant's sidebar, or use the add-on's **Open Web UI** button. The web interface is included in the add-on; there is no separate dashboard service to install.

| Dashboard tab | What you can do |
| --- | --- |
| **Overview** | Check inference speed, scheduler status, CPU and memory. |
| **Voices** | Import and manage voice profiles, preview speech and configure delivery styles. |
| **Quality comparison** | Compare voices and audio settings side by side, listen and download WAVs. |
| **Pronunciation** | Add or edit pronunciation rules and preview their effect. |
| **Activity** | Filter recent speech requests and inspect timings and effective voice settings. |
| **Backup & restore** | Download user data, verify an archive or restore a backup. |
| **Settings** | Adjust global defaults, tune individual voices and inspect their saved effective settings. |

Most speech quality settings take effect for future requests as soon as they are saved, without restarting the add-on.

<details>
<summary><b>How everything fits together</b></summary>

```mermaid
flowchart LR
    HA["Home Assistant Assist"] --> W["Wyoming"]
    Client["Optional API client"] --> HTTP["Authenticated HTTP API"]
    subgraph Local["Pocket TTS Green Plus · local hardware"]
        W --> E["Shared Pocket TTS engine"]
        HTTP --> E
        UI["Web dashboard"] --> E
        Data["Private voices & settings"] --> E
        E --> Audio["Generated speech"]
    end
    Audio --> Playback["Requesting client / speaker"]
```

The dashboard, Wyoming and the optional HTTP API all share the same model. The arrows represent the speech workflow, not separate network services.

</details>

## 💻 Hardware and requirements

| | Requirement |
| --- | --- |
| Home Assistant | An installation with support for add-ons (apps) |
| CPU | ARM64 (aarch64) or AMD64 (x86-64) |
| GPU | Not required |
| Model | Kyutai Pocket TTS 18M REFL, English |
| First start | Internet access and authorised Hugging Face model access |
| Everyday synthesis | Local CPU inference; no remote speech API needed |

Home Assistant Green is the primary design target, but its latency and memory use still need hardware measurements. On a 4 GB system, avoid running two TTS models at once. Start with the default CPU thread settings.

## 🔑 Hugging Face setup

Pocket TTS Green Plus deliberately uses the voice-cloning-capable weights, rather than silently falling back to a model without cloning support.

1. Create or sign in to a [Hugging Face account](https://huggingface.co/).
2. Visit [kyutai/pocket-tts](https://huggingface.co/kyutai/pocket-tts) and accept the gated model terms.
3. Create a [read token](https://huggingface.co/settings/tokens) with access to the model.
4. Paste the token into the add-on's **Configuration → hf_token** field.

A fresh installation needs authorised access even when using built-in voices. An already-authorised cached model may work without another download. Keep your token private.

## 🚀 Installation

> **Private release:** The standard Home Assistant custom-repository installer cannot authenticate to a private GitHub repository out of the box. The repository and the GHCR image must both be accessible to Supervisor before the steps below can be used. Making the repository public alone is not sufficient if the container package remains private.

Once the repository and image are accessible:

1. Open **Settings → Add-ons / Apps → Store** in Home Assistant.
2. Open the three-dot menu and choose **Repositories**.
3. Add the repository URL:
   ```text
   https://github.com/Sovrrin/pocket-tts-green-plus
   ```
4. Find **Pocket TTS Green Plus** and select **Install**.
5. Enter your Hugging Face token in **Configuration**, enable **Start on boot** if desired, then click **Start**.
6. Check the add-on logs for successful model loading. Open its web UI and confirm that voice-cloning weights are available.

### Connect Home Assistant Assist

1. Go to **Settings → Devices & services** and configure the discovered Wyoming integration.
2. Open **Settings → Voice assistants**, choose the assistant you want to use, and select the Wyoming text-to-speech engine.
3. Select a voice and test playback on your intended device.

If Wyoming discovery does not appear, check the add-on logs and the integration's connection settings. The Wyoming port is `10223`. See [the detailed add-on documentation](pocket_tts_green/DOCS.md) for interface details.

## 🎙️ Voices and voice cloning

### Built-in voices

The default voice is **Alba**. Eight built-in voices are available:

`alba` · `marius` · `javert` · `jean` · `fantine` · `cosette` · `eponine` · `azelma`

### Import your own voice

1. Open **Voices → Import a recording**.
2. Give the profile a name, such as `example_voice`, and choose a clear voice recording that you have permission to use.
3. Select the clearest section, up to 30 seconds. Avoid music, overlapping speakers and excessive noise.
4. Choose **Normalised** for consistent loudness, or **Original levels** to convert the format without loudness adjustment.
5. Click **Preview selected section**, then **Import and prepare voice** when you are satisfied.
6. Use **Voice preview** to hear the cloned voice. To use it by default, select it under **Settings → Global speech settings** and save.

The original recording is preserved. The selected section is converted to mono, 24 kHz, 16-bit PCM WAV and the corresponding voice embedding is cached locally. There is no need to edit files over a network share.

## 🎚️ Speech quality

### Global settings vs. per-voice settings

**Global speech settings** are the defaults for every voice. **Per-voice quality** lets you override only the values you want for a specific voice.

For example, a custom voice can have its own warmth and de-essing, while other voices continue to use the global defaults. Blank overrides inherit the global values. The **Saved effective settings** panel shows what will actually be used.

<details>
<summary><b>What does each audio control do?</b></summary>

| Control | What it changes |
| --- | --- |
| Temperature | How much variation the model can use when generating speech. |
| Generation token limit | How much text is grouped for model generation; compare latency and phrasing when tuning it. |
| Output gain | Overall signal level. |
| Tail padding / EOS | Final silence and model sentence-ending behaviour. |
| Noise clamp | Experimental limit on sampled model noise; not a recording denoiser. |
| Warmth | Body and fullness in lower frequencies. |
| Vocal presence | Forwardness and articulation. |
| Brightness | Air and high-frequency detail. |
| De-essing | Reduces sharp S and SH sounds. |
| Harshness reduction | Softens brittle or sharp upper-mid frequencies. |
| Compression | Reduces loud-to-quiet differences. |
| Peak protection | Reduces peaks that would otherwise overload the output. |
| Trim excessive leading silence | Removes abnormally long, quiet starts without removing internal pauses. |

</details>

Select **Custom — advanced audio** to access EQ and dynamics controls. Start with the original output and make small changes; aggressive processing may change the character of a cloned voice.

**Reset to defaults** restores global quality, tail padding and EOS controls without deleting your recordings, selected default voice or per-voice overrides. **Reset to global** removes the selected voice's overrides.

### Compare before changing your voice

1. Open **Quality comparison** and enter a representative test passage.
2. Select the same voice for A and B if testing settings, or select different voices to compare profiles.
3. Change one setting at a time and keep the same seed and playback volume.
4. Click **Generate A and B**, listen to both samples and inspect their timings.
5. Choose **Apply tested A/B settings to voice** to save the preferred result.

Previews do not change live settings until you explicitly apply them. A matched starting seed helps comparisons, but does not guarantee identical underlying audio; recovery retries may advance the seed.

## 🧠 Delivery styles

Delivery styles let an LLM select a recorded voice profile for a particular tone. The styles are not model-native emotion or speed controls.

For example, import recordings as `example_voice` and `example_gentle`. In **Voices → Delivery-style mapping**, configure:

| Style | Voice profile |
| --- | --- |
| `normal` | `example_voice` |
| `gentle` | `example_gentle` |

An LLM can then send marked text, such as:

```text
[[tts:style=gentle]] It's getting late, so I've dimmed the lights.
[[tts:style=normal]] Everything is ready for tomorrow.
```

<details>
<summary><b>Example voice-assistant instructions</b></summary>

```text
Speak naturally and keep responses concise.
Use [[tts:style=gentle]] when a softer delivery is appropriate.
Use [[tts:style=normal]] when returning to ordinary speech.
Only use the style markers that have been configured.
Do not invent new tags.
```

</details>

Recognised markers select the mapped voice and are removed from the spoken text. A style remains active until another marker changes it; each new reply begins with the base voice. Unknown bracketed text is preserved. See [style documentation](pocket_tts_green/DOCS.md#delivery-styles) for legacy markers.

## 📖 Pronunciation dictionary

Correct troublesome words from the **Pronunciation** tab. For example:

| Word | Replacement | Case-sensitive? |
| --- | --- | --- |
| HA | Home Assistant | Yes |
| MQTT | M Q T T | No |
| WLED | W L E D | No |

Click **Add rule**, enter the word and replacement, and use **Speak preview** to hear the current rules before saving. Select **Save pronunciation rules** to make them available for future speech.

Rules use whole-word matching, longest match first, and a single substitution pass. Case sensitivity is configurable, so an abbreviation such as HA need not change the pronunciation of ordinary words.

## 📊 Performance and activity

The **Overview** dashboard reports recent successful request timings. The **Activity** tab keeps a rolling record of up to 200 requests for up to 30 days, with filters for voice, interface and outcome.

| Metric | What it means |
| --- | --- |
| First audio | Time until audio is first available to the speech interface; not necessarily speaker playback latency. |
| Queue wait | Time spent waiting for the shared inference worker. |
| Generation | Time spent advancing the model. |
| RTF | Model generation time divided by generated audio duration. Below 1.0 means generation is faster than the audio duration. |
| Voice-profile load | Time spent loading the selected voice. |
| Audio processing | Time spent on audio DSP, trimming and output conversion. |

Expand a request's details to inspect its audio length, fragments, recovery retries, removed leading silence and saved effective settings. Full spoken text is not retained by default.

Live speech takes priority over previews and imports, with a fairness rule for background work.

## 🔌 Optional HTTP speech API

Wyoming is the primary Home Assistant interface. If another application needs a speech endpoint, enable the optional HTTP API in the add-on's configuration.

1. Set `http_api_enabled` to `true`.
2. Set a private `http_api_key`.
3. Map TCP port `8098` in the add-on's network settings, then restart the add-on.

Endpoint: `POST /v1/audio/speech`

Example using a built-in voice:

```bash
curl "http://HOME_ASSISTANT_IP:8098/v1/audio/speech" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"pocket-tts","input":"Good morning. Your home is ready.","voice":"alba","response_format":"wav"}' \
  --output speech.wav
```

Supported output formats: `wav`, `pcm`, `mp3`. Responses contain the completed audio rather than a streaming HTTP audio response; speaking-rate control is not supported. This is a local speech endpoint, not a full OpenAI API implementation.

The API is disabled and unmapped by default. Keep it on a trusted network and do not forward the port from your router. Do not include real API keys in examples.

## 🔒 Privacy, backups and restoration

Your custom voice recordings, prepared audio, embeddings, settings and activity history belong to your local installation. They are not part of the distributed application source or container image.

Use **Backup & restore → Download backup ZIP** to export your user data, including original and prepared recordings, voice definitions, pronunciation rules, style mappings, settings and history. Model weights, generated embeddings and API secrets are excluded.

- **Verify backup without restoring** checks an archive in an isolated temporary directory without changing live data.
- **Restore backup** stages and validates the archive before replacing matching user files. Export a current backup first and restart the add-on after restoring.
- Keep backup ZIPs and original recordings private and stored independently of the add-on. Uninstallation may remove the private data directory.

For users migrating from a legacy Pocket TTS installation, the add-on uses copy-based migration from a read-only legacy share. Review the [migration notes](pocket_tts_green/DOCS.md#migration-notes) and reselect your default voice after importing.

## ❓ Frequently asked questions

<details>
<summary><b>Will it work with my main PC switched off?</b></summary>

Yes, when the add-on is installed and running on Home Assistant hardware. Model inference is local to that machine; other parts of an Assist pipeline (such as a cloud LLM) may still require internet access.

</details>

<details>
<summary><b>Why does my custom voice sound different on my phone or speaker?</b></summary>

Speaker frequency response, playback volume and sample choice affect perceived quality. Compare using the device you actually intend to use, and avoid over-processing a voice.

</details>

<details>
<summary><b>Do I lose my voices when updating?</b></summary>

Application updates normally preserve the installation's private data directory. Back up before upgrading or uninstalling. A fresh installation starts with the built-in voices, not another user's personal profiles.

</details>

<details>
<summary><b>Does it support other languages or adjustable speaking speed?</b></summary>

This release is intentionally English-only, with one pinned model. Speaking-rate control, automatic language detection and additional production models are not currently supported.

</details>

## 🛠️ Technical details and validation

<details>
<summary><b>Model, architecture and interfaces</b></summary>

| Component | Value |
| --- | --- |
| Pocket TTS library | 4.0.1 |
| Production model | `english_18m_refl_2026-10` (unquantised) |
| Architectures | `aarch64`, `amd64` |
| Add-on slug | `pocket_tts_green_plus` |
| Container image | `ghcr.io/sovrrin/pocket-tts-green-plus:0.2.8` |
| Wyoming | TCP 10223 |
| Dashboard | Home Assistant ingress, port 8099 |
| HTTP speech API | TCP 8098, optional |
| Default temperature / token limit | 0.30 / 24 |
| User data | Private `/data` |

The production model does not automatically fall back to smaller or quantised variants. Extra sampler steps and chunk continuation are not supported by the pinned model/library. The source archive and detailed documentation cover the remaining add-on options.

</details>

### Release validation

- 87 Python tests and dashboard logic checks passed.
- GitHub Actions built and published both container architectures and the multi-architecture manifest.
- The published image passed Windows Docker diagnostics for normal and streaming Wyoming synthesis, HTTP authentication, WAV, PCM, MP3 and isolated backup restoration. Generated normal/streaming and HTTP speech was also checked by listening during Windows testing.
- Dashboard settings and reset behaviour were tested on Windows.
- **Native Home Assistant Green inference and end-to-end Assist playback remain unverified.**

[Release build workflow](https://github.com/Sovrrin/pocket-tts-green-plus/actions/runs/52310364541) · [Build report](BUILD_REPORT.md) · [Detailed documentation](pocket_tts_green/DOCS.md) · [Changelog](pocket_tts_green/CHANGELOG.md)

The [versioned source archive](pocket_tts_green/pocket-tts-green-plus-0.2.8.tar.xz) contains the runtime source, tests and benchmark scripts. Supervisor-facing metadata remains directly in the add-on folder. GitHub Actions tests the same runtime archive that the Docker build extracts.

<details>
<summary><b>Benchmark on target hardware</b></summary>

Extract the source archive and follow its benchmark prerequisites. For example:

```bash
python scripts/benchmark_model.py --max-tokens 24 --runs 3 --output-dir benchmark-24
python scripts/benchmark_model.py --max-tokens 50 --runs 3 --output-dir benchmark-50
```

Keep 24 tokens as the production default unless target-hardware measurements and listening tests justify a change. Optional int8 benchmarking is separate from the production engine.

</details>

## 🙏 Credits and licence

- [Kyutai Pocket TTS](https://github.com/kyutai-labs/pocket-tts) — the speech synthesis and voice-cloning model.
- [MisterEcks / Pocket TTS Streaming](https://github.com/MisterEcks/pocket-tts-streaming) — the upstream Home Assistant streaming TTS project.
- [Home Assistant](https://www.home-assistant.io/) and [Wyoming](https://github.com/rhasspy/wyoming) — the local voice-assistant ecosystem and speech protocol.

The add-on source is distributed under the [MIT licence](LICENSE). Upstream Pocket TTS and model weights are subject to their own terms.
