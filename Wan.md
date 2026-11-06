# Wan

## 1. Conclusion

Wan is Alibaba's video model line. Wan 2.2 is the generation public notes in October 2026 still described as downloadable under Apache 2.0. The same notes said Wan 2.5 and later were API-only at that time. Wan 2.2's widely discussed clips are silent and short, on the order of five seconds at up to 720p. A model that generates sound with the picture is [[LTX]], under a different license.

## 2. Claims

1. "Wan" is a line, not one file. The version number decides whether you can download it.
2. Apache 2.0, where it applies, is why people fine-tune and share LoRAs. An API-only later version does not inherit that freedom by name.
3. The open 2.2 clips discussed in 2026 do not include a soundtrack. Sound is a separate problem.
4. Memory depends on the size you pick. A 5B variant is the one those notes suggest for a smaller GPU. The 14B-class model is not.

## 3. Body

Checked on 6 November 2026. The version split comes from an October 2026 download guide, [modeltrends.ai](https://modeltrends.ai/ai-model-guides/best-open-source-ai-video-models), and from the November 2026 open-model notes at [AI LIVE](https://theailiveshow.com/leaderboard/open-models/). The category page is [[Video-Models]]. The closed product people compare it with is [[Kling]].

Think of a camera that exposes about five seconds of silent film. The model builds that short span in a compressed space and decodes frames. Nothing in that pass writes a waveform, so the clip is quiet unless you add sound later. A newer Wan that exists only as an API is a different camera kept in Alibaba's building. The name on the door is similar. The contract is not.

The October guide's practical split, which you should recheck against the model card:

| Checkpoint they discuss | What they say |
| --- | --- |
| Wan 2.2 A14B | Apache 2.0, no audio, about 720p and 5 seconds. They suggest 24 GB in FP8, less with a quantized build and offload |
| Wan 2.2 TI2V 5B | Apache 2.0, no audio, the size they suggest when the GPU is 8–16 GB |

AI LIVE's November note repeats that Wan 2.2 is the newest open Wan, that 2.5 through 3.0 were API-only, and that the Apache license has no revenue cap. It also says community LoRAs are why people still run 2.2 after the closed models pulled ahead on blind tests. Rank numbers on those pages will move. The license will not move unless Alibaba changes the card.

Follow the official Wan 2.2 repository or model card for the install you run today. This page does not invent a command line. When the card says a version is API-only, do not hunt a repackaged weight and assume it is the same license.

Apache 2.0 lets you use the covered weights commercially if you keep the license notice. It does not let you paste a living person's face into the prompt and pretend the output is licensed footage of them. You still need rights to the reference image.

### Summary

Download Wan 2.2 when you need an Apache video checkpoint. Expect a short silent clip unless the card you opened says otherwise. Treat Wan 2.5 and later as API products unless their own card offers weights. For generated sound, read [[LTX]].

## 4. Next actions

1. Open the current Wan 2.2 model card and confirm it still says Apache 2.0 and which sizes are files rather than API ids.
2. On a GPU that meets that card, generate one five-second silent clip from a single-action prompt.
3. If you need sound in the same pass, stop and read the [[LTX]] license instead of assuming a later Wan weight exists.
4. Keep the Apache notice with any product that ships output from the 2.2 weights.

## 5. Occam's razor

Wan 2.2 is the downloadable Apache video model in this line, and the clips discussed with it are short and silent. Later Wan versions were API-only in the October 2026 notes. Check the card before you assume that is still true.
