# Kling

## 1. Conclusion

Kling is Kuaishou's closed video model. By 2026 the public version discussed in product surveys was 3.0, with short clips, high resolution, and native audio including dialogue. You use Kuaishou's app or API. The weights are not a public download. Length, price, and language support are whatever Kling's current product page says.

## 2. Claims

1. Kling generates a short clip. Multi-shot storytelling is still several generations plus a way to keep the same person.
2. It is a vendor product. Fine-tuning the frontier model on your own footage is not part of the public weight release, because there is no public weight release.
3. Native speech and lip sync, where the product offers them, are properties of that generation, not a separate dubbing pass you control.
4. An Apache video model you can actually store is [[Wan]].

## 3. Body

Checked on 6 November 2026. Use Kling's own site or developer docs for the live spec. The 2026 snapshot cited here is the [Forasoft survey](https://www.forasoft.com/learn/ai-for-video-engineering/articles-ai/runway-ai-sora-veo-kling-pika-luma-hailuo-comparison-2026). OpenAI's counterpart is [[Sora]]. The buying questions are on [[Video-Models]].

Think of commissioning a short take from a studio that also records the dialogue on the same day. You describe who speaks and what the camera does. The take comes back with mouth movement already aimed at that audio. You cannot carry the studio home. A second take of the same character is a new commission, and the face may drift unless the product gives you a reference image or a character lock.

The survey says Kling 3.0 reached clips up to about 15 seconds, 4K output, and multi-language audio with lip sync, and it repeats Kuaishou's own usage figures. Those figures are marketing until you see them on Kling's site. Do not put them in a contract.

There is no clone command. If you integrate the API, copy the request from Kuaishou's current developer page: prompt, duration, mode, and any image reference they support. A community wrapper's field names are not the spec.

Inspect hands, on-screen writing, and the face after a cut. Closed does not mean those failures are gone. The license for the file is Kling's terms for the account that created it. Read the commercial-use section before the clip is an advertisement. [[Wan]] 2.2 is the Apache file you can run when the terms or the network are the wrong shape.

### Summary

Kling is Kuaishou's closed short-video model, with native audio in the 2026 product descriptions. You generate through their product, not from a checkpoint. Confirm the spec and the commercial terms on Kling's own page.

## 4. Next actions

1. Open Kling's current product or developer page and write down the maximum duration and whether sound is included.
2. Generate one clip with a single speaker and a single action. Check the mouth against the words.
3. Read the commercial terms before you publish the file.
4. When you need an offline Apache model instead, follow [[Wan]].

## 5. Occam's razor

Kling makes short clips inside Kuaishou's product, with sound in the 2026 notes. You do not download the weights. Their current page is the spec.
