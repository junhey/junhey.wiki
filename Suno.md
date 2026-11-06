# Suno

## 1. Conclusion

Suno is a closed product that writes songs from a description and, when you provide them, lyrics. You use Suno's app or site. There is no public weight file to clone onto your GPU. What you may do with a track depends on the plan and the terms in force that day, not on the fact that a model produced it. A local MIT alternative on this wiki is [[ACE-Step]].

## 2. Claims

1. Suno generates music. It is not a speech model and not a video model.
2. The weights stay on Suno's side. You cannot reproduce a track by downloading a checkpoint.
3. Commercial use is a term in their contract. It is not granted by the existence of a free tier.
4. A prompt that names a living artist is a request to imitate a protected style. The product's ability to try is not permission.

## 3. Body

Checked on 6 November 2026. The product entry point is [suno.com](https://suno.com). This page does not quote a price table, because those numbers move and were not copied from a stable spec.

Think of a studio that keeps the band in the back room. You slide a note under the door: genre, mood, lyrics. A recording slides back. You never see the instruments, and you cannot move the band into your house. Changing the note changes the recording. Asking for a specific famous singer asks the band to impersonate them. That is a different request from "a hoarse rock vocal."

People use Suno by typing that note into the product, generating a clip, and extending or replacing sections inside the same product. There is no `pip install` in the official consumer flow, and no Hugging Face repository of the frontier weights that this page can point you to. If Suno offers an API on a given day, its docs are the source for parameters. Do not copy an API sample from a blog and assume it still matches.

The rights question is the contract you accepted. Plans differ on whether you may post the audio, monetize it, or train something else on it. Read the current terms before you upload a track to a distributor. Also read them before you paste lyrics you do not own. A generated file can still be close to an existing composition. Listen for that before you publish. Say that the track is machine-generated when a platform or a collaborator needs to know.

[[ACE-Step]] is the opposite shape: weights you run yourself, under MIT, with the same warning about accidental similarity.

### Summary

Suno writes songs inside Suno's product. You do not download the model. Read the current terms before you treat a track as yours to sell, and do not use a prompt whose purpose is to copy a specific artist.

## 4. Next actions

1. Open [suno.com](https://suno.com) and read the current terms once, including the section on commercial use.
2. Generate one short instrumental from a genre description that names no person.
3. Listen for a melody you already know. If you hear one, discard the clip.
4. If you need the model on your own GPU instead, follow [[ACE-Step]] rather than searching for a leaked Suno checkpoint.

## 5. Occam's razor

Suno is a closed song generator. You use their product, not a downloaded model. The terms decide what you may do with the audio.
