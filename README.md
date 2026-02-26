# Hush AI — Offline AI for Android

Runs Qwen3 models locally on your phone. No internet required. No data collection. No cloud. No accounts.

Built with native Kotlin + a custom JNI bridge to llama.cpp.

## Why another local LLM app?

Existing options either use React Native (performance overhead), depend on unmaintained libraries (kotlinllamacpp broke at b4920, java-llama.cpp doesn't support Qwen3), or only work on Pixel 9+ (Gemini Nano). I needed something that works on any ARM64 phone with 4GB+ RAM, so I wrote a custom C++ bridge instead.

## Models

| Tier | Model | Size | Speed (Pixel 7) |
|------|-------|------|-----------------|
| Swift | Qwen3-0.6B Q4_K_M | 484 MB | ~15 tok/s |
| Smart | Qwen3-1.7B Q4_K_M | 1.28 GB | ~8 tok/s |
| Genius | Qwen3-4B Q4_K_M | 2.5 GB | 4-6 tok/s |

Models download from HuggingFace on first launch. The app recommends a tier based on available RAM.

## The JNI bridge

The interesting part is in `app/src/main/cpp/jni/hush_llama_bridge.cpp`. Custom C++ bridge to llama.cpp b7446, because no existing Kotlin library supported Qwen3 when I started building this.

Key decisions:
- Only depends on `llama.h` — not `common.h`, which breaks between llama.cpp releases
- Uses the sampler chain API (the old `llama_sampling_*` functions were removed)
- All token ops go through `llama_model_get_vocab()` (the old model-based API is deprecated)
- `rope_freq_base = 0` so it reads from GGUF metadata — never hardcode this for Qwen3
- `LLAMA_BUILD_COMMON=OFF` in CMake to avoid build breakage
- `-O3` with ARM dotprod/fp16 flags for decent speed on phone CPUs
- Chunked prompt processing so it handles any context length without crashing

If you're trying to get Qwen3 running on Android natively in Kotlin, this is probably the part you want.

## Features

- **Chat** with streaming responses and conversation history
- **Document analysis** — drag in PDFs or Word docs, ask questions about them
- **OCR fallback** — scanned/image PDFs get processed via ML Kit offline OCR
- **Deep linking** — AI responses with phone numbers, addresses, or emails get action buttons (Call, Maps, Email, WhatsApp)
- **Privacy** — everything runs on-device, conversations stored in local SQLite, no network calls except model download

## Performance

Tested on real devices, honestly:

- **Pixel 7** (Tensor G2): Genius 4B at 4-6 tok/s, ~6s warm prefill, ~21s cold
- **Galaxy A52** (SD 720G, 6GB): Smart 1.7B at ~8 tok/s, ~9s prefill

It's not fast. But it works, and nothing leaves your phone.

## Building

```
git clone https://github.com/hushai-app/hushai-android
cd hushai-android
```

Open in Android Studio (Ladybug or newer). First build takes 10-15 min — CMake fetches and compiles llama.cpp from source via FetchContent.

Requirements:
- Android Studio with NDK and CMake
- Android SDK 36
- Physical ARM64 device (Android 10+) — emulator won't work well for inference

## Known issues

See [Issues](https://github.com/hushai-app/hushai-android/issues) for the full list. The big ones:

- First model load after app restart takes 15-25s (cached after that)
- PDF regex extractor works ~70% of the time — falls back to OCR for the rest
- Swift (0.6B) quality is pretty bad — only useful for simple factual questions
- No GPU/NPU acceleration — CPU only
- No download resume — interrupted model downloads restart from zero

## Project structure

```
app/src/main/
├── cpp/
│   ├── CMakeLists.txt             # Fetches llama.cpp b7446, ARM64 build config
│   └── jni/
│       └── hush_llama_bridge.cpp  # Custom JNI bridge (~350 lines)
└── java/app/hushai/android/
    ├── MainActivity.kt            # Chat UI, conversation management
    ├── NativeBridge.kt            # Kotlin JNI interface + prompt formatting
    ├── LLMEngine.kt               # Model definitions, download logic
    ├── ModelScreen.kt             # Model selection with RAM detection
    ├── DownloadScreen.kt          # Download progress + cancel
    ├── OnboardingScreen.kt        # First-launch privacy intro
    ├── PdfReader.kt               # PDF text extraction + OCR fallback
    ├── ActionDetector.kt          # Deep link detection in responses
    └── ConversationDB.kt          # SQLite conversation storage
```

## License

Apache 2.0

## Links

- Website: [hushai.app](https://hushai.app)
- Contact: hello@hushai.app
