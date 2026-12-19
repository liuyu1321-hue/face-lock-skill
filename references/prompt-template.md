> 本文是用户提供的源模板。选表和交付范围以 SKILL.md 与当前用户要求为准；并不要求默认生成三张。
# AI 视频锁脸三表法 · 可复用提示词模板

> 用途：AI 视频生成前，先把人物身份钉死，避免镜头转到侧面 / 俯视 / 仰视时换脸漂移。
> 方法来源：公众号「奇点造物所」《我用Muse做AI视频再也不换脸了！就改了这一步》（2026-12-16）
> 原文链接：https://mp.weixin.qq.com/s/ejA6GdWJKimawUZfMgy6Lg
> 整理日期：2026-12-19

## 一句话原理

单张正脸只给了模型一个角度，其他角度只能靠猜，必然漂移。
生视频前先出齐三张人物参考表（锁脸 / 全身转面 / 发型对照），逐格核对不飘，
再把三表 + 原图一起喂给视频生成。

## 使用流程（四步）

1. **定原图**：选一张最满意的人物正面照作为身份权威参考。
2. **出三表**：把原图 + 下面的主提示词发给图片生成工具，一次出三张参考表。
3. **逐格核对**：放大每一格，盯细节点（小痣、项链、耳钉、发际线、服装纹样）
   在所有角度是否都在原位；哪格飘了只重出那张表，不带病进视频生成。
4. **喂视频**：三表 + 原图一起传入视频生成；条件允许时，把本镜头要用的
   单格视角裁出来、配合原正脸一起传，效果优于只压整张大网格。

## 填空变量（用前替换）

| 变量 | 说明 | 示例 |
|---|---|---|
| `{{人物名}}` | 角色名，仅作标注 | 林晚晴 |
| `{{细节点}}` | 必须锁死的标志性细节，逐项列 | 左眼下泪痣、银色小星星项链、右耳细耳钉 |
| `{{服装补充}}` | 原图看不见部分（背影/裤子/鞋子）的指定；无要求写"保守补全" | 深蓝色直筒牛仔裤、白色运动鞋 |
| `{{发型备选}}` | HAIR-01 的 7 种备选发型；无特殊要求用默认组 | 高马尾、双麻花辫、齐肩短发、低丸子头、半扎发、自然大波浪、黑长直 |
| `{{画风}}` | 与原图一致的媒介/渲染风格 | 写实摄影 / 2.5D 动漫 / 油画 |

---

## 主提示词（一次出齐三表，英文版）

把原图作为参考图上传后，粘贴下面整段（先替换 `{{ }}` 变量）：

```text
Use the uploaded image as the authoritative identity reference for one single
character, "{{人物名}}". Extract every attribute from the reference itself:
facial geometry and proportions, apparent age, skin features and marks, hair,
body proportions, outfit and accessories. Do not predefine or assume gender,
age, ethnicity, hairstyle, body type or clothing beyond what the reference shows.

Rebuild this exact same person as three separate professional character
reference sheets, exactly three high-resolution images, one per sheet, each
arranged in a clean 4x2 grid on a uniform neutral gray background, with even,
soft studio lighting and consistent camera perspective across all panels.
Preserve the visual medium and rendering style of the reference: {{画风}}.

Sheet 1 — FACE-01 (face lock sheet), 8 head-and-shoulders panels:
front view, 3/4 left view, 3/4 right view, left profile, right profile,
smiling front view, looking up, looking down.
The following signature details must stay in exactly the same position in
every panel: {{细节点}}.

Sheet 2 — BODY-01 (full-body turnaround), 8 full-body panels at 0, 45, 90,
135, 180, 225, 270 and 315 degrees, neutral standing pose, same outfit in
every direction. For parts not visible in the reference (back view, trousers,
shoes), follow this specification: {{服装补充}}.

Sheet 3 — HAIR-01 (hairstyle sheet), 8 panels: the original hairstyle plus
these 7 alternatives: {{发型备选}}. Face, outfit and accessories stay
identical; only the hairstyle changes.

Hard constraints for all three sheets:
- Same person, same face, same apparent age, same bone structure and body
  proportions in every single panel.
- Do not beautify, redesign, idealize or reinterpret the character.
- Complete unseen details conservatively and plausibly, never inventively.
- Within each sheet, change only the one controlled variable
  (viewing angle / body direction / hairstyle); everything else stays fixed.
- No identity drift, no face change, no body-shape change, no style shift,
  no extra people, no text, no watermark.
```

