<div align="center">

# ✨ Muse 真人感视频配方

**简体中文** · [English](README_EN.md)

<a href="#十条配方"><img src="https://img.shields.io/badge/%E9%85%8D%E6%96%B9-10%20%E6%9D%A1-7c3aed?style=for-the-badge" alt="配方 10 条"></a> <a href="prompts/"><img src="https://img.shields.io/badge/%E6%8F%90%E7%A4%BA%E8%AF%8D-90%20%E6%9D%A1-ec4899?style=for-the-badge" alt="提示词 90 条"></a> <a href="README_EN.md"><img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87%20%C2%B7%20English-0ea5e9?style=for-the-badge" alt="语言 中文 · English"></a> <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="License MIT"></a>

让 Muse 做出来的人物视频，**像手机真拍的**，不像 CG、不像摆拍海报。<br>
发给 Muse 学一遍，之后做人物视频都按这套配方来。

[📖 完整配方 →](SKILL.md) · [🎬 90 条提示词 →](prompts/) · [🎵 背景音乐怎么选 →](SKILL.md#背景音乐可选按意境决定)

</div>

---

## 怎么用

**方法一：发给 Muse App（推荐）**

把这个仓库的链接发给 Muse，跟它说：

```
学习一下这个仓库里的 SKILL.md，以后做人物视频都按这个配方来，要做出真人感。
```

学完以后直接跟它说想拍什么，比如「海边，风吹头发，女生慢慢抬眼看镜头」，它会按配方先锁人、定首帧，再生成视频。

**方法二：装进 Agent（Claude Code、Codex 等）**

```bash
npx skills add lonely-dance-lab/muse-real-person-skill
```

备选：

```bash
git clone https://github.com/lonely-dance-lab/muse-real-person-skill.git ~/.claude/skills/muse-real-person
```

装好后跟 Agent 说「用 Muse 真人感配方，帮我写一条海边吹风的人像视频提示词」，再把提示词拿去 Muse 里生成。

## 十条配方

1. 核心动态一句话定调
2. 先锁人，再动
3. 皮肤写瑕疵，不写完美
4. 景深和灯光是命门
5. 眼神弧线写死
6. 不整理头发
7. 次级运动写物理
8. 相机瑕疵成套
9. 场景加杂物
10. 负面清单单独成段

另外还有背景音乐的选法：按甜美、淡淡的、忧伤、复古这几种意境决定加不加、加什么，也列了能免费下载音乐的地方。

每条的具体写法、提示词模板和自查清单都在 [SKILL.md](SKILL.md)（英文版：[SKILL_EN.md](SKILL_EN.md)）。

## 提示词库

[prompts/](prompts/) 里收了 90 条 Muse 提示词，分成时尚特写、自拍 Vlog、男友 POV、80/90 年代怀旧、转场变装、电影感短片、舞蹈、纪实风光、古风、精选案例 10 类。英文原版在 [prompts/en/](prompts/en/)。写自己的提示词前，可以先找一两条风格接近的参考它的写法。

## 参考来源

提示词库整理自 [museaigen/awesome-muse-prompts](https://github.com/museaigen/awesome-muse-prompts)（MIT），只做了分类，正文未改，每条保留原链接和原作者；原协议见 [prompts/LICENSE-awesome-muse-prompts](prompts/LICENSE-awesome-muse-prompts)。十条配方也参考了其中人像类提示词的写法。

## 相关

- 想让人物开口说话、做真人感数字人口播，可以配合 [digital-human-real-skill](https://github.com/lonely-dance-lab/digital-human-real-skill) 用。
- 视频生成完要剪辑包装，可以用 [ai-video-guide](https://github.com/lonely-dance-lab/ai-video-guide) 里的「AI 剪辑导演」skill。

## License

MIT（提示词库部分按原仓库的 MIT 协议）
