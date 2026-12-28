# Pocket TTS Green Plus — Documentation

## Interfaces

| Interface | Address | Notes |
|---|---|---|
| Wyoming | TCP `10223` | Primary Home Assistant TTS interface; Supervisor discovery is registered at startup |
| Dashboard | Ingress port `8099` | Accessed through Home Assistant ingress; direct requests are rejected |
| OpenAI-compatible speech | TCP `8098` | Optional; disabled/unmapped by default; bearer authentication required |

The HTTP API initially accepts `model`, `input`, `voice` and `response_format`. Supported response formats are `wav`, `pcm` and `mp3`. The `speed` parameter is rejected because rate control is not implemented. Audio is returned as a complete response rather than server-sent streaming.

## Model and voice cloning

This release is deliberately fixed to `english_18m_refl_2026-10`, with temperature 0.30. 7M and 2M variants are not included as selectable or supported runtime models. First benchmark the standard 18M build while tuning CPU thread settings. Int8 may be evaluated only through the separate benchmark script as an isolated experiment on the same 18M model; the production add-on always loads the unquantised 18M REFL weights.

Custom voice cloning requires accepting Kyutai's gated model terms and providing a Hugging Face read token. The app checks `model.has_voice_cloning` and refuses to start if Pocket TTS loaded its non-cloning fallback weights. This is intentional: the app must not claim custom cloning is available when it is not.

Pocket TTS currently accepts an audio prompt of up to 30 seconds for a voice reference. The import UI preserves the entire original recording and lets the user select the section (up to 30 seconds) that will be converted into a working WAV with optional loudness normalisation. This is a lightweight time-range selector, not a waveform editor.

## Delivery styles

Styles are voice-reference mappings, not model-native emotion controls. The AI backend should choose a configured marker when appropriate, for example `[[tts:style=gentle]]`. A configured legacy marker such as `[gentle]` can also be accepted. The 0.1.3 naming convention is preserved: `[happy]` selects `<base_voice>_happy` when present, then a standalone `happy` profile. Unknown bracketed text remains literal rather than being swallowed. Style selection persists until another configured marker changes it; each new reply starts with the base voice.

The app cannot guarantee natural laughter, sighing or whispering solely through a marker. Those qualities depend on the actual voice references and the source delivery.

## Pronunciation processing

The new dictionary is stored in `/data/pronunciations.v2.json`, separately from the 0.1.3 flat dictionary. Matching is whole-word and one-pass, with longest matches first. Case-sensitive legacy uppercase keys remain case-sensitive so `HA` does not rewrite ordinary text such as `Ha ha`.

The processing path converts Markdown links/images to their visible labels, recognises only configured delivery markers, segments speech, applies pronunciation substitutions, normalises English text and then sends fragments to the model. The processing is intentionally English-only.

## Scheduling and cancellation

The add-on runs one Pocket TTS model and one model inference worker. Wyoming, HTTP speech, voice previews and voice embedding generation share this scheduler. Live speech has priority over previews and imports, with a fairness rule that lets background work run after its configured wait threshold.

Text intake and audio delivery are outside the model worker. Work is split into bounded fragments, and each generated fragment is buffered under a hard limit before it is delivered. This protects the shared worker from slow network clients at the cost of sending audio at fragment boundaries rather than forwarding every decoder frame immediately. Client cancellation signals Pocket TTS' stop event; cleanup must complete before the worker is reused. A job that cannot clean up triggers a process restart rather than a second concurrent model worker.

## Performance dashboard and history

The dashboard shows current scheduler state, CPU/RAM usage and rolling averages for first audio, queue wait, model-generation time, audio post-processing and voice-profile load. RTF is calculated from time spent advancing the Pocket TTS generator; audio post-processing is recorded separately so the metric remains comparable across releases. History can be filtered by outcome, interface and voice. The activity history stores at most 200 records, expires records after 30 days, and does not store the spoken text by default.

