# Whisper

## 1. Conclusion

Whisper is OpenAI's open speech-recognition model. Give it an audio file and it returns text. The `turbo` checkpoint is the one the official README uses for transcription. It is not trained to translate. Translation into English needs a multilingual checkpoint such as `medium` or `large`. Code and weights are MIT. You also need `ffmpeg` on the machine.

## 2. Claims

1. Whisper recognizes speech. Translation into English is a separate task, and `turbo` does not do it.
2. Model size is the speed and memory tradeoff. The README's table is the source for those figures.
3. The command-line tool reads files only after `ffmpeg` is installed.
4. MIT covers the code and the weights published in the official repository. A transcript of someone else's private recording is still their speech.

## 3. Body

Checked on 6 November 2026 against the [official README](https://github.com/openai/whisper/blob/main/README.md). A newer recognizer on this wiki is [[Qwen3-ASR]].

Think of a court reporter who was trained on many accents and also learned a few extra jobs: name the language, and, on the multilingual models, rewrite the speech in English. The audio is cut into 30-second windows. Each window becomes a sequence of tokens. The special tokens at the start tell the decoder which job this is. Change the task token and you change the job. The file you get is text, not a new recording.

Install the package and `ffmpeg`. On macOS with Homebrew the README's `ffmpeg` line is `brew install ffmpeg`. Then:

```bash
pip install -U openai-whisper
whisper audio.mp3 --model turbo
```

The README's size table, measured as English transcription speed on an A100 relative to `large`:

| Size | Parameters | VRAM in the README | Relative speed |
| --- | --- | --- | --- |
| tiny | 39M | ~1 GB | ~10x |
| base | 74M | ~1 GB | ~7x |
| small | 244M | ~2 GB | ~4x |
| medium | 769M | ~5 GB | ~2x |
| large | 1550M | ~10 GB | 1x |
| turbo | 809M | ~6 GB | ~8x |

`turbo` is an optimized `large-v3`. The README says the accuracy drop is small and the speed gain is large, and that real speed still depends on language, speaking rate, and hardware. English-only names such as `tiny.en` and `base.en` are for English audio. They are not the translation models.

To translate non-English speech into English:

```bash
whisper japanese.wav --model medium --language Japanese --task translate
```

The README warns that `turbo` still returns the original language if you pass `--task translate`.

In Python the same default path is:

```python
import whisper
model = whisper.load_model("turbo")
result = model.transcribe("audio.mp3")
print(result["text"])
```

The license file in the repository is MIT. That is permission to use the recognizer. It is not permission to record a person who has not agreed, or to publish their words.

### Summary

Whisper turns speech into text. Use `turbo` to transcribe. Use `medium` or `large` to translate into English. The published code and weights are MIT, and `ffmpeg` has to be installed first.

## 4. Next actions

1. Install `ffmpeg` and `pip install -U openai-whisper`.
2. Transcribe one file you are allowed to use: `whisper audio.mp3 --model turbo`.
3. If the speech is not English and you want English text, rerun with `--model medium --task translate`.
4. Read the MIT license in the repository before you ship the transcript feature in a product.

## 5. Occam's razor

Whisper writes down what it hears. `turbo` transcribes. Translation into English needs `medium` or `large`. The published weights are MIT.
