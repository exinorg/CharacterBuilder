# Character Builder — Video Generation Prompts

![Overview of all 15 frames](overview.jpg)

**Original author:** STORYBOARD (@storyboard.co.th)  
**TikTok:** https://www.tiktok.com/@storyboard.co.th

A small collection of structured **text-to-video / image-to-video prompts** for a stylized 3D character: a young Thai woman with designer-toy proportions (porcelain skin, glossy black hair in a low ponytail, white T-shirt, crimson chong kraben).

The prompts are written as a director's shot sheet, so a video model can follow timing, camera and performance precisely. The workflow shown in the screenshots chains three tools: an LLM writes the prompt, an image tool prepares the reference frames, and a video model animates them.

## What's inside

| File | Content |
|---|---|
| [`prompts.txt`](prompts.txt) | 4 full prompts, ready to paste |
| [`screenshots/`](screenshots) | 15 frames of the reference video: the character builder UI, the generated shots and the prompt text |

### The 4 prompts

1. **Head Swell** — 10 s, 16:9, 24 fps. Full-body idle with a sassy look to the lens, push-in to a medium close-up, then her head inflates like a rubber balloon and she grabs her face in shock.
2. **Long Legs & Round Torso** — 10 s, 16:9, 24 fps. Locked-off wide shot: her legs stretch, her torso puffs up, she wobbles, then everything deflates back to normal.
3. **Thai Dance Rehearsal Room — Blackout & Ghost Altar** — 10 s, 16:9, 24 fps. The studio dissolves into a dim rehearsal room with candles and a small altar.
4. **Thai Dance Puppet Horror — Color Beats** — ~6 s continuous take. Traditional dance hand gestures that turn into an uncanny puppet performance under shifting coloured light.

## Prompt structure

Every prompt uses the same sections, which makes them easy to adapt to a new character or scene:

- **Scene context** — one paragraph that sums up the whole shot
- **Active references** — `@Image 1…4`: the reference frames the model must match (start frame, key poses, face/fabric detail)
- **Location map** — foreground, midground, background
- **First frame / blocking** — the exact starting pose and camera position
- **Format mode** — a second-by-second timeline, with the *signature shot* marked
- **Optics, camera, lighting** — lens angle, moves, colour temperature, key/fill ratio
- **Wardrobe, performance, action** — what the character wears and how she moves and reacts

## How to use

1. Create the character reference images (`@Image 1…4`) in your image tool.
2. Paste one prompt from `prompts.txt` into your video model and attach the images in the same order.
3. Change the descriptions in *Active references* and *Wardrobe* to build a different character; keep the timeline for the same motion.

## Screenshots

<p>
<img src="screenshots/frame-01.jpg" width="24%"> <img src="screenshots/frame-03.jpg" width="24%"> <img src="screenshots/frame-05.jpg" width="24%"> <img src="screenshots/frame-07.jpg" width="24%">
<img src="screenshots/frame-09.jpg" width="24%"> <img src="screenshots/frame-11.jpg" width="24%"> <img src="screenshots/frame-12.jpg" width="24%"> <img src="screenshots/frame-14.jpg" width="24%">
</p>

## Credits

The screenshots are frames of a TikTok video by **STORYBOARD** ([@storyboard.co.th](https://www.tiktok.com/@storyboard.co.th), verified business account) (“Character Builder”, marked as AI-generated content). They are included here only as a visual reference for the prompts; all rights to the original video belong to its creator.
