# Veo

## 1. Conclusion

Veo is Google DeepMind's closed video model. Public 2026 notes describe Veo 3.1 as generating picture and sound in one pass, and as being called through the Gemini API or Vertex AI rather than a weight file. A January 2026 product note in those write-ups says the top tier can emit 4K from the model, not only by upscaling a small frame. Length, price, and the exact tier names belong to Google's current page.

## 2. Claims

1. Veo is a short-shot video model with native audio in the 2026 descriptions. It is not an editor for an existing timeline.
2. You reach it through Google's API stack. There is no public checkpoint to clone.
3. Tier names such as Lite and Fast are cost switches on the same vendor. They are not different licenses.
4. A downloadable audio-video model, [[LTX]], is the path when the file has to live on your machine.

## 3. Body

Checked on 6 November 2026. Start from Google's own Veo documentation in the Gemini and Vertex docs rather than from a repost. The 2026 feature summary used here is the same [Forasoft survey](https://www.forasoft.com/learn/ai-for-video-engineering/articles-ai/runway-ai-sora-veo-kling-pika-luma-hailuo-comparison-2026) cited on [[Sora]]. The category map is [[Video-Models]].

Think of a render farm that already sits inside a Google project. You send a prompt, or a prompt plus a starting image, and the farm returns a short clip whose sound was planned with the frames. You never receive the farm. Switching from the full tier to a faster, cheaper tier changes cost and often fidelity. It does not move the model onto your disk.

The survey says Veo 3.1 ships native audio, offers a cheap Lite tier, a faster mid tier, and a full-quality tier, and that a January 2026 update added real 4K. Those are that article's statements. Confirm them in the Gemini or Vertex model list before you quote them in a budget.

There is no local command in this article. The official request shape is whatever the current Gemini video API documents: model id, prompt, duration, and aspect ratio. Copy the sample from Google's page on the day you integrate. A sample from a spring blog will drift.

Failure modes match the rest of the category. One generation is one shot. Identity across cuts, readable text, and physics are still where you inspect the result. Veo's terms of service, plus the Google Cloud terms if you use Vertex, decide whether the clip may be used commercially. Read the section for the API you actually call.

### Summary

Veo 3.1, in 2026 public notes, is Google's closed video model with native sound, called through Gemini or Vertex. You do not download weights. Use Google's current API page for parameters and for the usage terms.

## 4. Next actions

1. Open the current Gemini or Vertex page for Veo and copy the model id it lists today.
2. Generate one short clip from a single-action prompt and check whether the sound belongs to that picture.
3. Read the usage terms for that API before the file goes into a product.
4. If the workflow cannot call Google, use [[LTX]] or [[Wan]] instead of waiting on an API key.

## 5. Occam's razor

Veo is Google's closed video model, with sound in the 2026 notes, reached through Gemini or Vertex. The current API page is the spec. The weights are not yours to run.
