# LTX

## 1. Conclusion

LTX-2 is Lightricks' open audio-video model. One generation can carry picture and sound together. The inference code in the official repository is Apache 2.0. The weights are not. LTX-2.5, the version the repository's quick start recommends, uses the LTX-2.x Community License. Read that license for the revenue line and the other conditions before you ship commercial work. Public notes in November 2026 describe high resolution, clips on the order of 20 seconds, and a GPU in the mid-20 GB range for a practical local run.

## 2. Claims

1. LTX-2 is one model for frames and audio, not a silent video model plus a separate dubber.
2. Apache on the repository does not Apache-license the weights.
3. LTX-2.5 is the checkpoint the official quick start tells you to download. Older 2.3 weights are a different license file.
4. The community license is conditional. "Open weights" here is not "use it in any product at any scale."

## 3. Body

Checked on 6 November 2026 against the [LTX-2 repository](https://github.com/Lightricks/LTX-2) and the November 2026 notes at [AI LIVE](https://theailiveshow.com/leaderboard/open-models/). A silent Apache alternative is [[Wan]]. The buying questions for the whole category are on [[Video-Models]].

Think of a camera that also runs a recorder on the same clock. The shot and the sound are planned together, so a door slam is more likely to land on the frame where the door moves. The model still produces one short shot, not a scene that cuts between rooms. Change the prompt and you expose a new shot. The file is a video with an audio track, which is the difference from Wan 2.2.

The repository says to clone `https://github.com/Lightricks/LTX-2.git` and download the LTX-2.5 pieces with the Hugging Face CLI into `models/ltx-2.5`. The quick start it shows pulls a distilled transformer, a text encoder, a video VAE, an audio VAE, and a spatial upscaler, from `Lightricks/LTX-2.5`. It also says the code is Apache 2.0 and that the models sit under their own licenses: LTX-2.5 under the LTX-2.x Community License, LTX-2.3 under the LTX-2 Community License.

AI LIVE's November description, which is a secondary source, says LTX-2.5 can go to 4K and about 20 seconds, generates synchronized audio, and is free for commercial use under $10 million in annual revenue. Confirm the dollar line in the license PDF shipped with the weights. Do not rely on the roundup if the PDF disagrees. The same note says picture quality trails the closed leaders on blind tests. That rank will move. The split between code license and weight license will not.

Local memory in the October download guide was roughly 24–32 GB depending on quantization. Use the repository's current hardware note when you pick a GPU. There is no claim here that a laptop GPU is enough.

You need rights to any image you condition on. The community license does not make a person's face yours to animate.

### Summary

LTX-2 generates a short clip and its sound together. Clone the official repository and download LTX-2.5 if you want the quick start. The code is Apache 2.0. The weights use the LTX community license, including its revenue condition. Read that file before commercial use.

## 4. Next actions

1. Open [Lightricks/LTX-2](https://github.com/Lightricks/LTX-2) and read the paragraph that separates the Apache code from the model license.
2. Read the LTX-2.x Community License and write down the revenue threshold in your own words.
3. If the license fits and the GPU matches the README, download the LTX-2.5 files the quick start names and generate one shot with sound.
4. If you need Apache weights with no revenue cap, use [[Wan]] and add sound yourself.

## 5. Occam's razor

LTX-2 makes a short clip and the sound in one pass. The code is Apache 2.0. The weights are under a community license you have to read, especially the revenue line.
