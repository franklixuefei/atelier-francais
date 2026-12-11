<!-- Atelier français course packs: learner and creator guide. Format version 1. -->
<!-- The app shows the section that matches the interface language. -->
<!-- lang: en -->
# Course packs: guide for learners and creators

A **course pack** is a data-only file of French lessons: words, a short text, verbs to practise and optional self-check prompts, plus one or more **learning paths** that put lessons in order. The app ships with packs built in, and you can import packs that someone shares with you. Packs never contain code and need no login or online store. An installed pack is kept in this browser with its clips, but the app itself has no offline mode: on its public website, it needs a connection to open and to load its screens.

**For the native app:** Use the separate [native authoring guide](https://github.com/franklixuefei/atelier-francais-native/blob/main/course-packs/README.md) and [v1 schema](https://github.com/franklixuefei/atelier-francais-native/blob/main/course-packs/course-pack-v1.schema.json). Native v1 packs are text-only JSON and must include lessons; don’t assume a browser pack imports unchanged. In `lessons[].text`, authors supply each sentence in French (`fr`), English (`en`), and Simplified Chinese (`zh`). `paths[].lessons` lists lesson IDs in study order. Daily Reading is not a pack or path field: the native app builds it on device from scene templates for the level and eligible words. If the translation catalog doesn’t cover the passage or references in an older saved reading don’t match, the French remains readable without a translation toggle.

## For learners

### Use the built-in B1 Starter

Open **Lessons** and choose **B1 Starter** or **A2 → B1**. You can open any lesson right away to browse it; browsing never changes today’s plan. To study the path every day, choose **Use this path from my next study day**. Today’s lesson stays exactly as it is, and the new path starts on your next study day. If today has no lesson to study, the path starts today. On your very first study day, before you record any work, you can also choose **Start this path today**: it replaces today’s untouched lesson, and the earlier path keeps its first lesson for later.

Each path keeps its own place. Switching to another path and back later continues where you left off, and studying a lesson in one path doesn’t mark it as studied in another.

The B1 Starter is a two-lesson original pilot: it practises picking out the key points of a conversation and explaining a choice in connected French. It is practice material, not a complete or CEFR-certified B1 course. Its daily reading uses the app’s A2 reading scenes, labelled A2.

### Install a pack someone shares

1. Get the pack file directly from a teacher, course creator or another person you trust, and save it on your device. It is a `.json` file, or a `.zip` file when it includes audio.
2. Open [Lessons → Import pack](#/lessons/import) and choose the file.
3. Read the preview: the pack’s title, author or source, levels, lessons, paths, revision and audio. If it updates a pack you already have and changes the lessons around your place in a path, the preview asks where to continue.
4. Choose **Install pack** (or **Install update**). Then open one of its paths and choose **Use this path from my next study day**.

The pack stays in this browser on this device. **Cancel** leaves everything as it was.

### If the import shows problems

The preview lists each problem and where it is, for example `lessons[2].words[3].fr: this is required.` Nothing is installed, and your existing packs and progress are unchanged. Ask the creator for a corrected copy, or, if you made the pack, fix `pack.json` and choose it again.

### Audio

Listen plays the pack’s own clip of that exact text when there is one, and says whether it is a recording or synthesized. If the pack has no clip for a text, the app uses its built-in clip of exactly the same French when it has one (for example a word such as *le café*). Otherwise you can choose **Use device voice** if your device has a French voice, or study the text without audio. The app never fetches audio from other websites or speech services: a pack’s clips are installed with it, and built-in clips are files on the app’s own site, loaded when you choose Listen, with no setup.

## For creators

### What you need

- A text editor (any editor that saves plain UTF-8 text).
- The versioned template: [course-pack-template-v1.json](course-pack-template-v1.json).
- The worked example, which you can install as it is: [example-pack.json](example-pack.json), or with audio added by the audio tool: [example-pack-with-audio.zip](example-pack-with-audio.zip).

You don’t need to change the app’s code. A teacher, course creator or learner can make a pack.

### Step by step

1. Copy the template and save it as `pack.json` in a new folder.
2. Choose a pack `id` that is yours, for example `lyon-weekend` or `mme-martin-a2`. Never reuse another pack’s ID. Set `revision` to `1`.
3. Fill in the `title`, `summary`, `author` (or `source`), `license` and `goals`, each in English (`en`) and Simplified Chinese (`zh`).
4. Write each lesson: original French words with meanings and examples, a short text, the verbs to practise, and optional self-check prompts with model answers. Mark French inside English or Chinese explanations with braces, like `{pourtant}`, so it is read as French.
5. List the lessons in the order you want in a `path`. A path can also use lessons from another pack with `pack-id/lesson-id`, for example `original/a1-03`.
6. Optional audio: see Audio below. Then package the pack (see Packaging).
7. Check it: open **Lessons → Import pack**, choose your file, read the preview, install it, and try a lesson, including its clips. Everything the lessons need must be in the pack: the app never loads a pack’s audio or text from another site.
8. Share the pack file itself. Don’t share your browser data or progress.

### Pack fields

| Field | Required | What it holds |
|---|---|---|
| `format` | yes | Always `atelier-francais/course-pack` |
| `formatVersion` | yes | `1` — the format this guide describes |
| `id` | yes | Your pack’s stable ID |
| `revision` | yes | Whole number, 1 or more; raise it for every changed copy you share |
| `title` | yes | `{ "en", "zh" }`, up to 120 characters each |
| `summary` | yes | `{ "en", "zh" }`, up to 600 characters each |
| `author` | yes | Your name or organisation, up to 120 characters |
| `source`, `license` | no | Where the material comes from; the terms for sharing it |
| `goals` | yes | 1–8 learning goals, each `{ "en", "zh" }` |
| `lessons` | yes, unless the pack only adds paths | 0–60 lessons |
| `paths` | yes | 1–12 learning paths |
| `media` | no | Audio clips (only in a `.zip`) |

### Lesson fields

| Field | Required | What it holds |
|---|---|---|
| `id` | yes | Stable lesson ID, unique in the pack |
| `level` | yes | `A1`, `A2`, `B1`, `B2`, `C1` or `C2` — used for finding paths, not as an ID |
| `title` | yes | The lesson title in French |
| `topic` | yes | `{ "en", "zh" }` |
| `practises` | yes | What the lesson practises, `{ "en", "zh" }` |
| `number` | no | Lesson number shown in lists; defaults to its position |
| `words` | yes | 1–60 words (see below) |
| `text` | yes | `{ "title", "paragraphs", "audio" }`: 1–20 paragraphs, each a list of sentences `{ "fr", "en", "zh" }`, up to 80 sentences; `audio` (optional) is a clip of the whole text |
| `verbs` | yes | 1–8 verbs from the app’s verb list, for daily verb practice |
| `grammar` | no | Up to 8 of the app’s grammar note IDs |
| `selfCheck` | no | Up to 6 prompts `{ "id", "prompt": { "en", "zh" }, "model": { "fr", "en", "zh" }, "audio" }`; `audio` (optional) is the clip of the model answer |

In the text, mark a lesson word as `[[surface|word-id]]`, for example `J’[[achète|acheter]] du pain.` The reader highlights it and lists it under the text.

### Word fields

| Field | Required | What it holds |
|---|---|---|
| `id` | yes | Stable word ID, unique in the lesson |
| `fr` | yes | The French word, without the article |
| `pos` | yes | `noun`, `verb`, `adj`, `adv`, `interj` or `expr` |
| `gender` | for nouns | `m` or `f` |
| `article` | no | `le`, `la` or `l'` |
| `feminine` | no | Feminine form of an adjective |
| `verb` | no | The app verb ID, so the word links to its conjugation |
| `meaning` | yes | `{ "en", "zh" }` |
| `example` | yes | `{ "fr", "en", "zh", "audio" }`; `audio` (optional) is the clip of the example sentence |
| `tags` | no | Up to 8 tags used by the app’s daily reading |
| `audio` | no | The `id` of a clip in `media` that says the word with its article, for example *la pomme* |

### Path fields

| Field | Required | What it holds |
|---|---|---|
| `id` | yes | Stable path ID, unique in the pack |
| `label` | yes | `{ "en", "zh" }` |
| `summary` | no | `{ "en", "zh" }` |
| `focus` | no | A short goal for the Goal filter, e.g. `{ "en": "Travel", "zh": "旅行" }` |
| `lessons` | yes | 1–120 lesson IDs in order; `pack-id/lesson-id` for another pack’s lesson |

### A pack of paths only

A pack can add new learning paths made entirely of lessons that are already on the learner’s device, from the built-in packs or packs they installed. Leave out `lessons` (or use `[]`) and refer to every lesson as `pack-id/lesson-id`:

```json
{
  "format": "atelier-francais/course-pack",
  "formatVersion": 1,
  "id": "lyon-review",
  "revision": 1,
  "title": { "en": "Lyon review", "zh": "里昂复习" },
  "summary": { "en": "A café lesson, then the Lyon weekend.", "zh": "先学咖啡馆一课，再学里昂周末。" },
  "author": "Mme Martin",
  "goals": [{ "en": "Review before the trip", "zh": "出发前复习" }],
  "paths": [
    { "id": "review", "label": { "en": "Café, then Lyon", "zh": "先咖啡馆，再里昂" }, "lessons": ["original/a1-03", "example-weekend-lyon/ex-01", "example-weekend-lyon/ex-02"] }
  ]
}
```

- The app adds only the paths. The lessons are not copied, and a lesson studied in one path is the same lesson in the other.
- Install the packs it uses first. The preview names any lesson or pack that isn’t on this device, and nothing is installed until every reference is found.
- A pack with no lessons and no paths is refused, because there is nothing to add.
- As with any pack, choosing one of its paths applies from the next study day; today’s lesson stays as it is.

### Exercise types the app supports

| In the pack | What the learner does |
|---|---|
| `words` | Word cards with meaning and example, dictation (or recall without a French voice), the untimed word sprint, saving and search |
| `text` | Reads the text, reveals the marked words’ meanings, shows translations, and marks it read |
| `verbs` | Present-tense conjugation prompts, one form at a time |
| `selfCheck` | Answers in French, then compares with the model answer (not graded or saved) |
| `grammar` | Links to the app’s grammar notes |
| (automatic) | A daily reading built from the app’s scenes and the learner’s words, at the lesson’s level or the nearest level below |

Each study day assigns one lesson from the learner’s daily path: the first words up to their daily goal, verb prompts from the lesson’s verbs, the text, and the daily reading.

### Supported verbs

`parler`, `habiter`, `aimer`, `acheter`, `entrer`, `manger`, `visiter`, `arriver`, `marcher`, `chercher`, `louer`, `jouer`, `regarder`, `ecouter`, `commencer`, `finir`, `choisir`, `reflechir`, `reussir`, `remplir`, `grandir`, `etre`, `avoir`, `aller`, `faire`, `prendre`, `vouloir`, `pouvoir`, `devoir`, `venir`, `partir`, `dormir`, `lire`, `mettre`

### Grammar note IDs

`present-group1`, `present-group2`, `present-group3`, `etre-avoir`, `negation`, `passe-compose`, `gender`, `plural`, `definite`, `indefinite`, `partitive`, `contractions`, `adjective-agreement`, `possessives`, `questions`

### IDs

IDs use 2–48 lowercase letters (a–z), digits and hyphens, and start and end with a letter or digit, for example `market-01`. Keep the same IDs when you revise a pack: the app tracks learners’ places by lesson ID, and saved words by word ID. A new pack can’t use `guide`, `import`, `lesson`, `pack` or `path` as its ID: they name pages of the app’s Lessons section.

### Audio

Audio is optional. Include only material you have the right to share, and never copy textbook pages, publisher recordings or dictionary data.

1. Put the audio files in a folder next to `pack.json`, for example `audio/marche.mp3`.
2. Add an entry to `media` for each file: `id`, `file` (its path in the folder), `kind` (`recording` for a human recording, `synthesized` for generated speech), `speaker` (required for recordings), `source`, `license` and `transcript` (what the clip says).
3. Set `"audio": "<media id>"` on a word, a word’s `example`, the lesson `text`, or a `selfCheck` prompt.

The `transcript` must be exactly the French shown: for a word, with its article (`le marché`, `l’eau`); for a text, every sentence in order. A clip whose transcript differs is not played there, and the import preview warns about it, so a corrected sentence never keeps old audio.

You don’t need to record anything yourself. Where your pack has no clip for a text, the app uses its built-in clip of exactly the same French if it has one. The app’s source code, which isn’t public, includes an audio tool, `scripts/audio/fill_pack.py`, that gives every word, example, text and self-check answer a clip. If you have that source, run it on your finished pack before you share it. It uses the same sources as the app’s own lessons: a native recording from the Shtooka Project’s free word collection when one says exactly the same words, otherwise a synthesized clip made on your computer with Coqui XTTS-v2 and its built-in French voice. Your text is not sent anywhere. Synthesized clips are licensed for **non-commercial use only** under the Coqui Public Model License 1.0.0, and anyone you share them with must get its terms, so the tool only runs with `--agree-cpml` and puts the terms in the `.zip`.

```
python scripts/audio/fill_pack.py my-pack.json --agree-cpml
```

It writes `my-pack-with-audio.zip` with the clips, their `media` entries and an `AUDIO-CREDITS.txt` file, plus `COQUI-CPML-1.0.0.txt` with the licence terms when it adds synthesized clips; your own file is unchanged. Its setup and options are at the top of that file. Listen to the result before you share it. [example-pack-with-audio.zip](example-pack-with-audio.zip) is the example pack after running the tool.

Supported files: MP3, M4A/AAC, OGG/Opus, WAV and WebM audio, up to 5 MB each and 20 MB in total.

### Packaging

- **Without audio:** the pack is the single `pack.json` file. You can rename it, for example `lyon-weekend.json`.
- **With audio:** compress the folder that holds `pack.json` and the audio folder into a `.zip`. On Windows, right-click the folder and choose **Compress to ZIP file** (or **Send to → Compressed (zipped) folder**). On a Mac, right-click it and choose **Compress**. The app finds `pack.json` at the top of the `.zip` or inside its one folder, and ignores the extra files macOS adds.

A `.zip` may contain only `pack.json`, audio files and optional `.txt` or `.md` notes (such as a licence), with plain relative file names.

### Revisions

To share a changed pack, keep its `id`, keep the IDs of unchanged items, and raise `revision`. When a learner imports it:

- A higher revision installs as an update. Today’s lesson and reading never change: each day keeps its own copy of its lesson.
- If the update removes or reorders lessons around a learner’s place in a path, the preview shows it and asks where to continue before anything changes.
- The same revision with different content, or an older revision, is refused.
- A revision can’t remove a lesson that another installed pack’s path uses.

### Limits

| Limit | Value |
|---|---|
| File size | 25 MB (`pack.json` up to 2 MB) |
| Files in a `.zip` | 300 |
| Lessons per pack | 60 |
| Words per lesson | 60 |
| Paths per pack | 12; 120 lessons per path |
| Sentences per text | 80 |
| Self-check prompts per lesson | 6 |
| Audio | 5 MB per clip, 20 MB in total |
| Text length | Titles and labels 120 characters; sentences, meanings and summaries 600; model answers 2,000 |

### Error messages

| Message (shortened) | What to do |
|---|---|
| … isn’t a course pack file | Choose the `.json` or `.zip` pack file |
| This isn’t an Atelier français course pack | Set `"format": "atelier-francais/course-pack"` |
| This pack uses format version … | Use `"formatVersion": 1` |
| This file isn’t valid JSON | Look for a missing comma, quote or bracket near the reported position |
| … this is required | Add the field shown |
| … needs both "en" and "zh" text | Give the English and Simplified Chinese text |
| … isn’t a valid ID | Use lowercase letters, digits and hyphens |
| … is used more than once | Give each lesson, word, path and clip its own ID |
| … isn’t in the app’s verb list | Use a verb from Supported verbs |
| … the marked word … isn’t in this lesson’s words | Fix the `[[…]]` mark in the text, or add the word |
| … no lesson … | Fix the path entry, or add the lesson |
| … needs the pack …, which isn’t on this device | Install that pack first, or remove the entry |
| … no lessons and no paths, so there’s nothing to install | Add lessons, or a path made of lessons already on this device |
| … can’t contain them (audio in a .json) | Package the pack as a `.zip` |
| … the file … isn’t in the pack file | Add the audio file at the path given, or fix `file` |
| … recordings need "speaker", "source" and "license" | Add the rights information |
| Unsafe file path / Files of this type aren’t allowed | Use plain names; include only pack.json, audio and notes |
| The .zip has no pack.json | Put `pack.json` at the top of the folder you compress |
| … belongs to a pack built into the app | Choose your own pack ID |
| … is the name of a page in the app’s Lessons section | Choose a pack ID other than `guide`, `import`, `lesson`, `pack` or `path` |
| … older than the installed revision | Share the newer revision |
| … already installed with different content | Raise `revision` |
| … removes the lesson …, which the path … uses | Keep that lesson in the revision |

Unknown fields are ignored and listed as notes, so a typo in an optional field is easy to spot.

### Rights checklist

- The French text, examples and translations are yours, or you have permission to share them.
- Every recording names the speaker, the source and the licence, and says what it contains.
- No textbook pages, publisher recordings or dictionary data.
- The pack holds no personal data and no browser progress.

<!-- lang: zh -->
# 学习包：使用与制作指南

**学习包**是只包含数据的法语课程文件：单词、短文、要练习的动词和可选的自我检查题，以及一条或多条把课程排好顺序的**学习路径**。应用自带内置学习包，你也可以导入别人分享的学习包。学习包不包含任何代码，也不需要登录或在线商店。安装后的学习包连同音频保存在这个浏览器中，但应用本身没有离线模式：在公开网站上，打开应用和加载各个页面都需要网络连接。

**原生应用：**请参阅单独的[原生学习包制作指南](https://github.com/franklixuefei/atelier-francais-native/blob/main/course-packs/README.md)和 [v1 格式定义](https://github.com/franklixuefei/atelier-francais-native/blob/main/course-packs/course-pack-v1.schema.json)。原生 v1 学习包是纯文本 JSON，必须包含课程；不要假定浏览器学习包可以直接导入。在 `lessons[].text` 中，作者为每个句子提供法语原文（`fr`）、英文译文（`en`）和简体中文译文（`zh`）。`paths[].lessons` 按学习顺序列出课程 ID。每日阅读不是学习包或路径中的字段：原生应用根据级别和符合条件的词汇，使用场景模板在设备上生成文章。如果翻译目录不支持该篇文章，或以前保存的阅读中的引用无法匹配，仍可阅读法语原文，但不会显示翻译开关。

## 学习者

### 使用内置 B1 入门

打开**课程**，选择 **B1 入门**或 **A2 → B1**。你可以马上打开任意一课浏览；浏览不会改变今天的计划。若要每天学习这条路径，选择**从下一个学习日起使用这条路径**。今天的课程完全保持不变，新路径从下一个学习日开始；如果今天没有可学的课程，则今天就开始。在你的第一个学习日，记录任何学习之前，也可以选择**今天开始这条路径**：它会替换今天尚未开始的课程，原来路径的第一课会保留到以后。原来的进度和收藏不会丢失。

每条路径各自记住学习位置。切换到其他路径后再切回来，会从原来的位置继续；在一条路径中学过的课，不会在另一条路径中被标为已学。

B1 入门是两课原创试点：练习找出对话要点，并用连贯的法语说明自己的选择。这是练习材料，不是完整的或经 CEFR 认证的 B1 课程。它的每日阅读使用应用的 A2 阅读场景，并标为 A2。

### 导入他人分享的学习包

1. 从可信的老师、课程创作者或其他人那里直接获取学习包文件，保存到设备上。它是 `.json` 文件；包含音频时是 `.zip` 文件。
2. 打开[课程 → 导入学习包](#/lessons/import)，选择文件。
3. 查看预览：标题、作者或来源、级别、课程、路径、内容版本和音频。如果它更新了你已有的学习包，并改动了你在某条路径中学习位置前后的课程，预览会请你选择从哪里继续。
4. 选择**安装学习包**（或**安装更新**）。然后打开其中一条路径，选择**从下一个学习日起使用这条路径**。

学习包保存在本设备的这个浏览器中。选择**取消**不会改变任何内容。

### 导入时显示问题

预览会列出每个问题及其位置，例如 `lessons[2].words[3].fr：此项必填。` 不会安装任何内容，已有的学习包和进度保持不变。请向制作者索取修正后的文件；如果学习包是你自己做的，修改 `pack.json` 后重新选择即可。

### 音频

学习包自带该段文字的音频时，“听发音”会播放它，并说明是录音还是合成语音。如果学习包没有某段文字的音频，而应用的内置音频中有完全相同的法语（例如单词 *le café*），就会使用内置音频。否则，如果设备有法语语音，你可以选择“使用设备语音”，或者不听音频直接学习文字。应用从不从其他网站或语音服务获取音频：学习包的音频随学习包一起安装；内置音频是应用自身网站上的文件，选择“听发音”时才加载，无需任何设置。

## 制作者

### 需要准备

- 一个文本编辑器（能保存 UTF-8 纯文本即可）。
- 带版本号的模板：[course-pack-template-v1.json](course-pack-template-v1.json)。
- 示例学习包，可以直接安装：[example-pack.json](example-pack.json)；用音频工具加好音频的版本：[example-pack-with-audio.zip](example-pack-with-audio.zip)。

不需要修改应用代码。老师、课程创作者或学习者都可以制作学习包。

### 步骤

1. 复制模板，在新文件夹中另存为 `pack.json`。
2. 为学习包起一个属于你自己的 `id`，例如 `lyon-weekend` 或 `mme-martin-a2`；不要使用其他学习包的 ID。把 `revision` 设为 `1`。
3. 用英文（`en`）和简体中文（`zh`）填写 `title`、`summary`、`author`（或 `source`）、`license` 和 `goals`。
4. 编写每一课：原创的法语单词（含释义和例句）、一篇短文、要练习的动词，以及可选的自我检查题和参考答案。在中英文说明中出现的法语用花括号标出，例如 `{pourtant}`，这样会按法语朗读。
5. 在 `paths` 中按你希望的顺序列出课程。路径也可以用 `pack-id/lesson-id` 引用其他学习包的课程，例如 `original/a1-03`。
6. 可选音频：见下文“音频”。然后打包（见“打包”）。
7. 检查：打开**课程 → 导入学习包**，选择文件，查看预览，安装后试学一课，包括播放音频。课程需要的一切都必须在学习包里：应用从不从其他网站加载学习包的音频或文字。
8. 分享学习包文件本身。不要分享浏览器数据或学习进度。

### 学习包字段

| 字段 | 必填 | 内容 |
|---|---|---|
| `format` | 是 | 固定为 `atelier-francais/course-pack` |
| `formatVersion` | 是 | `1`，即本指南描述的格式 |
| `id` | 是 | 学习包的固定 ID |
| `revision` | 是 | 整数，从 1 开始；每次分享改动后的版本都要提高 |
| `title` | 是 | `{ "en", "zh" }`，每种最多 120 个字符 |
| `summary` | 是 | `{ "en", "zh" }`，每种最多 600 个字符 |
| `author` | 是 | 你的姓名或机构，最多 120 个字符 |
| `source`、`license` | 否 | 材料来源；分享条款 |
| `goals` | 是 | 1–8 个学习目标，每个 `{ "en", "zh" }` |
| `lessons` | 是（只添加路径的学习包除外） | 0–60 课 |
| `paths` | 是 | 1–12 条学习路径 |
| `media` | 否 | 音频片段（只能放在 `.zip` 中） |

### 课程字段

| 字段 | 必填 | 内容 |
|---|---|---|
| `id` | 是 | 课程的固定 ID，在学习包内唯一 |
| `level` | 是 | `A1`、`A2`、`B1`、`B2`、`C1` 或 `C2`，用于查找路径，不是 ID |
| `title` | 是 | 法语课程标题 |
| `topic` | 是 | `{ "en", "zh" }` |
| `practises` | 是 | 本课练习的内容，`{ "en", "zh" }` |
| `number` | 否 | 列表中显示的课号，默认按位置编号 |
| `words` | 是 | 1–60 个单词（见下文） |
| `text` | 是 | `{ "title", "paragraphs", "audio" }`：1–20 段，每段是句子列表 `{ "fr", "en", "zh" }`，最多 80 句；`audio`（可选）是整篇课文的音频 |
| `verbs` | 是 | 1–8 个应用动词表中的动词，用于每日动词练习 |
| `grammar` | 否 | 最多 8 个应用语法笔记 ID |
| `selfCheck` | 否 | 最多 6 道题 `{ "id", "prompt": { "en", "zh" }, "model": { "fr", "en", "zh" }, "audio" }`；`audio`（可选）是参考答案的音频 |

在课文中用 `[[原文|单词 ID]]` 标出本课单词，例如 `J’[[achète|acheter]] du pain.`，阅读时会高亮显示，并列在课文下方。

### 单词字段

| 字段 | 必填 | 内容 |
|---|---|---|
| `id` | 是 | 单词的固定 ID，在本课内唯一 |
| `fr` | 是 | 法语单词，不含冠词 |
| `pos` | 是 | `noun`、`verb`、`adj`、`adv`、`interj` 或 `expr` |
| `gender` | 名词必填 | `m` 或 `f` |
| `article` | 否 | `le`、`la` 或 `l'` |
| `feminine` | 否 | 形容词的阴性形式 |
| `verb` | 否 | 应用中的动词 ID，便于链接到变位 |
| `meaning` | 是 | `{ "en", "zh" }` |
| `example` | 是 | `{ "fr", "en", "zh", "audio" }`；`audio`（可选）是例句的音频 |
| `tags` | 否 | 最多 8 个标签，供应用的每日阅读使用 |
| `audio` | 否 | `media` 中某个音频片段的 `id`，内容是带冠词的单词，例如 *la pomme* |

### 路径字段

| 字段 | 必填 | 内容 |
|---|---|---|
| `id` | 是 | 路径的固定 ID，在学习包内唯一 |
| `label` | 是 | `{ "en", "zh" }` |
| `summary` | 否 | `{ "en", "zh" }` |
| `focus` | 否 | “目标”筛选用的简短目标，例如 `{ "en": "Travel", "zh": "旅行" }` |
| `lessons` | 是 | 按顺序排列的 1–120 个课程 ID；引用其他学习包的课程时写 `pack-id/lesson-id` |

### 只含路径的学习包

学习包可以只添加新的学习路径，路径中的课程全部来自学习者设备上已有的课程（内置学习包或已安装的学习包）。省略 `lessons`（或写成 `[]`），并用 `pack-id/lesson-id` 引用每一课：

```json
{
  "format": "atelier-francais/course-pack",
  "formatVersion": 1,
  "id": "lyon-review",
  "revision": 1,
  "title": { "en": "Lyon review", "zh": "里昂复习" },
  "summary": { "en": "A café lesson, then the Lyon weekend.", "zh": "先学咖啡馆一课，再学里昂周末。" },
  "author": "Mme Martin",
  "goals": [{ "en": "Review before the trip", "zh": "出发前复习" }],
  "paths": [
    { "id": "review", "label": { "en": "Café, then Lyon", "zh": "先咖啡馆，再里昂" }, "lessons": ["original/a1-03", "example-weekend-lyon/ex-01", "example-weekend-lyon/ex-02"] }
  ]
}
```

- 应用只添加路径，不会复制课程；在一条路径中学过的课程，在另一条路径中也是同一课。
- 请先安装它引用的学习包。预览会列出本设备上找不到的课程或学习包；只有所有引用都找到后才会安装。
- 既没有课程也没有路径的学习包会被拒绝，因为没有可添加的内容。
- 和其他学习包一样，选择其中的路径会从下一个学习日开始生效，今天的课程保持不变。

### 应用支持的练习类型

| 学习包中的内容 | 学习者做什么 |
|---|---|
| `words` | 单词卡（含释义和例句）、听写（没有法语语音时为回忆练习）、不计时的单词速配、收藏和搜索 |
| `text` | 阅读课文，显示标出单词的释义，查看翻译，标记为已读 |
| `verbs` | 现在时变位练习，每次一个形式 |
| `selfCheck` | 用法语作答，再对照参考答案（不打分，不保存） |
| `grammar` | 链接到应用的语法笔记 |
| （自动） | 每日阅读：用应用的阅读场景和学习者的单词生成，级别与课程相同，或使用最接近的较低级别 |

每个学习日从学习者的每日路径中安排一课：前若干个单词（按每日目标）、来自本课动词的变位题、课文和每日阅读。

### 支持的动词

`parler`、`habiter`、`aimer`、`acheter`、`entrer`、`manger`、`visiter`、`arriver`、`marcher`、`chercher`、`louer`、`jouer`、`regarder`、`ecouter`、`commencer`、`finir`、`choisir`、`reflechir`、`reussir`、`remplir`、`grandir`、`etre`、`avoir`、`aller`、`faire`、`prendre`、`vouloir`、`pouvoir`、`devoir`、`venir`、`partir`、`dormir`、`lire`、`mettre`

### 语法笔记 ID

`present-group1`、`present-group2`、`present-group3`、`etre-avoir`、`negation`、`passe-compose`、`gender`、`plural`、`definite`、`indefinite`、`partitive`、`contractions`、`adjective-agreement`、`possessives`、`questions`

### ID

ID 由 2–48 个小写字母（a–z）、数字和连字符组成，以字母或数字开头和结尾，例如 `market-01`。修订学习包时请保留原来的 ID：应用按课程 ID 记录学习者在路径中的位置，按单词 ID 记录收藏。新学习包不能使用 `guide`、`import`、`lesson`、`pack` 或 `path` 作为 ID：它们是应用“课程”部分的页面名称。

### 音频

音频是可选的。只加入你有权分享的材料，不要复制课本页面、出版社录音或词典数据。

1. 把音频文件放在 `pack.json` 旁边的文件夹中，例如 `audio/marche.mp3`。
2. 为每个文件在 `media` 中添加一项：`id`、`file`（在文件夹中的路径）、`kind`（真人录音写 `recording`，合成语音写 `synthesized`）、`speaker`（录音必填）、`source`、`license` 和 `transcript`（音频内容）。
3. 在单词、单词的 `example`、课程 `text` 或 `selfCheck` 题目上设置 `"audio": "<音频 id>"`。

`transcript` 必须与显示的法语完全一致：单词要带冠词（`le marché`、`l’eau`）；课文要按顺序包含每一句。转写不一致的音频不会在那里播放，导入预览也会提示，这样改过的句子不会继续配旧音频。

你不需要自己录音。学习包没有某段文字的音频时，如果应用的内置音频中有完全相同的法语，就会使用内置音频。应用的源代码不公开，其中有一个音频工具 `scripts/audio/fill_pack.py`，可以让每个单词、例句、课文和自测答案都有音频。如果你有这份源代码，请在分享前对完成的学习包运行它。它使用与应用内置课程相同的来源：如果 Shtooka 项目的免费单词库中有完全相同的词语，就用母语者录音；否则在你的电脑上用 Coqui XTTS-v2 及其内置法语声音生成合成音频。你的文字不会被发送到任何地方。合成音频依据 Coqui 公共模型许可 1.0.0 **仅限非商业用途**，与他人分享时必须附上许可条款，所以该工具需要加上 `--agree-cpml` 才会运行，并会把条款放进 `.zip`。

```
python scripts/audio/fill_pack.py my-pack.json --agree-cpml
```

它会生成 `my-pack-with-audio.zip`，包含音频、对应的 `media` 条目和 `AUDIO-CREDITS.txt` 署名文件；添加了合成音频时还会包含许可条款 `COQUI-CPML-1.0.0.txt`。你的原文件保持不变。安装和选项见该文件的开头。分享前请先听一遍。[example-pack-with-audio.zip](example-pack-with-audio.zip) 是示例学习包运行该工具后的结果。

支持的文件：MP3、M4A/AAC、OGG/Opus、WAV 和 WebM 音频，每个最大 5 MB，合计最大 20 MB。

### 打包

- **不含音频：**学习包就是单个 `pack.json` 文件，可以改名，例如 `lyon-weekend.json`。
- **含音频：**把包含 `pack.json` 和音频文件夹的文件夹压缩成 `.zip`。Windows：右键单击文件夹，选择**压缩为 ZIP 文件**（或**发送到 → 压缩(zipped)文件夹**）。Mac：右键单击，选择**压缩**。应用会在 `.zip` 最上层或其唯一的文件夹中查找 `pack.json`，并忽略 macOS 额外添加的文件。

`.zip` 中只能包含 `pack.json`、音频文件和可选的 `.txt` 或 `.md` 说明（例如许可说明），文件名使用普通的相对路径。

### 内容版本

分享改动后的学习包时，保留它的 `id` 和未改动项目的 ID，并提高 `revision`。学习者导入时：

- 更高的版本作为更新安装。今天的课程和阅读不会改变：每天都保留自己那一课的副本。
- 如果更新删除或调整了学习者在路径中所在位置前后的课程，预览会说明情况，并在做任何更改之前请学习者选择从哪里继续。
- 内容不同但版本号相同，或版本更旧，都会被拒绝。
- 新版本不能删除其他已安装学习包的路径正在使用的课程。

### 限制

| 项目 | 上限 |
|---|---|
| 文件大小 | 25 MB（`pack.json` 最大 2 MB） |
| `.zip` 中的文件数 | 300 |
| 每个学习包的课程数 | 60 |
| 每课单词数 | 60 |
| 每个学习包的路径数 | 12；每条路径 120 课 |
| 每篇课文句子数 | 80 |
| 每课自我检查题数 | 6 |
| 音频 | 每个 5 MB，合计 20 MB |
| 文本长度 | 标题和名称 120 个字符；句子、释义和简介 600；参考答案 2,000 |

### 错误提示

| 提示（节选） | 处理方法 |
|---|---|
| ……不是学习包文件 | 选择 `.json` 或 `.zip` 学习包文件 |
| 这不是 Atelier français 学习包 | 设置 `"format": "atelier-francais/course-pack"` |
| 这个学习包使用第……版格式 | 使用 `"formatVersion": 1` |
| 这个文件不是有效的 JSON | 在提示的位置附近检查是否缺少逗号、引号或括号 |
| ……此项必填 | 补上提示的字段 |
| ……需要同时提供 "en" 和 "zh" | 同时提供英文和简体中文 |
| ……不是有效的 ID | 使用小写字母、数字和连字符 |
| ……重复使用 | 每课、每个单词、每条路径和每个音频都要有自己的 ID |
| ……不在本应用的动词表中 | 使用“支持的动词”中的动词 |
| ……标出的词……不在本课词汇中 | 修正课文中的 `[[…]]` 标记，或补上这个单词 |
| ……没有课程…… | 修正路径条目，或补上这一课 |
| ……需要学习包……，但本设备上没有 | 先安装那个学习包，或删除这个条目 |
| ……既没有课程也没有路径，没有可安装的内容 | 加入课程，或加入由本设备上已有课程组成的路径 |
| ……无法包含音频（.json 中） | 把学习包打包成 `.zip` |
| ……学习包文件中没有…… | 按提示的路径加入音频文件，或修正 `file` |
| ……录音需要 "speaker"、"source" 和 "license" | 补上版权信息 |
| 不安全的文件路径 / 不允许这种类型的文件 | 使用普通文件名；只放 pack.json、音频和说明 |
| .zip 中没有 pack.json | 把 `pack.json` 放在要压缩的文件夹最上层 |
| ……属于应用内置的学习包 | 使用你自己的学习包 ID |
| ……是应用“课程”部分中某个页面的名称 | 换一个 ID，不要用 `guide`、`import`、`lesson`、`pack` 或 `path` |
| ……比已安装的……版旧 | 分享更新的版本 |
| ……内容与此文件不同 | 提高 `revision` |
| 这一版删除了课程……，而……路径用到了它 | 在新版本中保留这一课 |

未知字段会被忽略，并作为提示列出，便于发现可选字段中的拼写错误。

### 版权检查清单

- 法语课文、例句和翻译是你自己写的，或你已获得分享许可。
- 每段录音都注明录音者、来源和许可，并说明内容。
- 不包含课本页面、出版社录音或词典数据。
- 学习包中没有个人数据，也没有浏览器中的学习进度。
