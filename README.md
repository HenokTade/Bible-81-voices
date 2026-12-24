# Bible 81 voices

Offline reading voices for the **Ethiopian Bible 81** app (ሰማንያ አሐዱ). The app downloads them from the
[releases](../../releases) of this repository when the reader asks for them, so they are not built into the app.
Each file is gzip-compressed; the app checks its size and SHA-256 after unpacking.

## Amharic voice: `amharic.onnx.gz`

“MMS-TTS Amharic” from Meta's [Massively Multilingual Speech](https://huggingface.co/facebook/mms-tts-amh) project,
converted to ONNX by hadamard-2 on Hugging Face. Licence: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
(see `LICENSE-MMS-CC-BY-NC-4.0.txt`). **Non-commercial use only.** The file is shared here unchanged, for use in a free app.
Amharic and Ge'ez are both read with this voice.

## English voice: `duration_predictor`, `text_encoder`, `vector_estimator` and `vocoder` (`.int8.onnx.gz`)

Supertonic 2, © 2026 Supertone Inc., in the int8 conversion by the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)
project (`sherpa-onnx-supertonic-tts-int8-2026-03-06`). Licence: BigScience Open RAIL-M (see `LICENSE-Supertonic.txt`),
which allows sharing but forbids the harmful uses it lists. The files are shared here unchanged.

## Checksums (of the unpacked files)

| File | Bytes | SHA-256 |
|---|---|---|
| `amharic.onnx` | 114029714 | `ff00164b59d45167c025f1e76085b173a6e55a2da365f65bdfce0a86e4bd1aaf` |
| `duration_predictor.int8.onnx` | 1521526 | `6d556b3691165c364be91dc0bd894656b5949f5acd2750d8ec2f954010845011` |
| `text_encoder.int8.onnx` | 27431318 | `dd5f535ed629f7df86071043e15f541ce1b2ab7f1bdbce4c7892b307bca79fa3` |
| `vector_estimator.int8.onnx` | 40686657 | `9cce89801068dc998719fbc91777f99f3f4d16ee36592281f8703f32e305daa2` |
| `vocoder.int8.onnx` | 25977132 | `db99c36fb871fbfb128b903662995f2e22213e875f2434f319f8d10ee0f10e90` |
