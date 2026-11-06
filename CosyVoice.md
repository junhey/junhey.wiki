# CosyVoice

## 1. Conclusion

CosyVoice is Alibaba's zero-shot text-to-speech line. The current open checkpoint in the official README is Fun-CosyVoice 3.0, a 0.5B model aimed at cloning a voice from real-world audio and then speaking new text. The publisher says it covers nine languages plus many Chinese dialects, can follow instructions for emotion and speed, and can stream with latency they state as low as 150 ms. You clone the GitHub repository, download the checkpoint, and run their example. Confirm the license on the model card before commercial use.

## 2. Claims

1. CosyVoice is for speaking new words in a voice it has heard, not for a fixed catalog of actors.
2. Fun-CosyVoice3-0.5B-2512 is the checkpoint the README tells you to prefer.
3. Streaming is part of the design. The 150 ms figure is the publisher's claim, not a measurement from this page.
4. Install from the repository. The example script is the supported first run.

## 3. Body

Checked on 6 November 2026 against the [CosyVoice README](https://github.com/FunAudioLLM/CosyVoice). A preset-speaker model is [[Kokoro]]. Qwen's clone checkpoint is [[Qwen3-TTS]].

Think of a mimic who hears a short, messy take, including a dialect or a noisy room, and then reads a new sentence as that speaker. The LLM inside predicts speech tokens. A vocoder turns tokens into sound. If the reference take changes, the tokens change. An instruction such as emotion or speed is an extra control on those tokens, which the README lists separately from the reference clip.

The README's clone is recursive because of submodules:

```bash
git clone --recursive https://github.com/FunAudioLLM/CosyVoice.git
cd CosyVoice
```

It asks for Python 3.10 and `pip install -r requirements.txt`. The overseas download it shows is:

```python
from huggingface_hub import snapshot_download
snapshot_download(
    "FunAudioLLM/Fun-CosyVoice3-0.5B-2512",
    local_dir="pretrained_models/Fun-CosyVoice3-0.5B",
)
```

Then `python example.py`. The web UI line in the README is `python3 webui.py --port 50000 --model_dir ...`, with the model directory changed to the checkpoint you actually downloaded. Older 300M folders are still documented. The README says to prefer the 3.0 0.5B weights.

Their table compares character error rate and speaker similarity with other open speech models. Those numbers are the paper's test sets. They are not a promise about your microphone. The bi-streaming latency "as low as 150 ms" is also their statement.

A license index dated 21 September 2026 listed `FunAudioLLM/Fun-CosyVoice3-0.5B-2512` as Apache-2.0. Open that model card and read it. Cloning still requires the right to use the reference speaker. The repository's disclaimer says the examples are for demonstrating the method.

### Summary

CosyVoice 3 is a 0.5B zero-shot voice cloner with instruction and streaming in the official design. Clone the repository, download `Fun-CosyVoice3-0.5B-2512`, and run `example.py`. Read the model card, and use only reference audio you have rights to.

## 4. Next actions

1. Open the [model card](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512) and read the license.
2. Clone the repository with `--recursive` and install `requirements.txt` in a Python 3.10 environment.
3. Download the 3.0 0.5B checkpoint and run `python example.py` on a voice you are allowed to use.
4. Listen once with an emotion or speed instruction and once without it, on the same text, before you trust the control.

## 5. Occam's razor

CosyVoice speaks new text in a voice it just heard. Use the 0.5B Fun-CosyVoice 3 checkpoint from the official repository, and read that checkpoint's license.
