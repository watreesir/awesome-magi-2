# Awesome MAGI-2 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of tools, prompts, guides and developer resources for **MAGI-2**, Sand.ai's audio-video model. It renders up to 30 seconds of native 1080p video with sound in one pass.

> Maintained by the team behind [Magi2 AI Video](https://magi2aivideo.app/), one of the sites listed below. Other sites are included on the same terms. All figures were checked on their sources on 2026-12-03. Prices and free trials change often, so check the site before you pay. Corrections are welcome by pull request.

## Contents

- [Quick facts](#quick-facts)
- [Try MAGI-2 online](#try-magi-2-online)
- [Prompt templates](#prompt-templates)
- [Prompting tips](#prompting-tips)
- [Prompt guides and example galleries](#prompt-guides-and-example-galleries)
- [Official sources](#official-sources)
- [Open weights and self-hosting](#open-weights-and-self-hosting)
- [API access](#api-access)
- [Benchmarks and comparisons](#benchmarks-and-comparisons)
- [FAQ](#faq)

## Quick facts

| | MAGI-2 |
|---|---|
| Developer | [Sand.ai](https://sand.ai/blog/magi-2) |
| Released | November 24, 2026 |
| Length | 4 to 30 seconds per clip |
| Output | 1080p at 25 fps, with dialogue, sound effects and music generated alongside the picture |
| Aspect ratios | 21:9, 16:9, 4:3, 1:1, 3:4, 9:16 |
| Inputs | Text, a start frame (end frame optional), or references: up to 10 images, 5 videos and 5 audio clips |
| Blind-test rank | #2 of 6 on the Higgsfield Video Arena (snapshot Nov 24, 2026), behind Seedance 2.5 |
| Open weights | Only MAGI-2 **Preview** (114B, Apache 2.0, 10 s clips). See [below](#open-weights-and-self-hosting). |

Sources: [Sand.ai blog](https://sand.ai/blog/magi-2), [Higgsfield announcement](https://higgsfield.ai/announcing-magi-2), [Higgsfield prompt guide](https://higgsfield.ai/blog/magi-2-prompt-guide-10-prompts-and-settings-that-work).

## Try MAGI-2 online

No GPU needed. All of these run in a desktop or phone browser.

- [Magi2 AI Video](https://magi2aivideo.app/): browser studio for 4 to 30 s clips with sound. You get 80 free credits on Google sign-in, enough for one 5 s clip, with no credit card. After that, one-time credit packs start at $9.90; there's no subscription.
  - [Text to video](https://magi2aivideo.app/magi-2-text-to-video): turn a written prompt into a 1080p clip with sound.
  - [Image to video](https://magi2aivideo.app/magi-2-image-to-video): animate a still image, with an optional last frame.
  - [Reference to video](https://magi2aivideo.app/magi-2-reference-to-video): up to 10 images, 5 video clips and 5 audio clips per shot.
- [Higgsfield](https://higgsfield.ai/magi-2-intro): Sand.ai's launch partner. A multi-model platform with a web app and an API; MAGI-2 costs 2.5 credits per second there.
- [Magi2 Studio](https://magi2.studio/): dedicated generator with 90 free credits for new Gmail accounts and packs from $5.
- [Magi2.one](https://magi2.one/): dedicated generator with no free credits and one-time packs from $4.99.
- [Magie2](https://magie2.com/): web studio with 12 welcome credits (one 4 s clip), no card; plans start at $29.90/month.

## Prompt templates

Copy a template, replace the `[brackets]`, and keep the order. The order follows the six-part structure that MAGI-2 guides agree on: subject, scene, action, light, camera, sound. Fixed details go first so faces and clothes stay steady.

### 1. Talking character (5 to 8 s)

```text
[Who: age, look, 2-3 fixed details such as clothing and hair].
[Where: specific place, something in the foreground and background].
[One continuous action], then says: "[exact line of dialogue]".
[Light source, direction and color].
[Framing], [one camera move, e.g. slow push-in].
Sound: the spoken line, [2-3 named ambient sounds], no music.
Keep fixed: [e.g. she stays on the left of frame and never looks into the lens].
```

### 2. Product shot (5 to 10 s)

```text
@Image1 is the product. Keep its shape, logo and colors exactly as in @Image1.
[Product] on [surface] in [setting], [props in the background].
[What happens: e.g. a hand lifts it, water drops roll off, it turns 90 degrees].
[Light: e.g. soft key light from the right, warm rim light behind].
[Macro or close-up], [orbit or slow dolly].
Sound: [e.g. a soft click, liquid pour, low ambient room tone], [music or "no music"].
```

### 3. Animate a photo (image to video)

```text
Start from the uploaded frame. Keep the face, outfit and background unchanged.
[Subject] [small, natural motion: e.g. turns toward the window and smiles].
[Environmental motion: e.g. curtains move in a light breeze, dust in the sunbeam].
Camera: [locked off / slow push-in].
Sound: [e.g. distant traffic, birdsong], no music.
```

### 4. Multi-shot sequence (15 to 30 s)

```text
Style and cast for the whole clip: [look, color grade, era]; [character A with fixed details]; [character B with fixed details].
0-5 s: [wide shot], [setting and first action].
5-12 s: [medium shot], [action], [character A says: "..."].
12-20 s: [close-up], [reaction or reveal].
20-30 s: [wide or aerial], [ending action], [final sound cue].
Sound: [dialogue as quoted], [named effects], [music style or "no music"].
```

### 5. Same character across shots (references)

```text
@Image1 is [name]: keep the face, hair and [outfit] identical to @Image1 in every shot.
@Audio1 is [name]'s voice.
[Scene and action for this shot], [name] says: "[line]" in the voice from @Audio1.
[Light], [camera].
```

More ready-to-use prompts, each with the video it made: [Magi 2 prompt guide](https://magi2aivideo.app/magi-2-prompt-guide) and [Magi2 AI Video showcase](https://magi2aivideo.app/showcase).

## Prompting tips

- **Write it out.** MAGI-2 was trained on long, structured captions. A one-line idea leaves the model guessing. A simple shot works in 60 to 120 words, and a dialogue scene can need several hundred.
- **One subject, one action, one camera move** per shot. Use a timed shot list for clips over about 15 seconds.
- **Quote dialogue word for word**, name each sound you want, and write "no music" if you don't want a score. If you say nothing, the model picks the sound for you.
- **Reference files by label.** Write `@Image1`, `@Video1`, `@Audio1` in the prompt so the model knows which upload you mean. References are the best way to keep a face or product consistent.
- **Lock what must not change.** End with a short "keep fixed" list (which side of frame, outfit, logo, background).
- **Add constraints only to fix a problem you saw**, for example "no cuts" or "no text overlays".
- **Test short, then extend.** Every MAGI-2 take renders at full 1080p, so try an idea at 4 to 6 seconds before paying for 30.
- **Change one thing per retry** so you know what fixed it.
- **Match the aspect ratio to the platform:** 9:16 for Reels, TikTok and Shorts; 16:9 for YouTube; 1:1 for feeds.

## Prompt guides and example galleries

- [Magi 2 prompt guide (Magi2 AI Video)](https://magi2aivideo.app/magi-2-prompt-guide): five-part prompt shape, camera moves, dialogue, @references, beat sheets, fixes for common failures, and three copyable starter prompts.
- [Magi2 AI Video showcase](https://magi2aivideo.app/showcase): community MAGI-2 videos with their complete prompts and reference files.
- [Higgsfield: 10 MAGI-2 prompts and settings that work](https://higgsfield.ai/blog/magi-2-prompt-guide-10-prompts-and-settings-that-work): six-part structure, 10 prompts with their settings.
- [PicLumen: MAGI-2 prompt guide](https://www.piclumen.com/blog/magi-2-prompt-guide/): action timelines, "change A, preserve B" edits, constraint lists.

## Official sources

- [Sand.ai: MAGI-2](https://sand.ai/blog/magi-2): launch post covering architecture, training data and capabilities.
- [Sand.ai: MAGI-2 Preview](https://sand.ai/blog/magi-2-preview): technical write-up "Scaling Video Generation Models Efficiently".
- [Higgsfield: Announcing MAGI-2](https://higgsfield.ai/announcing-magi-2): launch post with Video Arena results and pricing.
- [Sand.ai on X](https://x.com/SandAI_HQ): official account.

## Open weights and self-hosting

The full MAGI-2 model is available only as a hosted service. Higgsfield says open weights are planned. What you can download today is the smaller **MAGI-2 Preview**:

- [MAGI-2 Preview weights on Hugging Face](https://huggingface.co/sand-ai/MAGI-2-preview): 114B parameters with about 6B active per token, Apache 2.0 license, and about 307 GB of checkpoints.
- [MAGI-2 Preview inference code](https://github.com/SandAI-org/MAGI-2-preview): text to video and image to video with sound. It makes 10 s clips only, and needs **8 NVIDIA Hopper GPUs**.
- [Docker image sandai/magi-2-preview](https://hub.docker.com/r/sandai/magi-2-preview): image with the dependencies already built.
- [MagiAttention](https://github.com/SandAI-org/MagiAttention) and [MagiCompiler](https://github.com/SandAI-org/MagiCompiler): required dependencies from Sand.ai.

If you don't have a multi-GPU server, use one of the [online sites](#try-magi-2-online) instead.

## API access

- [Sand.ai developer platform](https://platform.sand.ai): the model maker's own platform.
- [Higgsfield API](https://higgsfield.ai/magi-2-intro): listed at $0.08 per second of 1080p video.
- [WaveSpeed MAGI-2 API](https://wavespeed.ai/magi-2-api): REST endpoints for text to video and more.

## Benchmarks and comparisons

- [Higgsfield Video Arena results](https://higgsfield.ai/announcing-magi-2): blind pairwise votes, snapshot Nov 24, 2026. MAGI-2 placed #2 of 6 (1,146 points, 60.5% win rate), behind Seedance 2.5 (1,219).
- [Magi 2 vs Seedance 2.5](https://magi2aivideo.app/magi-2-vs-seedance): scores, head-to-head win rates, specs and cost per second, with sources. Seedance 2.5 wins the head-to-head.
- [Magi 2 alternatives](https://magi2aivideo.app/magi-2-alternatives): Seedance, Kling, Wan, MiniMax and Veo compared on published numbers.
- [Best MAGI-2 sites in 2026](https://magi2aivideo.app/best-magi-2-ai-video-generators): free trials and prices of five MAGI-2 sites side by side.

## FAQ

**Is MAGI-2 free?**
The hosted model is paid per second, but some sites give a free first clip. At the time of writing, [Magi2 AI Video](https://magi2aivideo.app/magi-2-free-credits) gives 80 credits (one 5 s clip), Magi2 Studio gives 90 credits to Gmail accounts, and Magie2 gives 12 credits (one 4 s clip). Magi2.one has no free credits.

**Is MAGI-2 open source?**
Only MAGI-2 Preview, under Apache 2.0, and it needs 8 Hopper GPUs. The full MAGI-2 has no public weights yet.

**Can I use it on my phone?**
Yes. The online sites run in mobile Safari and Chrome. Pick 9:16 for vertical video.

**How long does a render take?**
It varies by site and queue. On Magi2 AI Video a clip usually takes 13 to 20 minutes, and failed renders are refunded automatically.

**Can I use the videos commercially?**
It depends on the site's terms. Check them before you publish. Magi2 AI Video allows commercial use.

**How does MAGI-2 compare to Seedance 2.5 and Kling?**
In Higgsfield's blind test, Seedance 2.5 ranked first and MAGI-2 second. MAGI-2 beat Kling 4.0 in 83% of head-to-head votes. Both MAGI-2 and Seedance 2.5 go up to 30 s with native audio. See [Magi 2 vs Seedance 2.5](https://magi2aivideo.app/magi-2-vs-seedance).

## Contributing

Open a pull request with a link and a one-line description. Please include a source for any number. Listings are not paid.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright to this list.