`first_audio_seconds` is the time from request start until the first audio chunk becomes available to the interface. For Wyoming it includes waiting for an incoming sentence fragment. HTTP requests are complete-response requests; the first-audio metric represents first generation output, not a client-playback event.

## Data and backups

User-created data is stored in the app's private `/data` directory. The legacy `/share/pocket_tts_streaming` folder is mounted read-only for copy-based migration. Original recordings, prepared recordings, dictionaries, profiles, style mappings, settings and history are included in the selective dashboard backup. Model weights, Hugging Face caches, generated embeddings and secrets are excluded.

A backup restore validates the archive format, paths, settings types/ranges, voice metadata, pronunciation rules, style mappings, history timestamps and total uncompressed size before changing live files. It stages the complete restore first and rolls back replacements if a later filesystem operation fails. Corrupt history rows are ignored at startup instead of preventing the dashboard from loading. Keep a separate off-device backup before upgrades. App uninstallation may remove private `/data`; export user data before uninstalling.

## Important limitations

- No live Home Assistant Green hardware validation has yet been completed for this 0.2.4 build.
- The Docker image must be built and published for both `aarch64` and `amd64` before installation from a custom repository.
- ARM64 int8 performance and quality are not established. The production add-on is pinned to unquantised 18M REFL; int8 benchmarking is separate and optional.
- The model's 18M REFL CPU latency, memory use, embedding latency and concurrent client limits must be measured on Green.
- Audio delivery is buffered by bounded text fragment; it does not stream each decoder frame to the Wyoming socket while the model is still generating that fragment.
- Speaking-rate control, additional languages, auto language detection, UVR6 integration and dedicated external-app integrations are not included.


## Audio quality and streaming controls

The output path uses soft saturation when volume gain is above 1.0, avoiding the hard-clipping behaviour of a simple clamp. A short edge fade (5 ms by default) is applied to the start and end of each generated text fragment to suppress clicks; set it to 0 to disable it. Gain is dashboard-authoritative after initial setup; edge fade remains in the add-on Options.

The previous 0.1.3 sentence-stream controls are available again: quick yield for a complete single sentence, minimum sentence-fragment length and minimum first-fragment length. The newer bounded sentence splitter is retained; these options tune its buffering behaviour rather than restoring the old `stream2sentence` dependency.

`model_max_tokens` defaults to 24 for the Green-focused configuration. The upstream library default is 50. Use `scripts/benchmark_model.py --max-tokens 24` and `--max-tokens 50` for three-repeat comparisons on the same 18M REFL model and voice; do not assume the upstream default is faster or sounds better on the Green.

## Quality comparison and per-voice settings (0.2.4)

- Settings: token limit 12–50, temperature, gain, tail padding and automatic/default EOS controls are saved. HA Options token/gain/padding values seed a fresh installation only; subsequent changes are made in the dashboard.
- Per-voice settings override global defaults, including when a style selects that voice. Reset clears overrides; rename/delete follows the voice and its settings. Noise clamp limits sampled noise values and is not a denoising filter. Blank inherits (per voice) or disables (global).
- A/B comparison accepts separate voice, temperature, token limit, gain, noise clamp and optional EQ. The seed is scoped to the comparison job; it is reapplied for each bounded fragment. Both previews use the same text, current pronunciation rules, same seed and same live EOS settings. Comparison does not guarantee waveform determinism across devices/threads. Audio is held only in browser object URLs until replaced or the page closes. Downloads are WAV.
- Metrics distinguish model-first-audio (time advancing the model until the first generated audio) from first buffered fragment latency (includes queue, embedding and buffering). Previews return full WAVs, not live playback.
- Ability to set sampler steps exists in the library but the 18M REFL drifting head ignores values above one. The installed 4.0.1 signature does not support teacher-forcing chunk continuation. Unsupported controls are disabled and API attempts to use them are refused; don't change the model to unlock them.
- Original-level import converts to 24 kHz mono 16-bit PCM without loudness normalisation; it does not reconstruct missing detail from MP3. Existing imported WAVs are preserved. Normalised remains the default.
- Diagnostics estimate sustained low level from 20 ms RMS windows and runs >=200 ms, using a threshold relative to overall RMS. This is not VAD or a noise/SNR measurement. Natural quiet pauses are not necessarily a defect. Old diagnostics are recomputed during startup without changing audio.
- Clarity/warm EQ presets are mild short-FIR high-shelf adjustments; peak gain is constrained. Off is unmodified processing. No expensive enhancement model, resynthesis, or guaranteed improvement. Match level and listen before enabling.

