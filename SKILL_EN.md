---
name: muse-real-person
description: A prompt recipe for making Muse videos of people that look like real footage. Lock the person first, then write one core motion, and build the prompt item by item - a second-by-second timeline, skin imperfections, a single light source, an eye-movement arc, untouched hair, secondary physics, phone-camera imperfections, everyday clutter and a negative list. For portrait close-ups, selfie vlogs, mood clips, beach and indoor lifestyle videos. Use when the user mentions Muse, realism, looking like a real person, removing the AI look, plastic skin, fake faces or prompts for videos of people.
---

# Muse Real-Person Video Recipe

[中文版](SKILL.md)

Goal: make Muse videos of people look like they were shot on a phone or camera, not like CG or a staged poster.

This recipe is written for Muse to read. Once the user sends it to you, follow this process and recipe every time you make a video of a person: ask first, lock the person, write the shooting plan from the template, then generate the video.

The whole idea in one line: **the less the person does, and the more imperfections there are, the more real it looks.**

## Confirm first

1. **What is the one thing this video shows?** For example "sea breeze in the hair + a change in the eyes". If the user hasn't said, pick one for them and treat everything else as background.
2. **Is there a reference sheet of the person?** If not, make one first. Don't go straight to text-to-video.
3. **Where is it?** Beach, bedroom, café, night street... This decides what clutter to add and what goes in the negative list.
4. **Who is filming?** The person holding a phone for a front-camera selfie, a friend filming on the back camera, or a fixed camera. This decides the shake, framing and how close the lens is to the face.

## The ten rules

### 1. One sentence sets the core motion

The whole clip is about one thing, for example "sea breeze in the hair + a change in the eyes". Everything else is background. The less motion there is, the more the model can spend on making details real.

More on how to write it:
- Fix the specs in the first sentence: vertical 9:16, 24fps, length in seconds, one continuous take, no cuts, no transitions, no outfit changes.
- Write the action as a second-by-second timeline, for example "0.00–1.50s eyes lowered", "1.50–3.00s eyes lift". Keep the segments continuous, with no overlaps and no gaps.

### 2. Lock the person, then animate

First make a reference sheet of the person (front + 45° + full profile + full body), then approve the first frame at 0s, and only then do image-to-video. Use the original image for the face. Never let the model redraw the face.

More on how to write it:
- State in the prompt: "Keep the face, features and identity of the person in the reference image exactly. Do not redraw the face."
- Describe the first-frame framing in proportions of the frame, for example "eyes about one third from the top, chin near the bottom edge". When the action ends, the face returns to about the same place.

### 3. Write skin flaws, not perfection

Pores, an oily nose tip, freckles, small moles, stray frizzy hairs stuck to the face. "Fair, flawless skin" always comes out fake. Flaws are what make it look real.

More on how to write it:
- Skin is mostly matte, with only a soft sheen on the forehead and nose tip. Keep real shadows under the brows, beside the nostrils and under the chin.
- Give the lips fine lines and a small wet highlight. No glass lips, no oversaturated lipstick.

### 4. Depth of field and light decide everything

Shallow depth of field with a strongly blurred background + a single light source (window light / side light). Describe light as reflections: a highlight on the nose tip, light through the hair, catchlights in the eyes, shadows from the lashes. Even, flat light always looks fake.

More on how to write it:
- Describe the catchlight's shape and position, for example "a small window-pane reflection in the eye that shifts slightly across the iris as the eyes move and is covered by the eyelid on a blink".
- When the head turns, describe how the light follows: the bright area first rises from the edge of the cheek and nose bridge, then spreads under the eye.

### 5. Fix the arc of the eyes

Eyes lowered → eyes lift, unfocused at first, then focused → a steady look into the lens → softer after a blink → ends on the faintest smile that never fully forms. The eyeballs move first and the eyelids follow half a beat later. No toothy laughing, no squinting.

More on how to write it:
- Put this arc straight into the timeline from rule 1, one time segment per stage.
- Say how many blinks and how fast (for example "only two blinks in the whole clip, both slow"). Otherwise you tend to get frequent mechanical blinking.

### 6. Don't fix the hair

Let strands fall across the nose, lips and eyes. Restraint is what looks real. Brushing hair aside on purpose instantly looks posed.

More on how to write it:
- State that the strands only rest on the skin and never pass into the eyes or skin.
- After a movement, the hair settles slowly. It doesn't freeze the moment the motion stops.

### 7. Write secondary motion as physics

