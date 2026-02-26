# Hush AI — Offline AI for Android

Runs Qwen3 models locally on your phone. No internet required. No data collection. No cloud. No accounts.

## Why another local LLM app?

I tried PocketPal, MNN Chat, and a few others. They either use React Native, depend on libraries that don't support Qwen3 yet, or only work on Pixel 9+. I wanted something native that works on any phone with 4GB+ RAM, so I built my own.

## Models

| Tier | Model | Size | Speed (Pixel 7) |
|------|-------|------|-----------------|
| Swift | Qwen3-0.6B Q4_K_M | 484 MB | ~15 tok/s |
| Smart | Qwen3-1.7B Q4_K_M | 1.28 GB | ~8 tok/s |
| Genius | Qwen3-4B Q4_K_M | 2.5 GB | 4-6 tok/s |

Downloads from HuggingFace on first launch. Recommends a tier based on your RAM.

## The JNI bridge

The main reason this exists. No Kotlin/Java library supports Qwen3 GGUF as of Feb 2026 — kotlinllamacpp is stuck on an old llama.cpp version and java-llama.cpp chokes on the qwen3 architecture.

I wrote a ~350 line C++ JNI bridge that talks to llama.cpp directly. It only depends on `llama.h` (avoiding the `common/` headers that break between releases), uses FetchContent to pull a pinned llama.cpp tag, and compiles with ARM NEON flags for reasonable phone performance.

See `app/src/main/cpp/` if you're interested.

## Features

- Chat with streaming responses
- PDF and Word doc analysis (text extraction + ML Kit OCR for scanned docs)
- Conversation history in local SQLite
- Deep linking — phone numbers, addresses, emails in responses get action buttons
- Everything offline after model download

## Performance

Honest numbers on real devices:

- **Pixel 7** (Tensor G2): 4-6 tok/s on Genius (4B), ~6s warm prefill
- **Galaxy A52** (SD 720G): ~8 tok/s on Smart (1.7B), ~9s prefill

Not fast. But it works and nothing leaves your phone.

## Building

```
git clone https://github.com/hushai-app/hushai-android
cd hushai-android
```

Open in Android Studio. First build is slow (10-15 min) because CMake pulls llama.cpp source.

Needs: Android Studio + NDK + CMake, SDK 36, physical ARM64 device (Android 10+).

## Known issues

- Cold start is 15-25s (model loading into RAM)
- PDF text extraction is flaky on complex layouts — falls back to OCR
- Swift (0.6B) quality is pretty bad
- CPU only, no GPU/NPU
- Model downloads don't resume if interrupted

See [Issues](https://github.com/hushai-app/hushai-android/issues) for the full list.

## License

Apache 2.0
