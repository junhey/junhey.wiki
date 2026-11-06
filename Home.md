# Model Notes

Explainers for audio and video models. Each article opens with the conclusion, then numbered claims you can check against the body, and ends with one action you can finish today.

Read [[Style-Guide]] before you write, and again after the draft. The map of closed video models is [[Video-Models]].

## Speech to text

- [[Whisper]] — OpenAI's MIT speech recognizer. One model transcribes, and a multilingual checkpoint can translate into English.
- [[Qwen3-ASR]] — Alibaba's 2026 recognizer for 52 languages and dialects, including singing, with an optional aligner for timestamps.

## Text to speech

- [[Kokoro]] — an 82M Apache voice with named speakers. It does not clone a recording.
- [[Qwen3-TTS]] — preset speakers, a written voice design, or a short clone. The checkpoint you load chooses which of those you get.
- [[CosyVoice]] — a 0.5B zero-shot clone aimed at messy real-world audio, with streaming in the publisher's design.
- [[Breeze-TTS-2]] — English and Chinese weights. The code is Apache 2.0. The weights and self-hosted audio are research and non-commercial.

## Music

- [[ACE-Step]] — local song generation under MIT. The publisher's speed and memory figures are claims to test, not a guarantee.
- [[Suno]] — a closed song product. You use their app. The weights are not a public download.

## Video

- [[Video-Models]] — the four questions to ask before a leaderboard: download, license, sound, and whether your machine can run it.
- [[Sora]] — OpenAI's closed video model. Public 2026 notes describe native sound and no weight download.
- [[Veo]] — Google's closed video model, reached through Gemini or Vertex rather than a local checkpoint.
- [[Kling]] — Kuaishou's closed video model, billed through their product, not a file you clone.
- [[Wan]] — Alibaba's downloadable Wan 2.2 line is Apache 2.0. Later Wan versions were described as API-only in October 2026.
- [[LTX]] — Lightricks' open audio-video model. The code is Apache 2.0. The weights use a separate community license.

## Language

- [[Ollama]] — a local player for language models. It is not how you download the video models above.

## How to read

Start with “1. Conclusion” and “2. Claims”. Figures come from public docs and public comparisons. Each article records the date it was checked.
