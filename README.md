# release.voice.rotate

The ATC voice pack for [Rotate](https://flightrotate.com) Bridge.

Rotate Bridge speaks its ATC on your own PC. That covers the controllers, the ATIS, the other pilots and your own readbacks, and no internet connection is needed during the flight. The voices need about 117 MB of data, too much to put inside Bridge itself. So the data is published here as a release, and Bridge downloads it once.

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
| `voices/*.bin` | 33 voices (see below) | 16 MB |
| `lexicon/{us,gb}_{gold,silver}.json` | Misaki pronunciation lists for American and British English | 12 MB |
| `NOTICE.txt`, `LICENSE-Apache-2.0.txt`, `lexicon/LICENSE-misaki.txt` | Attribution and licence | — |

The download is about 78 MB. Unpacked, the pack takes about 117 MB.

| Prefix | Voices | Used for |
|---|---|---|
| `am_`, `af_` | 9 male, 11 female, American English | Controllers, the ATIS, AI pilots |
| `bm_`, `bf_` | 4 male, 4 female, British English | Controllers, the ATIS, AI pilots. Also pilots from Singapore, Malaysia, Australia and New Zealand |
| `jm_`, `jf_` | 1 male, 1 female, Japanese | Pilots of Japanese airlines, speaking English |
| `zm_`, `zf_` | 2 male, 1 female, Mandarin | Pilots of airlines from China, Hong Kong, Taiwan and Macau, speaking English |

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

## Licences

The pack is made of these works, all under the Apache License 2.0. The full licence text is in [LICENSE](LICENSE), and the attribution is in [NOTICE.txt](NOTICE.txt).

| Work | By | Source |
|---|---|---|
| Kokoro-82M | hexgrad | [huggingface.co/hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) |
| ONNX export and voice files | onnx-community | [huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX) |
| Misaki English lexicons | hexgrad | [github.com/hexgrad/misaki](https://github.com/hexgrad/misaki) |

Bridge runs the model with ONNX Runtime (MIT licence). ONNX Runtime ships inside Bridge, not in this pack. espeak-ng is not used.

## Help

For questions or problems, join the Rotate Discord: [discord.gg/KJQ2XF7mq4](https://discord.gg/KJQ2XF7mq4).