## 分表提示词（工具一次只能出一张时用）

### FACE-01 锁脸表

```text
Use the uploaded image as the authoritative identity reference. Create one
character face reference sheet, 4x2 grid, uniform neutral gray background,
even soft studio lighting, consistent camera perspective, same rendering
style as the reference ({{画风}}). Eight head-and-shoulders panels of the
exact same person: front view, 3/4 left, 3/4 right, left profile, right
profile, smiling front, looking up, looking down. Extract all facial
features from the reference; do not beautify or redesign. These signature
details must remain in the identical position in every panel: {{细节点}}.
Same face, same age, same bone structure in all panels. No identity drift,
no extra people, no text, no watermark.
```

### BODY-01 全身转面表

```text
Use the uploaded image as the authoritative identity reference. Create one
full-body turnaround sheet, 4x2 grid, uniform neutral gray background, even
soft studio lighting, consistent camera perspective, same rendering style
as the reference ({{画风}}). Eight full-body panels of the exact same
person at 0, 45, 90, 135, 180, 225, 270 and 315 degrees, neutral standing
pose, identical outfit, hairstyle and accessories in every direction, body
proportions unchanged. For parts not visible in the reference, follow:
{{服装补充}}. No identity drift, no body-shape change, no extra people,
no text, no watermark.
```

### HAIR-01 发型对照表

```text
Use the uploaded image as the authoritative identity reference. Create one
hairstyle reference sheet, 4x2 grid, uniform neutral gray background, even
soft studio lighting, consistent camera perspective, same rendering style
as the reference ({{画风}}). Eight head-and-shoulders panels of the exact
same person with identical face, outfit and accessories; only the hairstyle
changes: panel 1 keeps the original hairstyle, panels 2-8 use:
{{发型备选}}. Do not beautify or redesign the face. These signature details
must stay in place in every panel: {{细节点}}. No identity drift, no extra
people, no text, no watermark.
```

## 验收清单（出表后逐格核对，全过才进视频生成）

- [ ] FACE-01 八格是同一张脸：骨相、眼距、眉形、鼻形、唇形一致
- [ ] 细节点（痣 / 项链 / 耳钉 / 疤痕等）每格都在原位、没多没少
- [ ] 没有被擅自美颜、瘦脸、改年龄感
- [ ] BODY-01 八个方向身高比例一致，服装款式、颜色、纹样不漂移
- [ ] 背影方向发型与服装背面合理，和正面是同一套
- [ ] HAIR-01 只变发型，脸和服装纹丝不动
- [ ] 三张表背景、光线、透视统一，无文字无水印

## 喂视频时的传图策略

- 默认：原图 + FACE-01 + BODY-01（+ 需要换造型时加 HAIR-01）一起传。
- 更优：按本镜头角度，从 FACE-01 / BODY-01 裁出对应单格，
  与原正脸一起传——单格分辨率更高，模型锁得更准。
- 多段拼接时，每段都带同一组参考图，不要只在第一段传。
- 某段仍漂移：先检查该段角度在三表里有没有对应格，
  缺哪格补哪格，而不是反复抽卡。

## 常见坑

- 原图只有半身大头照 → 背影、裤子、鞋子会被保守补全，
  对穿搭有要求必须在 `{{服装补充}}` 里写死。
- 原图本身带强光影 / 滤镜 → 参考表会继承偏差，
  尽量用光线均匀的原图起步。
- 一次出三表时某张不合格 → 只用分表提示词重出那张，
  不要整组重跑。
