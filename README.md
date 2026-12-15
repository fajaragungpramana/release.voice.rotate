# Voice

The ATC voice pack for [Rotate](https://flightrotate.com) Bridge.

Rotate Bridge speaks its ATC on your own PC. That covers the controllers, the ATIS, the other pilots and your own readbacks, and no internet connection is needed during the flight. Since 1.2.0 the pack also holds the speech recognition model for voice input, so you can talk to ATC with a push to talk button, and your voice never leaves your PC. Together this is about 181 MB of data, too much to put inside Bridge itself. So the data is published here as a release, and Bridge downloads it once.

This repository holds only the pack and its licences. There is no code here.

## Installing

### From Bridge (recommended)

1. Open Rotate Bridge and go to **ATC → Settings**.
2. Under **Voice pack**, click **Download voice pack**.

Bridge then:

- downloads the current release;
- checks its SHA-256;
- unpacks it into its own folder;
- uses it from the next ATC session.

You don't need to do anything else. When a newer pack is published, the same card offers **Update to …**.

### By hand

1. Download `rotate-atc-voices-<version>.zip` from [Releases](../../releases).
2. Unzip it into `%LOCALAPPDATA%\RotateBridge\voices\kokoro`, so that `model_quantized.onnx` sits directly in that folder.

ATC settings then shows the pack as *Placed by hand*.

## What is in the pack

| Path | What it is | Size |
|---|---|---|
| `model_quantized.onnx` | Kokoro-82M v1.0, 8-bit ONNX export | 88 MB |
| `voices/*.bin` | 48 voices (see below) | 24 MB |
| `lexicon/{us,gb}_{gold,silver}.json` | Misaki pronunciation lists for American and British English | 12 MB |
| `stt/ggml-base.en-q5_1.bin` | Whisper base.en, whisper.cpp 5-bit ggml format, for voice input (since 1.2.0) | 57 MB |
| `NOTICE.txt`, `LICENSE-Apache-2.0.txt`, `lexicon/LICENSE-misaki.txt`, `stt/LICENSE-whisper.txt` | Attribution and licences | — |

The download is about 139 MB. Unpacked, the pack takes about 181 MB.

| Prefix | Voices | Used for |
|---|---|---|
| `am_`, `af_` | 9 male, 11 female, American English | Controllers, the ATIS, AI pilots |
| `bm_`, `bf_` | 4 male, 4 female, British English | Controllers, the ATIS, AI pilots. Also pilots from Singapore, Malaysia, Australia and New Zealand |
| `jm_`, `jf_` | 1 male, 3 female, Japanese | Pilots of Japanese airlines, speaking English. Mixed with an English voice for the accent (since 1.1.0) |
| `hm_`, `hf_`, `im_`, `if_`, `ff_` | Hindi 2 male, 2 female; Italian 1 male, 1 female; French 1 female | Mixed with an English voice, for the English accent of controllers and pilots from those countries (since 1.1.0) |
| `zm_`, `zf_` | 2 male, 1 female, Mandarin | Pilots of airlines from China, Hong Kong, Taiwan and Macau, speaking English |
| `em_`, `ef_`, `pm_`, `pf_` | Spanish 2 male, 1 female; Brazilian Portuguese 2 male, 1 female | In the pack, not used yet |

- Each ATC position keeps its own voice, and so does each AI callsign.
- Your own lines use the voice of Romeo, Bridge's copilot.
- Accents per country come from Bridge's pronunciation rules, not from extra files.

## How Bridge checks a pack

- The link must be https.
- The download goes to a temporary file. Its SHA-256 must match the one Rotate publishes for that version, otherwise the file is refused.
- The pack you already have is replaced only after the new one has unpacked and is complete. A failed or cancelled download leaves it untouched.
- Bridge writes a small `pack.json` with the version next to the files.

## Publishing a new version

1. Put the files at the root of the zip, or inside one folder in it. These files are required:
   - `model_quantized.onnx`;
   - at least one `voices/*.bin`;
   - `lexicon/us_gold.json`.

   Leave `pack.json` out, because Bridge writes it.
2. Name the zip `rotate-atc-voices-<version>.zip` and attach it to a release tagged `v<version>`.
3. Read its size and checksum:

   ```powershell
   (Get-Item .\rotate-atc-voices-1.0.0.zip).Length
   (Get-FileHash .\rotate-atc-voices-1.0.0.zip -Algorithm SHA256).Hash.ToLower()
   ```

4. Enter the asset link, the SHA-256, the size in bytes and the version in Rotate's app config, under **ATC voice pack**. From then on, Bridge offers the new version.

Never replace the zip of a release that is already published. Its checksum is in the config, so a changed file fails the check. Publish a new version instead.

## Releases

| Version | Zip | Size (bytes) | SHA-256 |
|---|---|---|---|
| 1.0.0 | `rotate-atc-voices-1.0.0.zip` | 81,864,583 | `ea407c5c350af6251bd3eaf17e450934c890add9a3875ffac7ea3f6bca5b79d4` |
| 1.1.0 | `rotate-atc-voices-1.1.0.zip` | 89,063,379 | `23020d6098adca3c0ae220972c2145fcc487a92bc1a0f7915cc7b36106971cd1` |
| 1.2.0 | `rotate-atc-voices-1.2.0.zip` | 145,371,133 | `919c117fbe3c656d1c0ae7b7ec65efe7456cdba186840891f97f1d421d112d94` |

## Licences

The pack is made of these works, all under the Apache License 2.0. The full licence text is in [LICENSE](LICENSE), and the attribution is in [NOTICE.txt](NOTICE.txt).

| Work | By | Source |
|---|---|---|
| Kokoro-82M | hexgrad | [huggingface.co/hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) |
| ONNX export and voice files | onnx-community | [huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX) |
| Misaki English lexicons | hexgrad | [github.com/hexgrad/misaki](https://github.com/hexgrad/misaki) |

Bridge runs the model with ONNX Runtime (MIT licence). ONNX Runtime ships inside Bridge, not in this pack. espeak-ng is not used.

The speech recognition model in `stt/` (since 1.2.0) is under the MIT License. The full texts are in `stt/LICENSE-whisper.txt` inside the pack.

| Work | By | Source |
|---|---|---|
| Whisper base.en | OpenAI | [github.com/openai/whisper](https://github.com/openai/whisper) |
| ggml conversion and 5-bit quantisation | the whisper.cpp project | [huggingface.co/ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) |

Bridge runs it with whisper.cpp through Whisper.net (both MIT), which ship inside Bridge.

## Help

For questions or problems, join the Rotate Discord: [discord.gg/KJQ2XF7mq4](https://discord.gg/KJQ2XF7mq4).
