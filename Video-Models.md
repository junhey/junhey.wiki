# Video models

## 1. Conclusion

In 2026, a video model turns a sentence or a still image into a clip of a few seconds up to a few tens of seconds. Many of them also generate sound in the same pass. The names are numerous. Choose by four questions first: can you download the weights, does the license allow your use, does the clip include sound, and can your machine run it. Closed models usually run in the vendor's app or API and are billed per use or per second. Only downloadable weights run on your own GPU. The word "open source" is often looser than the license. Leaderboards move every month. The four questions stay put.

## 2. Claims

1. These models generate a short shot, not a finished film.
2. A closed API and downloadable weights are two different paths. Many famous names cannot be downloaded at all.
3. Generating picture and sound together was a common 2026 feature. Not every downloadable model has sound.
4. Read the license and the memory requirement before the leaderboard. A region clause or a revenue cap decides whether you may use a model more often than a few ranks do.

## 3. Body

Checked on 6 November 2026. The product generations below come from public comparisons available that day, not from a rerun in this wiki. Ranks and prices belong to the original boards. This article does not copy a table that will go stale.

- [State of Generative AI Video Models 2026](https://www.ngram.com/blog/state-of-generative-ai-video-models-2026), whose table is a blind-test slice dated 1 September 2026
- [Best open-source AI video models in 2026](https://modeltrends.ai/ai-model-guides/best-open-source-ai-video-models), an October 2026 account of what you can actually download
- [Text-to-Video Models 2026](https://kenerateai.com/blogs/best-text-to-video-models-2026), a November 2026 survey of products and pricing

Think of exposing a very short strip of film. Neighboring frames have to look like one continuous motion, or the picture flickers and the person changes face. The model builds that short span of space and time in a compressed representation, then decodes it to pixels. It has seen a large amount of video, so what it learned is "the next moment looks like real motion", not how to write a script. When sound is generated in the same pass, mouth shapes and room tone are more likely to share one timeline. Sound added afterward has to be aligned in a second pass. The analogy stops there. The output is a video file, not film stock.

### Why a short shot stays short

In the November 2026 survey, a single generation from public products ran from a few seconds to about 30 seconds. A few seconds is enough to show one action. Joining many shots into a story is a separate problem: the same person, the same clothes, and the same room have to survive a cut. Hands, on-screen text, physical cause and effect, and a long plot are still common failure points. How badly they fail depends on the model. Pasting a screenplay in does not oblige the model to shoot that film.

### Two paths

Closed models run in the vendor's own app or API. Names that kept showing up in public discussion through 2026 include OpenAI's Sora 2, Google's Veo 3.1, Kuaishou's Kling 3.0, ByteDance's Seedance, and products in the Runway and Luma line. Separate notes here cover [[Sora]], [[Veo]], [[Kling]], [[Wan]], and [[LTX]]. They are often the steadier picture, and you pay for use. Without the weights you cannot reproduce that generation on your own machine, and you cannot fine-tune it yourself.

Only downloadable weights go on your own GPU. Comparisons circulating in October 2026 kept returning to these:

| Model | What the public notes were worth remembering |
| --- | --- |
| Alibaba Wan 2.2 | Weights you can download, Apache 2.0. The same notes said several later Wan versions, from 2.5 on, were API-only at the time |
| Lightricks LTX-2.x | Downloadable, can generate sound with the picture, and can go to high resolution. Read the community license and any revenue terms before commercial use |
| Tencent HunyuanVideo | A smaller downloadable model, useful as a check of whether your own GPU can run anything. The license is Tencent's own terms |
| MiniMax open-weight video models | Often near the front of blind tests among downloadable models. A November 2026 note said the community license excluded the United States, the European Union, the United Kingdom, and South Korea. Read the license text |

Split the word "open". Some releases publish weights only. Some publish code and weights. Some add a revenue cap, a list of excluded regions, or a non-commercial term. Apache 2.0 is not the same thing as a free demo. Open that model's own LICENSE. Do not forward a reviewer's sentence that says "fine for commercial use".

Memory figures live on each model's own card. There is no number that fits all of them. The downloadable-model roundup above put the practical range like this: a smaller quantized model is the one that might fit an 8–16 GB consumer GPU, and a large model that also generates sound often wants 24 GB or more. Use the current model card.

Speech synthesis is a different job. See [[Breeze-TTS-2]]. Running a language model locally is [[Ollama]]. Video models are not something you download through Ollama.

### How to judge a sample

Write four lines about any sample: whether the weights can be downloaded, what the license allows, whether the sound was generated with the picture or added later, and the minimum memory the publisher states. A sample is useful once those four lines are full. A leaderboard can say who was preferred in a blind test that month. It does not replace the four lines.

### Summary

A video model makes a short shot, and many of them now make the sound in the same pass. Closed models are an API. Downloadable weights are what you run yourself. As of November 2026, read the license and the memory requirement first. Leaderboards move. Download, permission, sound, and whether the machine can run it are the stabler questions.

## 4. Next actions

1. Pick one public sample from a closed product and write down the action it actually shows, not the advertising title.
2. Pick one downloadable model, open its LICENSE, and write in your own words whether commercial use is allowed and whether a region or a revenue cap applies.
3. If you have an NVIDIA GPU of about 24 GB or more, follow that model's own inference instructions and produce one clip of a few seconds. Without that GPU, practice the four-line judgment on samples. Do not buy hardware for a name.
4. When you need pictures later, split the job into one short shot per sentence. Keep the person and the room consistent across shots by some other means. Do not leave that to a single generation.

## 5. Occam's razor

A video model turns a sentence or a picture into a short clip. Ask whether you can download the weights, whether the license allows your use, whether there is sound, and whether your machine can run it. Leaderboards move. Those four questions are the stabler ones.
