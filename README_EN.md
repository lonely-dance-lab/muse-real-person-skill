# Muse Real-Person Video Recipe

[中文](README.md) | English

Make Muse videos of people look like real footage: lock the person first, write only one core motion, then build the prompt item by item - skin flaws, a single light source, an eye-movement arc, untouched hair, secondary physics, camera imperfections, everyday clutter and a negative list.

## How to use

**Option 1: send it to the Muse app (recommended)**

Send this repository's link to Muse and tell it:

```
Study SKILL_EN.md in this repository. From now on, make every video of a person following this recipe, so it looks like real footage.
```

After that, just tell it what you want to film, for example "on a beach, wind in her hair, she slowly looks up into the lens". It will follow the recipe: lock the person, set the first frame, then generate the video.

**Option 2: install it in an agent (Claude Code, Codex, etc.)**

```bash
npx skills add lonely-dance-lab/muse-real-person-skill
```

Alternative:

```bash
git clone https://github.com/lonely-dance-lab/muse-real-person-skill.git ~/.claude/skills/muse-real-person
```

Then ask the agent: "Use the Muse real-person recipe to write a prompt for a portrait video of someone in the breeze on a beach", and take the prompt to Muse.

## The ten rules

1. One sentence sets the core motion
2. Lock the person, then animate
3. Write skin flaws, not perfection
4. Depth of field and light decide everything
5. Fix the arc of the eyes
6. Don't fix the hair
7. Write secondary motion as physics
8. Use a full set of camera imperfections
9. Add clutter to the scene
10. Give the negative list its own section

There's also a guide to background music: decide whether to add music, and what kind, by mood - sweet, gentle, melancholy or retro - plus where to download free music.

The details, prompt template and checklist for each rule are in [SKILL_EN.md](SKILL_EN.md) (Chinese: [SKILL.md](SKILL.md)).

## Prompt library

[prompts/en/](prompts/en/) has 90 Muse prompts in 10 categories: fashion close-ups, selfie vlogs, boyfriend POV, 80s/90s nostalgia, transitions and outfit changes, cinematic short drama, dance, documentary landscapes, traditional Chinese aesthetics and featured cases. Chinese versions are in [prompts/](prompts/). Before writing your own prompt, find one or two in a similar style and see how they're written.

## Sources

- The prompt library comes from [museaigen/awesome-muse-prompts](https://github.com/museaigen/awesome-muse-prompts) (MIT), the prompts published on the [museaigen.com prompt gallery](https://www.museaigen.com/gallery). We only sorted them into categories. The text is unchanged, each prompt links to its original page, and to the original author where the upstream lists one. Original license: [prompts/LICENSE-awesome-muse-prompts](prompts/LICENSE-awesome-muse-prompts).
- The ten rules also drew on how the portrait prompts in that library are written.

## License

MIT (the prompt library follows the original repository's MIT license)
