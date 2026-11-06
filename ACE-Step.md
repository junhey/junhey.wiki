# ACE-Step

## 1. Conclusion

ACE-Step 1.5 is an open music model you run on your own machine. The project is MIT. The publisher says a full song can take under 2 seconds on an A100 and under 10 seconds on an RTX 3090, and that it can run under 4 GB of VRAM. Those are their measurements, not yours, until you repeat them. The weights generate new music from a description. They do not transfer ownership of a melody that happens to resemble someone else's song.

## 2. Claims

1. ACE-Step writes music, not speech-from-a-script. Lyrics, when you use them, are aligned inside that music.
2. The 1.5 line is the local model the project now points to. The earlier repository is the 1.0 generation.
3. The publisher's speed and memory figures are the reason people try it on a consumer GPU. Treat them as claims.
4. MIT on the project is not a ruling that every generated track is free of copyright problems.

## 3. Body

Checked on 6 November 2026 against the [ACE-Step 1.5 repository](https://github.com/ace-step/ACE-Step-1.5). A closed song product is [[Suno]]. Speech models such as [[Kokoro]] do not write songs.

Think of a band that rehearses a whole arrangement in a compressed sketch, then plays it out as audio. The sketch has to stay coherent from the first bar to the last, which is the failure of models that only sound good for a few seconds. ACE-Step's technical report describes that sketch as a diffusion model plus a strong autoencoder, rather than a language model that emits audio tokens one by one. Change the style prompt or the lyrics and the sketch changes. The file you keep is music, and it can still collide with a song the model has effectively memorized.

The repository's own abstract says v1.5 reaches those speeds, runs locally under 4 GB of VRAM, and can take a LoRA trained on a few songs for a personal style. The older [ACE-Step](https://github.com/ace-step/ACE-Step) line, under Apache 2.0, described synthesizing up to four minutes in about 20 seconds on an A100. Do not mix the two numbers. v1.5 is MIT and is the page that advertises the consumer-GPU figures.

The only official site the project names is its GitHub Pages site. The README lists look-alike domains and says not to pay them.

The MIT grant lets you use, modify, and ship the software if you keep the copyright notice. The same README tells you to check that a track is actually original, to say that AI was involved, and to get permission before you imitate a protected style. Stylistic similarity can still be a copyright problem. The license does not insure you against that.

Follow the README in the 1.5 repository for the current install. This page does not copy a command that the project page did not put in the opening summary.

### Summary

ACE-Step 1.5 generates music locally under an MIT project license. The authors claim consumer-GPU speed and under 4 GB of VRAM. Use the 1.5 repository, ignore imitation domains, and treat a similar melody as your problem to check.

## 4. Next actions

1. Open [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) and read the MIT license and the disclaimer.
2. Follow that README's install on a machine you control, and generate one instrumental from a plain style description.
3. Compare the result with songs you know before you publish it. If it is close to an existing track, do not ship it.
4. Label the track as machine-generated when you share it.

## 5. Occam's razor

ACE-Step 1.5 is a local MIT music model. The speed and memory numbers are the publisher's. A generated song can still be too close to someone else's.