## Migration notes

Legacy voice recordings and the flat pronunciation dictionary are copied from `/share/pocket_tts_streaming`. Home Assistant stores each add-on's Options separately, so the previous 0.1.3 default-voice option cannot be read through the new add-on's read-only share mount. After migration, select the former default voice in the new dashboard's Settings. The imported profiles and old `[tag]` naming convention are preserved.

## Silent-fragment recovery (0.2.5)

For each completed model fragment, a conservative energy gate checks for finite samples and at least 40ms cumulative above -55 dBFS in 20ms RMS windows, before user gain/EQ. Empty or near-silent attempts are not sent. One retry re-enters the existing priority queue and uses fresh randomness (seed + 1 modulo 2^32 in seeded comparisons); successful requests retain previous fragments, with no extra model or silent placeholders. If both attempts fail, the request is marked failed. Cancellation and buffer caps are unchanged. Retry counts are visible in the comparison and Activity, and retry time is included in successful timings. Comparisons that recover may use different effective seeds; avoid treating them as strict matched-seed audio comparisons. The gate is not ASR or a voice activity detector: it cannot detect omitted words in otherwise audible fragments, and does not arbitrarily trim pauses.

## Custom audio processing (0.2.6)

The default leading-silence trim removes only prefixes of at least 600 ms below a conservative -65 dBFS RMS threshold (20 ms windows with a peak safeguard), retaining 120 ms before potential speech. It is not VAD or ASR. An intentional long, very quiet opening may be shortened; turn it off if that matters. No internal or trailing silence is touched. Trim runs before enhancement and gain; recovery still precedes trimming.

Select Custom in the audio enhancement menu to enable the new EQ and dynamics. Zero settings are neutral, EQ uses dB and dynamics use 0–100% strength. Peak protection scales the fragment if necessary, rather than saturating; disabling it permits hard clipping if overloaded. The settings are applied per buffered fragment; they do not alter the model, voice embeddings, or references. Use one variable at a time with the same seed in Quality comparison; this still generates A and B separately. Global settings can be overridden per voice. The previous presets remain unchanged. There is no neural enhancement, spectral denoiser, or independent same-waveform comparison in this candidate.

## Reliability and workflow (0.2.7)

Use **Apply tested A/B settings to voice** only after listening to the corresponding sample. It saves the settings used to request that sample (not subsequent edits) to that selected voice; it replaces that voice's quality overrides, not its recording or global defaults. Seed and test text are not saved. Per-voice noise clamp has separate Inherit, Off and Custom value modes.

Activity shows 25 entries per page. Expand Details to inspect distinct effective settings from returned fragments, including style-selected voices; up to eight combinations are retained per request. Older records and requests with no completed fragments may have no snapshot. No full text is stored. Custom settings not specified in any layer use neutral defaults.

Choose a backup ZIP and click **Verify backup without restoring** to exercise the same restore validator and file writes in a temporary isolated directory. It does not replace live data, validate model access, or generate speech. Real restoration still requires restarting the app to reload in-memory state; stop speech clients and export a current backup before a real restore.

## Dashboard settings (0.2.8)

Global defaults apply to voices without overrides. Save global settings changes the global controls and default voice. Reset to defaults requires confirmation and restores global quality, tail padding and EOS only; it keeps the saved default voice, per-voice overrides and all other data. Reset to global removes overrides for the selected voice after confirmation. The saved effective settings grid shows the values and sources currently saved, not unsaved edits. Unsupported sampler and continuation controls are hidden. Activity details expand across the table.
