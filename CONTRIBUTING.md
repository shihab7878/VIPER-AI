# Contributing

This is a solo project but PRs are welcome.

## Where help would be great

- **Performance** — if you know tricks for ARM big.LITTLE thread affinity, NEON optimization, or getting NPU acceleration working on Android with llama.cpp, I'd love to hear it
- **Model testing** — I've only tested Qwen3. The JNI bridge should work with any GGUF model (Llama 3.2, Phi-4, Gemma 2, etc) but I haven't verified
- **Device testing** — I only have a Pixel 7 and Galaxy A52. Reports from other devices would be really helpful, especially different SoCs
- **PDF extraction** — the regex-based extractor is janky. PdfBox-Android would be better but adds ~2MB. Open to ideas

## Probably won't merge

- State management libraries (Hilt, Koin) — keeping dependencies minimal on purpose
- Jetpack Navigation — single-activity with state hoisting is fine for this
- Cloud/server features — the whole point is offline
- UI frameworks beyond Compose — no XML layouts

## Building

See README. First build is slow because CMake fetches llama.cpp source.

## Code style

Nothing strict. Match what's there. Android Studio defaults.