Fine strands move first and heavier locks lift after them. Skirt hems, sheer curtains, pendants and leaves all move with the same wind direction. The surroundings move while the person stays calm.

More on how to write it:
- Add breathing: the shoulders rise and fall slightly, and small changes at the lips come from normal breathing and the corners of the mouth relaxing or tightening.
- With no dialogue, write "mouth closed or lips slightly parted throughout, no speaking, no lip-syncing", so the model doesn't add a mouthing performance on its own.
- Treat parts of the body that leave the frame as still moving: when the face turns out of frame and back, the hair and clothes have moved too.

### 8. Use a full set of camera imperfections

Focus breathing, brief loss of focus and refocusing, motion blur, exposure pumping, grain, handheld shake. Too clean and too sharp = CG.

More on how to write it:
- Describe it as "shot on an ordinary phone": automatic white balance, slight compression, a little noise and noise-reduction smearing in the shadows.
- Distribute sharpness: the face and eyes are the sharpest, and fingers or sleeves close to the lens are softer.
- Motion blur goes in the direction of the movement. It blurs when things move fast, and when they slow down the details nearest the lens come back into focus first.

### 9. Add clutter to the scene

A beach towel, a bag, tourists in the distance, cushions, a remote control. Keep the composition deliberately imperfect and the colors un-posterlike. Real life is not a postcard.

More on how to write it:
- Things far in the background are soft but still recognizable (waves, trees, street lights).
- Give the background one or two fixed reference points (a headboard, a window frame, a wall line). When the person moves, their perspective stays stable and undistorted.

### 10. Give the negative list its own section

Face swap, drifting features, abnormal pupils, over-smoothed skin, plastic skin, deformed fingers, clipping, slow motion, subtitles and watermarks, plus items specific to the scene (for a beach: warped palm trees, abnormal sea water, see-through clothing).

Extra items (pick as needed):
- Face: moles changing position, flickering skin tone, floating pores, waxy skin, smearing, heavy beauty filter
- Eyes and mouth: frequent mechanical blinking, staring wide-eyed, exaggerated expressions, looping mouth movements, trembling mouth corners, bouncing chin
- Hair: strands passing through skin or eyes
- Ending: freeze frame at the end, fade to black

### Sound

Don't pass off synthetic noise as ambient sound. It sounds fake right away. Either use real recordings (waves, room tone) or a faint background track underneath.

More on how to write it:
- Say exactly what sound you want in the prompt, for example "only faint room tone and the rustle of clothing". Otherwise the model may add music that doesn't fit.
- If you want a real recording or a specific track, replace the audio in an editor after generating.

### Background music (optional, decide by mood)

Not every clip needs music. Look at the mood of the picture first, then decide whether to add music and what kind.

**No music, ambient sound only:**
- The sound itself is part of the appeal: waves, rain, pages turning, café background noise
- Extreme facial close-ups and quiet moments alone feel more "really filmed" with just ambient sound
- The user asked for original sound or an ASMR feel

**Add music, pick one mood:**

| Mood | Fits scenes like | How to describe the music |
|---|---|---|
| Sweet | Sunshine, smiles, dates, selfie heart gestures | Light, sweet pop or lo-fi, piano or acoustic guitar with soft drums, about 90–110 BPM |
| Gentle, calming | By a window, early morning, breeze on the beach, daydreaming | Soft solo piano or guitar, slow, about 60–80 BPM, a simple melody that doesn't compete |
| Melancholy | Overcast days, night, walking alone, looking back | Slow piano or strings in a minor key, about 50–70 BPM, lots of space |
| Retro, film look | Neon night streets, old rooms, vintage clothes | Lo-fi or city pop with a slight tape texture, low fidelity, faint background hiss |

**When writing it into the prompt:**
- Keep the music very low, underneath the ambient sound, for example "very quiet piano background music, quieter than the waves".
- Describe the instruments, tempo and mood. Don't name songs, and no vocals.
- Don't let the beat drive the person's movements, unless the clip is meant to be cut to the beat.
- Use one musical mood per clip. Don't switch style halfway.

**Swapping in real music:**

If you don't like the music Muse generates, or want a specific track, replace it in an editing app after generating. You can download music for free from:

