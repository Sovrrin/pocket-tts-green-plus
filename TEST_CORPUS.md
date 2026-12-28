# Pocket TTS Green Plus — benchmark and listening corpus

Use this fixed corpus for baseline and release comparisons. Keep the text unchanged between model/settings runs. Benchmark cold model load separately from warm synthesis. For the fixed 18M REFL model, run each item three times where practical and retain audio samples for blind listening.

| ID | Category | Test text |
|---|---|---|
| C01 | Natural conversation | Good morning. I wanted to check how you're getting on, and whether there's anything you'd like me to take care of. |
| C02 | Short response | Lovely. I'll sort that out now. |
| C03 | Numbers | There are 28 books, 104 boxes and 1,250 small parts in the storeroom. |
| C04 | Decimals and fractions | The reading was 3.14159, then it dropped to one and a half. |
| C05 | Dates | The appointment is on 27 December 2026, and the follow-up is 3 January 2027. |
| C06 | Times | Please remind me at 7:05 a.m., then again at 8:30 p.m. |
| C07 | Currency | That costs £1.50, while the other option is $1,200.00. |
| C08 | Units | The fan is 12.5 GHz in the comparison chart, and the cable is 2.4 metres long. |
| C09 | Abbreviations | The CPU, GPU, SSD and API are all listed in the report. |
| C10 | Acronyms | NASA and NATO are written as acronyms, while USB is usually spoken letter by letter. |
| C11 | URLs | Open the project guide at https://example.com/docs/setup?mode=quick when you're ready. |
| C12 | Markdown | Read **the important note**, then open [the installation guide](https://example.com/install). |
| C13 | Pronunciation | I asked the assistant to read the Home Assistant dashboard aloud, including the HA status. |
| C14 | Long sentence | The point of this test is to check whether a longer sentence remains fluent, keeps its natural rhythm, and reaches the end without clipping or an awkward pause. |
| C15 | Multi-sentence | The first sentence should finish cleanly. The second sentence should start naturally. The final sentence should not be clipped. |
| C16 | Style marker | A calm opening. [[tts:style=gentle]] A gentler delivery should begin here and continue until the reply ends. |
| C17 | Style change | A neutral beginning. [[tts:style=gentle]] A gentle phrase. [[tts:style=bright]] A brighter phrase. |
| C18 | Interrupt | This is a deliberately longer utterance intended to be interrupted during playback so cancellation latency and the next request can be checked. |

## Procedure

1. Record the Home Assistant app version, fixed model ID (`english_18m_refl_2026-10`), temperature, EOS configuration, PyTorch intra/inter-op thread counts and voice profile.
2. Record cold model-load time, model RSS, available system memory and model download/cache size.
3. Load the selected voice profile and record its initial embedding time. Repeat once to measure cached profile access.
4. Run the corpus three times. Keep first-audio latency, generation time, audio duration, RTF, queue wait and peak/current RSS.
5. Listen for pronunciation, naturalness, clipping, cut-off endings, abrupt starts, gaps and consistency across sentences.
6. For concurrency, submit several live requests and a background preview/import. Check that live speech remains responsive and background work eventually gets a turn.
7. For cancellation, interrupt a running request, immediately submit another request and measure time until the worker is safely reusable.
8. Repeat with different PyTorch thread settings. Only after the unquantised 18M baseline is established, optionally run the separate benchmark script with int8 on the same 18M model. Do not test or switch to 7M/2M as part of this release.
9. Save results and audio under a folder named with the app version and model ID. Do not overwrite earlier baseline results.

## Acceptance guidance

There is no asserted Green latency target until the 0.1.3 baseline has been measured on the actual device. A performance optimisation must not replace the 18M REFL baseline just because it is faster: voice quality, EOS behaviour, pronunciation and cancellation reliability must remain acceptable.

## 0.2.4 pronunciation / chunk-boundary listening checks

- The weather behaves.
- If the weather behaves, we can walk through the park.
- Good morning. We could wander through the park later and stop at the little shop on the corner for a cup of tea, if the weather behaves. The final sentence should remain clear and complete.

Compare 24/32/40/50 tokens with the same voice, temperature and paired seed. Check skipped or repeated syllables around “behaves”, gaps, clipped endings, and natural accent/prosody; listen at matched volume. No pronunciation fix is claimed until verified by ear.

## 0.2.5 silent fragment regression

Test short and multi-sentence inputs across a range of seeds and voice profiles. On a fully silent fragment, check that the retry is reported and either produces audible speech or fails explicitly. Test cancellation and a second failed attempt. Audio-only silence checks do not prove all words were spoken.

## 0.2.6 leading silence and output processing

Compare trimming off and on using identical text, voice, seed and generation settings. When a clip has excessive leading silence, trimming should remove the excess but preserve the complete sentence and normal speech onset. Include a nonfailure control. For custom audio effects, change one control at a time and judge at matched volume. Repeat with Wyoming on the target hardware.

## 0.2.7 reliability smoke checks

- Run the Windows diagnostic launcher against the already running server. Listen to both generated Wyoming clips for missing/repeated words. The console should confirm isolated backup restoration after recent Wyoming records, and only test HTTP if already enabled.
- Generate an A/B pair, change one of the visible controls without regenerating, then apply a tested sample. Confirm saved settings follow the tested sample and not the edited input. Verify another voice's overrides and global settings remain unchanged.
- In Activity, expand the new preview/Wyoming Details, then check pagination and old records. Old records must not present current settings as if they were historical.
- In Backup & restore, select a previously downloaded backup, click Verify backup without restoring, then confirm live voices/settings unchanged.

## 0.2.8 dashboard smoke checks

1. Refresh Settings after upgrade and verify the saved default voice and individual voice overrides are unchanged. The saved effective values must agree with the latest Wyoming details after a new request.
2. Verify sampler steps and chunk continuation are hidden on 18M REFL.
3. Expand Activity Details and check the full-width grid; collapse again.
4. If testing reset, make a backup first and record global values; cancel reset once and confirm no change. Then confirm reset, verify global defaults and that individual voice overrides and selected default voice remain unchanged. Restore only the desired global values manually before continuing (no need to restore the entire backup).
