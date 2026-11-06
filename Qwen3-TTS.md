# Qwen3-TTS

## 1. Conclusion

Qwen3-TTS is a family of speech models, not one file. The CustomVoice checkpoints speak with preset speakers and an optional style instruction. The VoiceDesign checkpoint invents a voice from a written description. The Base checkpoints clone a voice from a short audio clip, and the publisher says about three seconds is enough. You install `qwen-tts` and load the checkpoint whose name matches the job. Confirm the license on that checkpoint's model card before commercial use.

## 2. Claims

1. The checkpoint name selects the job. Loading VoiceDesign will not clone a file, and loading Base is how you clone.
2. CustomVoice has a fixed speaker list. The instruction changes delivery, not identity.
3. The official package is `qwen-tts`. Weights download when you load a Hugging Face id.
4. Ten languages are listed for these 12 Hz models. A speaker's native language is the one the card recommends.

## 3. Body

Checked on 6 November 2026 against the [Qwen3-TTS README](https://github.com/QwenLM/Qwen3-TTS). A small model with only preset voices is [[Kokoro]]. A research-only design-and-clone model is [[Breeze-TTS-2]].

Think of three booths in one studio. Booth A has nine hired speakers and a note about mood. Booth B has no one hired: you describe the voice in words. Booth C records three seconds of a person and tries to continue in that voice. You walk into the booth printed on the checkpoint name. Describing a voice to booth A does not hire a new person.

```bash
pip install -U qwen-tts
```

CustomVoice, from the README, loads `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice` in bfloat16 on `cuda:0` and calls `generate_custom_voice` with `text`, `language`, `speaker`, and an optional `instruct`. Speakers named on the card include `Ryan` and `Aiden` for English, plus Chinese, Japanese, and Korean names. `model.get_supported_speakers()` is the list for the file you loaded. A 0.6B CustomVoice exists for the same kind of job at a smaller size. The 0.6B card does not advertise instruction control. The 1.7B card does.

Voice design uses a different id, `Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign`, and `generate_voice_design(text, language, instruct)`. There is no speaker name.

Cloning uses a Base id such as `Qwen/Qwen3-TTS-12Hz-1.7B-Base`. The README calls this a rapid clone from user audio and says the base models can also be fine-tuned. Do not point that input at a person you have no right to imitate.

The README recommends FlashAttention 2 for memory. It only applies in float16 or bfloat16 on a supported GPU. Skip it and the model still loads. The examples pass `device_map="cuda:0"`.

A September 2026 license index listed this family as Apache-2.0. The Hugging Face card for the exact id you load is the text that counts. Read it before commercial use.

### Summary

Qwen3-TTS is three jobs behind three checkpoint names: preset speakers, a written voice design, or a short clone. Install `qwen-tts` and load the matching id. Read that id's model card before you ship it.

## 4. Next actions

1. Install `qwen-tts` in a clean environment.
2. Generate one English line with `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice`, speaker `Ryan`.
3. Generate the same line with the VoiceDesign checkpoint and one English `instruct`. Listen for a new voice rather than a mood on Ryan.
4. Open the model card for the id you used and read the license before commercial use. Leave Base unloaded unless you have rights to the reference voice.

## 5. Occam's razor

The checkpoint name is the job: preset speaker, written design, or short clone. Install `qwen-tts` and read that checkpoint's license.
