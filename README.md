# D5Ui models

نماذج التعرف على الصوت لتطبيق D5Ui (عربي وإنجليزي ولغات أخرى). الملفات في صفحة Releases.

Speech recognition models for D5Ui. The files are in Releases.

| File | Model | Size | SHA-256 |
|---|---|---|---|
| `D5Ui-voice-base.bin` | Whisper base, multilingual, ggml q8_0 (fast) | 81,768,585 | `c577b9a86e7e048a0b7eada054f4dd79a56bbfa911fbdacf900ac5b567cbb7d9` |
| `D5Ui-voice-small.bin` | Whisper small, multilingual, ggml q8_0 (more accurate) | 264,464,607 | `49c8fb02b65e6049d5fa6c04f81f53b867b5ec9540406812c643f177317f779f` |

Unmodified copies of `ggml-base-q8_0.bin` and `ggml-small-q8_0.bin` from [ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp), renamed. Models by OpenAI, conversion by the ggml authors, MIT licence (see `LICENSE`).
