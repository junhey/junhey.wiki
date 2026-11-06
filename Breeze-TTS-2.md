# Breeze TTS 2

## 1. Conclusion

Breeze TTS 2 is a set of downloadable text-to-speech weights: text goes in, speech comes out. The same weights speak English and Chinese. Add a sentence that describes the voice and it designs one. Add a reference recording plus a transcript that matches it, and it imitates that recording, or imitates it while you change the delivery. The inference code is Apache 2.0. The weights, and the audio you generate on your own machine, are limited by the publisher to research and non-commercial use. The environment they document is Linux with an NVIDIA GPU.

## 2. Claims

1. It turns text into speech. It does not chat, and it does not grant the right to clone anyone.
2. The mode depends on two inputs: whether you provide reference audio, and whether you provide a written instruction.
3. The documented setup is Linux and an NVIDIA GPU. The fast path uses CUDA. Size the GPU from the publisher's memory figures.
4. The code license and the weight license are different. Apache on the code does not make self-hosted audio commercial.

## 3. Body

Checked on 6 November 2026. The mechanism, commands, and memory figures come from the materials readable that day: the [inference repository](https://github.com/breezeblue-ai/breeze-tts), the [weight page](https://huggingface.co/BreezeBlue/Breeze-TTS-2), and the [project page](https://breezeblue.ai/breeze-tts-2).

Related downloadable speech models on this wiki are [[Kokoro]], [[Qwen3-TTS]], and [[CosyVoice]].

Think of one session in a studio. The text is the score. The voice description is the conductor's gesture. The reference clip is a take whose words must match the transcript. The model predicts a string of audio codes, and the bundled audio decoder turns those codes into a waveform. Change the gesture or the take, and the codes change, so the sound changes. The analogy only splits the inputs. The file you write is a waveform, not a score.

### Four inputs

| What you provide | Mode | Result |
| --- | --- | --- |
| Text only | Plain reading | Speaks the sentence in the default way |
| Text plus a voice description | Voice Design | No reference audio. The description sets the voice |
| Reference audio plus its transcript | Voice Clone | Stays close to the reference timbre, rhythm, and emotion |
| Reference audio, transcript, and a delivery instruction | Voice Direction | Keeps the reference voice and changes tone, pace, or emotion |

Reference audio and transcript must be provided together, and the transcript must cover what is spoken, including repeated phrases. An `--instruction` with no reference audio selects Voice Design. Adding an instruction on top of a clone selects Voice Direction. The publisher suggests `--cfg-scale 4` when you want the instruction followed more strongly. A plain clone can stay at the default `1`.

Match the language of the description to the language of the sentence. In English text, events go in parentheses: `(laugh)`, `(sigh)`, `(cough)`, `(clears throat)`. In Chinese text, events go in square brackets: `[笑]`, `[叹气]`, `[咳嗽]`, `[清嗓子]`. Keep the reference clean. Background voices and noise are learned along with the voice.

### Generate one sentence

The documented requirements are Linux, Python 3.10 or newer, and an NVIDIA GPU. The weight directory has to be complete, including `audio_tokenizer`. Without that directory the codes cannot be turned back into sound.

```bash
git clone https://github.com/breezeblue-ai/breeze-tts.git
cd breeze-tts
python -m pip install -r requirements.txt
```

On the day this was checked, the dependency file pinned `torch==2.9.1` and `transformers==4.57.3`. Download the weights with:

```bash
python - << 'PY'
from huggingface_hub import snapshot_download
snapshot_download("BreezeBlue/Breeze-TTS-2", local_dir="../Breeze-TTS-2")
PY
```

`BreezeBlue/breeze-tts-2` redirects to `BreezeBlue/Breeze-TTS-2`. Run Voice Design from inside the `breeze-tts` directory, because `infer.py` imports the project's own modules:

```bash
python infer.py ../Breeze-TTS-2 \
  --text "Welcome aboard. Your journey begins now." \
  --instruction "A warm, thoughtful young woman with a clear voice and a calm, reflective delivery." \
  --cfg-scale 4 \
  --output outputs/voice_design_en.wav
```

A clone replaces the description with a reference pair:

```bash
python infer.py ../Breeze-TTS-2 \
  --ref-audio reference.wav \
  --ref-text "Write every word spoken in the reference audio, including repeats." \
  --text "Hello. It is good to hear your voice again." \
  --output outputs/voice_clone.wav
```

To imitate and also change the delivery, keep `--ref-audio` and `--ref-text`, then add `--instruction` and `--cfg-scale 4`.

The publisher's memory figures: eager inference is about 7.7 GiB, and they suggest a 12 GB GPU. `--fast-all` is about 14.4 GiB, and they suggest 24 GB. `--fast-all` and the individual `--fast-*` flags use CUDA graphs. Leave them off when there is no NVIDIA GPU. On an NVIDIA H100, after the fast path is warmed up, they report time to first audio under 40 milliseconds and a real-time factor of about 0.32, meaning generation is faster than playback. Those are H100 figures, not the speed of every machine.

The same runtime can serve one request at a time:

```bash
python -m breeze_infer.api ../Breeze-TTS-2 --host 127.0.0.1 --port 7860
```

`POST /v1/audio/speech` streams mono, 24 kHz, signed 16-bit little-endian PCM. A busy server returns 409. The batch route is `POST /v1/audio/speech/batch`. The repository README is the source for those details. The port can change.

The Docker build in the repository targets a CUDA environment. The weights are mounted, not copied into the image. A100 and H100 use different compile targets. Follow `docker/README.md` in the repository.

### License

The inference code is [Apache 2.0](https://github.com/breezeblue-ai/breeze-tts/blob/main/LICENSE). Weights, derivative models, and self-hosted output are under the [BreezeBlue Research and Non-Commercial License](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE). The publisher says a paid subscription covers output from their hosted platform and does not turn the self-hosted model into a commercial license. You also need the right to use the voice in the reference audio. Unlicensed imitation, impersonation, and fraud are outside the allowed use.

### Summary

Breeze TTS 2 turns text into English or Chinese speech. A description designs the voice. A matched reference clip imitates one. The code is Apache 2.0. The weights and self-hosted audio are research and non-commercial under the publisher's license. The documented machine is Linux with an NVIDIA GPU.

## 4. Next actions

1. Open the [weight license](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE) and check that your use is research or non-commercial.
2. On an NVIDIA GPU, clone the repository, install the dependencies, download the weights, and write one Voice Design WAV as in the section above.
3. Keep the text fixed and change only the `--instruction`, three times. Listen for whether the voice follows the description.
4. For commercial use, read the hosted terms at [breezeblue.ai](https://breezeblue.ai/). Treat self-hosted output as outside that grant.

## 5. Occam's razor

Text goes in and speech comes out. A description changes the voice. A matched reference clip is what you imitate. The code is open. The weights and self-hosted audio are research and non-commercial under the publisher's license. The documented machine is Linux with an NVIDIA GPU.