- **Pixabay Music** (pixabay.com/music): commercial use allowed, no attribution required. Search with keywords like `sweet lofi`, `soft piano`, `calm acoustic`, `sad piano`, `melancholy strings`. Note: tracks with a shield icon are registered with Content ID and may get claimed on YouTube. Skip them if you want to avoid that.
- **YouTube Audio Library** (YouTube Studio → Audio Library): the safest choice for YouTube. Tracks whose license type says "Creative Commons - Attribution" need the artist credited in the description. For other platforms, prefer these tracks and credit them the same way.
- **Incompetech** (incompetech.com, Kevin MacLeod's library): free, but attribution is required. The site generates the credit text for you to paste into the video description.

Save the track's page link and license when you download, so you can dispute a claim if one comes.

## Reference examples

The repository's `prompts/` folder has 90 curated Muse prompts in 10 categories: fashion close-ups, selfie vlogs, boyfriend POV, 80s/90s nostalgia, transitions and outfit changes, cinematic short drama, dance, documentary landscapes, traditional Chinese aesthetics and featured cases. English versions are in `prompts/en/`.

Before writing a plan, find one or two prompts close in style to what the user wants, and look at how they write the specs, timeline, light, camera and negative list. Borrow the way they're written only. Replace the person, scene and actions with the user's own, and don't copy a prompt wholesale. Where an example conflicts with this recipe, this recipe wins.

## Prompt template

Write it in this order, one or two sentences per part, without piling on adjectives.

```
[Specs] Vertical 9:16, 24fps, X seconds, one continuous take, no cuts, no transitions, no outfit changes
[Core motion] Only one thing: ...
[Who is filming] ... (front-camera selfie / friend filming on a phone / fixed camera), slight handheld shake
[Person] Keep the face, features and identity of the person in the reference image exactly. Do not redraw the face. Outfit: ...
[First frame] ... (position of the face in proportions of the frame)
[Timeline]
0.00–Xs: ...
X–Xs: ...
(Eye arc: eyes lowered → eyes lift, unfocused then focused → steady look into the lens → softer after a blink → faintest smile that never fully forms)
[Skin] Mostly matte, visible pores, a slightly oily nose tip, ... (2–3 flaws)
[Light] Single light source: ...; highlight on the nose tip, light through the hair, a ... reflection in the eyes, shadows from the lashes; shallow depth of field, strongly blurred background
[Hair and secondary motion] Wind from ...; fine strands move first, heavier locks lift after; strands fall across the face and are left alone, never passing into the skin; ... (skirt / pendant / curtain / leaves) move with the same wind; shoulders rise and fall slightly with breathing; no speaking, no lip-syncing
[Camera] Ordinary phone footage: focus breathing, an occasional brief loss of focus and refocus, motion blur in the direction of movement, slight compression and shadow noise, automatic white balance; the face and eyes are the sharpest
[Scene] ... (2–3 everyday objects and one or two fixed reference points), off-center composition, natural colors, not graded like a poster
[Sound] ... (specific ambient sound); background music: none / ... (mood, instruments, tempo, quieter than the ambient sound, no vocals)
[Avoid] face swap, drifting features, abnormal pupils, over-smoothed skin, plastic skin, deformed fingers, clipping, slow motion, subtitles, watermarks, frequent mechanical blinking, looping mouth movements, moles changing position, flickering skin tone, freeze frame at the end, ... (scene-specific items)
```

## Check before generating

- Is the specs sentence there? Does it say "one continuous take, no cuts"?
- Is there only one core motion? If there are two or more, cut down to one.
- Is the timeline continuous, and does it add up to the full length?
- Any words like "perfect, fair, flawless, delicate"? Replace them with specific flaws.
- Is there only one light source, with reflections described?
- Does the person brush their hair aside, laugh, squint or speak? If so, remove it.
- Does everything that moves in the scene follow the same wind direction?
- Are the camera imperfections and the phone look described?
- Is there everyday clutter in the frame?
- Is the sound specific? Does the choice of music (or none) match the mood of the picture?
- Does the negative list include scene-specific items?

## Process for making the video

1. **Say what the clip shows.** Tell the user the core motion in one sentence, and continue once they're happy with it.
2. **Lock the person.** If the user gave an image of the person, use it. If not, generate a reference sheet first (front + 45° + full profile + full body) and have the user confirm it.
3. **Set the first frame.** Generate the 0s first frame from the reference sheet, and have the user confirm the face, outfit and framing before making the video.
4. **Write the shooting plan.** Fill in the template completely, then go through the checklist.
5. **Generate the video.** Use the confirmed first frame for image-to-video. Don't go straight to text-to-video.
6. **Check it yourself before handing it over.** Look closely at whether the face changed, whether the eye arc is right, whether the hair and clothes follow the same wind, whether there's a hidden cut, and whether subtitles or watermarks appeared. If something is wrong, say what and which part of the prompt you changed, then generate again.
