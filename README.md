# MJ V9 提示词

给 Midjourney V9 写提示词的插件，可以装进 Claude Code 和 Codex。里面是两个 skill，一次安装、一起更新，直接说需求就会用到对应的那个。

## 包含什么

| skill | 做什么 | 怎么说 |
|---|---|---|
| `mj-character-card` | 一段提示词直出 16:9 三格角色资产卡：正面全身、背面全身、正脸大特写。中英文两版，按设定表反复微调 | “用 MJ 做一张仙侠女主的角色卡” |
| `mj-cinematic-prompts` | 场景图：空场景主图、换角度、换光线。分镜单帧：每个镜头一张图，可以当视频首帧。画幅 16:9 或 21:9，清晰或胶片颗粒由你选 | “用 MJ 出一个裁缝铺的空场景”“把这段剧情拆成分镜，每镜一张” |

常见顺序：先出角色卡，再出场景主图，最后把人物放进场景做分镜。

两个 skill 的规则有几处相反（版式、参数、长度、光线），所以分开放，不混用。只写提示词，不替你提交生成，不处理图片。GPT-image、Nano Banana、即梦的设定卡和场景图用 [character-scene-asset-prompts](https://github.com/pencil102411-cell/character-scene-asset-prompts)。

## 安装

### 装之前：撤掉单独装的旧版

以前单独装过 `mj-character-card` 或 `mj-cinematic-prompts` 的，先把它们从下面的文件夹挪到别处备份，不然同一句话会叫出两个同名 skill：

- Claude Code：`~/.claude/skills/`
- Codex：`~/.codex/skills/`

### Claude Code

```powershell
claude plugin marketplace add pencil102411-cell/mj-v9-prompts
claude plugin install mj-v9-prompts@mj-v9-tools
```

### Codex

```powershell
$codex = (Get-ChildItem "$env:LOCALAPPDATA\OpenAI\Codex\bin" -Filter codex.exe -Recurse | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
& $codex plugin marketplace add pencil102411-cell/mj-v9-prompts
& $codex plugin add mj-v9-prompts@mj-v9-tools
```

装完新开一个会话。要点名调用时，Claude Code 输入 `/mj-v9-prompts:mj-character-card` 或 `/mj-v9-prompts:mj-cinematic-prompts`，Codex 输入 `$mj-character-card` 或 `$mj-cinematic-prompts`。

## 更新

两个 skill 会一起更新，更新后新开会话生效。

Claude Code：

```powershell
claude plugin marketplace update mj-v9-tools
claude plugin update mj-v9-prompts@mj-v9-tools
```

Codex（`$codex` 的找法同上）：

```powershell
& $codex plugin marketplace upgrade mj-v9-tools
& $codex plugin add mj-v9-prompts@mj-v9-tools
```

## 目录

```
plugins/mj-v9-prompts/skills/
├── mj-character-card/      角色资产卡：SKILL.md、模板与词库
└── mj-cinematic-prompts/   场景图与分镜单帧：SKILL.md、场景、分镜、光线质感、V9 参数、示例
```

## 来源和验证边界

**角色资产卡**：方法整理自博主“影核”的视频《MJ V9｜一段提示词出电影角色卡》，词序、中英文差别、长度等数据是博主自述。模板和微调流程是自己写的，排版做过一轮出图验证，词库没有逐条验证。

**场景图与分镜单帧**
- 去油去脏、视频首帧、仙侠奇观来自旧版的实战积累，旧版针对 V8.2。
- `--raw` 和胶片颗粒在一个室内场景上做过同种子对比：`--raw` 没有明显区别；颗粒真实感更强，但有的画面会变糊，所以由用户选。
- 分镜和 Edit Model 的写法还没有完成 V9 出图验证，`--stylize` 是起步值。
- 参考了这些项目的方法，没有复制原文：[mj-asset-master](https://github.com/BCFeng0306/mj-asset-master)、[midjourney-realism](https://github.com/jessemetcalfe/midjourney-realism)、[short-drama-director](https://github.com/UncleWang2088/short-drama-director)、[midjourney-wuxia-environments](https://github.com/2053197099/midjourney-wuxia-environments)、[ai-visual-director](https://github.com/jijiutong/ai-visual-director)、[midjourney-prompt-assistant](https://github.com/leolx0623-art/midjourney-prompt-assistant)。

由原来的 [mj-character-card](https://github.com/pencil102411-cell/mj-character-card) 和 [mj-cinematic-prompts](https://github.com/pencil102411-cell/mj-cinematic-prompts) 合并而来。
