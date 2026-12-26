<div align="center">

# ✨ Muse Real-Person Video Recipe

[简体中文](README.md) · **English**

<a href="#the-ten-rules"><img src="https://img.shields.io/badge/Rules-10-7c3aed?style=for-the-badge" alt="Rules 10"></a> <a href="prompts/en/"><img src="https://img.shields.io/badge/Prompts-90-ec4899?style=for-the-badge" alt="Prompts 90"></a> <a href="README.md"><img src="https://img.shields.io/badge/Language-English%20%C2%B7%20%E4%B8%AD%E6%96%87-0ea5e9?style=for-the-badge" alt="Language English · 中文"></a> <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="License MIT"></a>

Make Muse videos of people look **like they were shot on a phone**, not like CG or a staged poster.<br>
Send it to Muse once, and every video of a person follows this recipe.

[📖 Full recipe →](SKILL_EN.md) · [🎬 90 prompts →](prompts/en/) · [🎵 Choosing music →](SKILL_EN.md#background-music-optional-decide-by-mood)

</div>

---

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

The prompt library is sorted from [museaigen/awesome-muse-prompts](https://github.com/museaigen/awesome-muse-prompts) (MIT). We only grouped it into categories; the text is unchanged, and each prompt keeps its original link and author. Original license: [prompts/LICENSE-awesome-muse-prompts](prompts/LICENSE-awesome-muse-prompts). The ten rules also drew on how the portrait prompts in that library are written.

## Related

- To make the person talk on camera as a realistic digital human, pair it with [digital-human-real-skill](https://github.com/lonely-dance-lab/digital-human-real-skill).
- To edit and package the clips afterwards, use the AI edit director skill in [ai-video-guide](https://github.com/lonely-dance-lab/ai-video-guide).

## License

MIT (the prompt library follows the original repository's MIT license)
