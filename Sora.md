# Sora

## 1. Conclusion

Sora is OpenAI's closed video model. You describe a shot, or start from an image, and the product returns a short clip. Public descriptions in 2026 say Sora 2 generates sound in the same pass, including dialogue and ambience. You do not download the weights. Access is through OpenAI's product, and the current length, resolution, and price are whatever that product page says today.

## 2. Claims

1. Sora generates a short shot with pixels and, in the 2026 product notes, sound. It does not shoot a feature film from a screenplay.
2. The weights are not a public checkpoint. You cannot reproduce a clip on your own GPU.
3. Clip length and resolution are product settings. Secondary write-ups disagree with the live product as soon as OpenAI changes them.
4. A downloaded open model on this wiki, [[Wan]] or [[LTX]], is a different contract: you hold the file, and you accept that file's license.

## 3. Body

Checked on 6 November 2026. The product name lives at [openai.com/sora](https://openai.com/sora). The landscape note used for the 2026 feature list is [Forasoft's integration survey](https://www.forasoft.com/learn/ai-for-video-engineering/articles-ai/runway-ai-sora-veo-kling-pika-luma-hailuo-comparison-2026). The map of the whole category is [[Video-Models]]. Google's counterpart is [[Veo]].

Think of ordering a single shot from a studio that will not rent you the camera. You write the action and the sound you want. They send back a few seconds of picture, and in the Sora 2 descriptions, the sound is already on the timeline. You cannot open the camera and run it at home. If you change the prompt, you order a new shot. You do not edit the latent of the previous one unless the product itself offers that control.

That survey, which this page does not remeasure, describes two tiers: a standard Sora 2 at up to 720p with 4, 8, or 12 second options, and a Pro tier at 1080p with longer options. Treat those numbers as that article's snapshot. OpenAI's page overrides them.

There is no local install in this article because the weights are not published. If an API exists for your account, its own reference is the parameter list. Do not freeze a blog's JSON sample into a client and assume the fields still work.

The output is still a short shot. Hands, on-screen text, and a person who must survive a second shot are the usual places these models fail. The survey and the [[Video-Models]] page both say to split a story into shots. Sora does not remove that limit by being closed.

Your right to use the clip is OpenAI's usage terms for the account that generated it. Read those terms before you ship the file in an ad or a film. They are not the Apache license used by [[Wan]].

### Summary

Sora is OpenAI's closed text-to-video model, with native sound in the 2026 product descriptions. You use their product, not a checkpoint. Confirm length, resolution, and rights on OpenAI's current page.

## 4. Next actions

1. Open [openai.com/sora](https://openai.com/sora) and write down, from that page, the longest clip and the highest resolution offered today.
2. Generate one shot that is a single action, and note whether the sound matches the picture.
3. Read the usage terms for the account before you publish the file.
4. If you need a file you can run offline, leave Sora and read [[LTX]] or [[Wan]].

## 5. Occam's razor

Sora makes short clips, sound included in the 2026 product notes, inside OpenAI's product. You do not download the model. The live product page beats any secondhand spec.
