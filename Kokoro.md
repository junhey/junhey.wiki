# Kokoro

## 1. Conclusion

Kokoro is an 82-million-parameter text-to-speech model with Apache-licensed weights. You pick a named voice, such as `af_heart`, and it speaks the text in that voice. It does not clone a recording you supply. The official sample runs through the `kokoro` package, needs `espeak-ng`, and writes 24 kHz audio. Version 1.0, published 27 January 2025, is the release the model card still points at.

## 2. Claims

1. Kokoro speaks with a fixed voice from a list. A reference clip is not an input.
2. The published weights are Apache 2.0, which is a different deal from a research-only speech model.
3. The quality comes from a small StyleTTS-style decoder, not from a giant language model.
4. The training set was a few hundred hours. The card says it was permissive or non-copyrighted audio, including some synthetic speech.

## 3. Body

Checked on 6 November 2026 against the [Kokoro-82M model card](https://huggingface.co/hexgrad/Kokoro-82M). A research-only bilingual model on this wiki is [[Breeze-TTS-2]]. A model that does take a written voice design is [[Qwen3-TTS]].

Think of a shelf of named actors. You hand one of them a script. You do not hand them a recording and ask them to become that person. The package turns text into phonemes, then the 82M decoder turns phonemes into a waveform. Change `voice=` and you change the actor. The file is a waveform at 24 kHz in the official sample.

The card's basic cell is:

```bash
pip install -q "kokoro>=0.9.2" soundfile
```

`espeak-ng` has to be installed as well. The sample then does:

```python
import soundfile as sf
from kokoro import KPipeline
pipeline = KPipeline(lang_code="a")
generator = pipeline("Hello from Kokoro.", voice="af_heart")
for i, (gs, ps, audio) in enumerate(generator):
    sf.write(f"{i}.wav", audio, 24000)
```

`lang_code='a'` is American English in that card. Other language codes and the voice list are in the card's `VOICES.md`. Misaki, linked from the card, does the grapheme-to-phoneme step.

The card's hardware story is the opposite of a 7B speech model: 82M parameters, trained for about 1000 A100-hours, at a reported cost of about $1000. An April 2025 note on the card said hosted Kokoro was then under $1 per million characters. That is a market snapshot, not a price you should budget from today.

The same card warns that domains with "kokoro" in the name are not the author's. Use the Hugging Face card and the GitHub repository at `hexgrad/kokoro`.

Apache 2.0 on the weights means you may use them in a product, including commercially, if you keep the license notices. It does not make you the owner of a celebrity voice. Kokoro's voices are the named ones in `VOICES.md`, not a clone of an arbitrary person.

### Summary

Kokoro is a small Apache text-to-speech model. You choose a packaged voice, install `kokoro` and `espeak-ng`, and write 24 kHz audio. It does not clone a reference recording.

## 4. Next actions

1. Open the [model card](https://huggingface.co/hexgrad/Kokoro-82M) and read the Apache 2.0 header.
2. Install `espeak-ng` and `kokoro`, then synthesize one English sentence with `voice='af_heart'`.
3. Read `VOICES.md` and try a second voice on the same sentence. Keep the voice only if you are using that packaged speaker, not a person's recording.
4. Ignore download sites that put "kokoro" in the domain. Stay on the Hugging Face card or `hexgrad/kokoro`.

## 5. Occam's razor

Kokoro speaks in a named voice from its list. The weights are Apache 2.0. It does not clone a recording you bring.
