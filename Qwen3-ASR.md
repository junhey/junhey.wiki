# Qwen3-ASR

## 1. Conclusion

Qwen3-ASR is Alibaba's 2026 speech recognizer. The 0.6B and 1.7B models identify the language and transcribe it. The publisher says they cover 30 languages and 22 Chinese dialects, and that they can transcribe speech, singing, and songs with background music. A separate 0.6B aligner can add timestamps. You run it by installing `qwen-asr` and loading a checkpoint onto a CUDA device. Confirm the license on the model card before commercial use.

## 2. Claims

1. This model writes text from audio. It is not a voice that speaks back.
2. The aligner is a second model. Timestamps appear only when you load it.
3. The official quick path is the `qwen-asr` package, with weights pulled by name.
4. Language can be left automatic or forced. Forcing the wrong language changes the transcript.

## 3. Body

Checked on 6 November 2026 against the [Qwen3-ASR README](https://github.com/QwenLM/Qwen3-ASR). The older general recognizer on this wiki is [[Whisper]].

Think of two clerks. The first clerk hears the clip and writes the words. The second clerk, the aligner, walks the words back onto the timeline. If you never hire the second clerk, you still get the words and no timestamps. The first clerk can also be told "this is English" instead of guessing. A wrong instruction changes the words on the page.

The README's smallest install is:

```bash
pip install -U qwen-asr
```

The transformers example loads `Qwen/Qwen3-ASR-1.7B` in bfloat16 on `cuda:0` and calls `transcribe`. `language=None` lets the model choose. Set `language="English"` when you already know. The same call accepts a local path, a URL, or a batch of clips.

Timestamps require the second model:

```python
forced_aligner="Qwen/Qwen3-ForcedAligner-0.6B"
```

and `return_time_stamps=True`. The README says that aligner covers 11 languages and clips up to about five minutes. It is not the recognizer.

The publisher's own claims, which this page does not remeasure: the 1.7B model is competitive with strong commercial APIs on their tests, and the 0.6B model trades some of that accuracy for throughput. FlashAttention 2 is optional and only applies in float16 or bfloat16 on supported GPUs.

Weights download on first load. To fetch them ahead of time, the README shows `huggingface-cli download Qwen/Qwen3-ASR-1.7B`. Read the license field on that model card before you ship a product. A September 2026 third-party index listed the family as Apache-2.0. The card you download is the one that counts if they differ.

### Summary

Qwen3-ASR transcribes speech, including singing in the publisher's description. Install `qwen-asr`, then load the 0.6B or 1.7B checkpoint. Add the forced aligner only when you need timestamps. Check the model card's license before commercial use.

## 4. Next actions

1. Create a clean Python environment and run `pip install -U qwen-asr`.
2. Transcribe one clip you may use, with `language=None`, and read the printed language and text.
3. Run it again with the language forced, and keep the transcript that matches what you hear.
4. Open the Hugging Face card for `Qwen/Qwen3-ASR-1.7B` and read the license before you put it in a product.

## 5. Occam's razor

Qwen3-ASR turns a clip into text and can name the language. Timestamps come from a second model. Read the model card before commercial use.
