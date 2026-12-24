<p align="center">
  <a href="docs/assets/readme/univa-skill-trailer.mp4">
    <img src="docs/assets/readme/univa-skill-trailer.jpg" alt="UniVA-Skill 宣传片" width="800" />
    <br />
    <strong>▶ 观看 UniVA-Skill 宣传片</strong>
  </a> · 2:12
</p>

<h1 align="center">
  <img src="docs/assets/readme/wordmark.svg" alt="UniVA Skill" width="560" />
</h1>

<!-- <p align="center">面向编程智能体的媒体制作框架：从需求、方案审阅到执行与交付</p> -->

<p align="center">
  <a href="https://univa.online">官网</a> ·
  <a href="https://arxiv.org/abs/2511.08521">论文</a> ·
  <a href="README.md">English</a>
</p>

UniVA 将自然语言需求转化为可审阅的制作计划，再通过现有 MCP 媒体工具完成视频、图像和音频的生成、编辑与分析。Codex、Claude Code 和 Python 后端共用技能与工具契约；本地 Web 剪辑台提供素材管理、时间线编辑和 MP4 导出。

你可以用它制作多镜头短片、分析参考视频、提出风格化编辑方案，或完成字幕翻译与配音。**生成和编辑先审阅具体方案，再执行批准的内容。** 媒体生成依赖所选供应商的 API 或相应本地模型；本地手动剪辑与导出无需生成服务密钥。

## 选择使用方式

| 你的目标 | 使用入口 | 所需环境 |
| --- | --- | --- |
| 在 Codex、Claude Code 等智能体中制作或分析媒体 | [编程智能体](#通过编程智能体使用) | Python、FFmpeg、任务所需模型配置；无需启动 Web 或后端 |
| 手动剪辑现有素材并导出 MP4 | [本地 Web 剪辑台](#本地-web-剪辑台) | Bun、支持 WebCodecs 的桌面 Chrome |
| 在剪辑台中通过对话规划和生成素材 | [可选后端](#可选后端) | Web 剪辑台、Python 后端和任务所需服务密钥 |

## 架构

<a href="docs/assets/readme/architecture-film.mp4">
  <img src="docs/assets/readme/architecture-preview.webp" alt="UniVA 架构视频" />
</a>

```text
用户需求 → 技能与偏好加载 → 制作计划 / 分镜 / 编辑提案
         → 验证与人工审阅 → 执行批准的工具请求 → 输出检查与交付记录
```

- **Skills**：`core` 定义工具契约，`creative` 与 `themes` 提供创意约束，`meta` 定义规划、审阅和交付规则。
- **执行层**：直接运行器支持智能体本地调用；Python 后端通过 YAML 工作流管理多阶段任务、会话和暂停恢复。
- **编辑层**：Web 剪辑台支持本地编辑，也可连接后端导入生成结果。

<details>
<summary><strong>仓库目录</strong></summary>

```text
univa-skill/
├── skills/
│   ├── core/                # MCP 工具调用约定
│   ├── creative/            # 创意简报、分镜和声音
│   ├── themes/              # 各类题材和风格指南
│   ├── meta/                # 规划和审阅
│   ├── pipelines/           # 工作流各阶段的执行说明
│   ├── agent-integrations/  # 编程智能体接入指南
│   └── user/                # 用户偏好
├── pipeline_defs/          # YAML 工作流定义
├── univa/                  # Python 运行时和后端
│   └── mcp_tools/           # MCP 工具实现
├── apps/
│   └── web/                 # 本地视频剪辑台
├── packages/               # 共享模块
├── schemas/                # 数据结构定义
├── scripts/                # 运行和检查脚本
└── docs/                   # 配置指南和示例
```

</details>

## 成片示例

点击封面打开视频。[在线观看示例](https://univa-verse.github.io/Univa-Skill/)

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/assets/readme/skill-films/midnight-interrogation.mp4">
        <img src="docs/assets/readme/skill-films/midnight-interrogation.jpg" alt="夜审 · 零点十七" width="100%" />
      </a>
      <br /><strong>夜审 · 零点十七</strong>
    </td>
    <td width="50%" valign="top">
      <a href="docs/assets/readme/skill-films/cyber-hunt.mp4">
        <img src="docs/assets/readme/skill-films/cyber-hunt.jpg" alt="雨夜猎杀 · 赛博追逐" width="100%" />
      </a>
      <br /><strong>雨夜猎杀 · 赛博追逐</strong>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/neon-alley.mp4">
        <img src="docs/assets/readme/skill-films/neon-alley.jpg" alt="雨夜长廊 · 一镜到底" width="100%" />
      </a>
      <br /><strong>雨夜长廊 · 一镜到底</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/snowbound.mp4">
        <img src="docs/assets/readme/skill-films/snowbound.jpg" alt="雪夜孤驿" width="100%" />
      </a>
      <br /><strong>雪夜孤驿</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/confrontation-1147.mp4">
        <img src="docs/assets/readme/skill-films/confrontation-1147.jpg" alt="雨夜对质 · 11:47" width="100%" />
      </a>
      <br /><strong>雨夜对质 · 11:47</strong>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/ink.mp4">
        <img src="docs/assets/readme/skill-films/ink.jpg" alt="一鹤开山" width="100%" />
      </a>
      <br /><strong>一鹤开山</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/story.mp4">
        <img src="docs/assets/readme/skill-films/story.jpg" alt="最后一束光" width="100%" />
      </a>
      <br /><strong>最后一束光</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/product.mp4">
        <img src="docs/assets/readme/skill-films/product.jpg" alt="IOTA ONE" width="100%" />
      </a>
      <br /><strong>IOTA ONE</strong>
    </td>
  </tr>
</table>

<details>
<summary>更多示例</summary>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/tokyo-olympics-promo-with-audio.mp4">
        <img src="docs/assets/readme/olympics.png" alt="体育宣传片" width="100%" />
      </a>
      <br /><strong>体育宣传片</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/stadium-crowd-story.mp4">
        <img src="docs/assets/readme/smooth-crossfade-poster.jpg" alt="体育场观众" width="100%" />
      </a>
      <br /><strong>体育场观众</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/desert-car.mp4">
        <img src="docs/assets/readme/desert.png" alt="沙漠试驾" width="100%" />
      </a>
      <br /><strong>沙漠试驾</strong>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/ev-ad-captioned.mp4">
        <img src="docs/assets/readme/ev-ad-poster.jpg" alt="电动车广告" width="100%" />
      </a>
      <br /><strong>电动车广告</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/anime-fight-captioned.mp4">
        <img src="docs/assets/readme/anime-fight-poster.jpg" alt="动画动作短片" width="100%" />
      </a>
      <br /><strong>动画动作短片</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/editor-basics-demo.mp4">
        <img src="docs/assets/readme/editor-basics-preview.png" alt="Web 剪辑台导出" width="100%" />
      </a>
      <br /><strong>Web 剪辑台导出</strong>
    </td>
  </tr>
</table>

[剪辑操作录屏](docs/assets/readme/editor-basics-workflow.webm)

</details>

示例展示可实现的视觉效果；具体模型、服务可用性与制作结果取决于配置。部分演示配乐使用外部素材，见下方致谢。

[演示素材致谢](docs/assets/readme/skill-films/CREDITS.md)

## 快速开始

### 通过编程智能体使用

安装 Python 3.10+ 和 FFmpeg（含 `ffprobe`）。各平台的安装步骤见[环境配置指南](docs/local-setup-reference.zh-CN.md#快速开始)。

```bash
git clone https://github.com/univa-agent/univa-skill.git
cd univa-skill

python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.runtime.txt

cp .env.example .env
```

按任务配置 `.env`，不必一次启用全部服务。以下以仓库默认供应商为例；切换供应商时，同时检查模型 ID 和 base URL。

| 使用场景 | 配置起点 |
| --- | --- |
| 视频分镜规划、工具内提示词扩展与 API 视频理解 | `LLM_OPENAI_API_KEY`，以及 `config.yaml` 中 `llm` 的模型与 base URL |
| 默认 Ark 图像 / 视频生成与视频编辑 | `ARK_API_KEY`；检查 `IMAGE_GEN_PROVIDER`、`VIDEO_GEN_PROVIDER`、`VIDEO_EDITING_PROVIDER` |
| 独立配乐、音效或语音生成 | `WAVESPEED_API_KEY`；检查 `AUDIO_GEN_PROVIDER` |
| 后端 AI Chat 的规划与执行 | 在媒体工具配置之外，填写 `PLAN_MODEL_*` 和 `ACT_MODEL_*` |

默认视频流程会尝试提供非语音音频；需要独立音频服务时还需其密钥。密钥可以有效，但账号仍未开通所选模型。完整配置项见 [`.env.example`](.env.example)，模型及服务默认值见 [`config.yaml`](univa/config/mcp_tools_config/config.yaml)。

随后生成 MCP 配置并运行预检：

```bash
python scripts/configure_mcp_servers.py
python scripts/preflight_media_runtime.py
```

预检中的 `LOCAL_PASS` 表示本地合并检查通过，`READY_UNTIL_PROVIDER` 表示本地准备就绪、供应商尚未实测。它会检查多个能力，未配置的能力可能显示 `CHECK_FAILED`；请结合报告判断当前任务所需配置。

在编程智能体中打开仓库，让它先读 [`AGENTS.md`](AGENTS.md) 或 [`CLAUDE.md`](CLAUDE.md)。接下来可以直接让它制作短片、分析视频的剪辑方式，或把片段转成水彩动画。

[Codex 指南](skills/agent-integrations/codex-univa-video-ops/SKILL.md) · [Claude Code 指南](skills/agent-integrations/claude-code-univa-video-ops/SKILL.md) · [其他编程智能体](skills/agent-integrations/univa-external-agent-bridge/SKILL.md)

### 第一次任务：先审阅一份短片方案

完成上述配置后，在编程智能体中输入：

```text
请先读取 AGENTS.md。为一个虚构的桌面时钟制作 8 秒产品短片，16:9，
两个镜头，柔和自然光，无旁白。先展示分镜、完整提示词、时长和音频方案，
停在 awaiting_human，等我批准后再生成。
```

1. 智能体读取相关技能，收集相关参考并记录假设与限制，通过直接运行器准备方案。
2. 审阅 `results/` 下本次运行目录中的 `shot_plan.json`、`storyboard_validation.json` 和 `storyboard_review.json`。此时尚未生成视频，但规划可能调用 LLM 并产生费用。
3. 如需修改，先要求更新方案；确认后明确批准所展示的版本，例如“批准这版分镜，按该方案生成”。
4. 智能体通过 `--approved-plan <运行目录>/shot_plan.json` 执行批准方案。完成后查看 `delivery_report.json` 中的状态和输出路径；失败时先查看错误信息。

视频编辑使用 `edit_proposal.json` 和对应审阅文件。图像、音频任务使用等价的媒体方案与审阅记录。纯分析任务无需等待媒体修改审批；直接运行器的用法见上方智能体指南。

### 本地 Web 剪辑台

安装 Bun（工作区声明版本为 `bun@1.2.18`），并克隆本仓库。在仓库根目录运行以下命令，然后用桌面版 Chrome 打开[项目列表](http://127.0.0.1:3000/projects)。

```bash
bun install
bun run --cwd apps/web dev:local
```

剪辑台支持多轨时间线、素材管理、贴纸、滤镜、调色、转场、冻结帧、撤销和重做。字幕可以手动添加，也可以从 SRT 或 VTT 文件导入。项目保存在浏览器的 IndexedDB 中，MP4 通过 WebCodecs 导出，和预览使用相同的画面合成流程。本地剪辑和导出无需 API 密钥。

### 可选后端

配置好上面的 Python 环境后，在另一个终端启动后端服务。随后可以在剪辑台的对话窗口中制定方案、审阅和生成素材，把成片导入时间线。

```bash
source .venv/bin/activate
UNIVA_SERVER_HOST=127.0.0.1 AUTH_ENABLED=false python -m univa.univa_server
```

## 生成与编辑流程

生成或修改素材前，UniVA 会先写出方案，停在 `awaiting_human`。查看提示词和参数，确认后再执行。执行完成后，UniVA 会检查输出文件并写入 `delivery_report.json`。

以视频生成为例，审阅时可查看 `shot_plan.json`、`storyboard_validation.json` 和 `storyboard_review.json`。运行时使用已批准的分镜提示词和参数，之后由 FFmpeg 合成片段，也可用 Remotion 添加标题或字幕。视频默认可包含配乐、环境声和音效。旁白和对白按需添加。

[媒体审阅说明](skills/meta/media-review-gate.md) · [产物记录与费用](skills/meta/artifact-provenance.md)

## 工作流

| 工作流 | 用途 |
| --- | --- |
| [主路由](pipeline_defs/master.yaml) | 根据任务选择已有工作流，或制定执行方案。 |
| [故事短片](pipeline_defs/story-video.yaml) | 写脚本、规划场景、生成素材并合成镜头。 |
| [创意方案](pipeline_defs/creative-proposal.yaml) | 提出几个创意方向，再把选定的方向做成分镜。 |
| [视频编辑](pipeline_defs/video-edit.yaml) | 分析原片、提出改法，按确认后的方案编辑。 |
| [视频分析](pipeline_defs/video-understand.yaml) | 按时间码建立索引，输出分析报告。 |
| [本地化](pipeline_defs/localization.yaml) | 转写语音、翻译字幕，也可配音。 |
| [图像与音频](pipeline_defs/media-atomic.yaml) | 生成或编辑图像，制作配乐、音效和语音。 |

## 技术参考

Skill 和 MCP 工具说明见 [Skill 索引](skills/INDEX.md)。可用的密钥配置项见 [`.env.example`](.env.example)，服务默认配置见 [`config.yaml`](univa/config/mcp_tools_config/config.yaml)。

<details>
<summary>MCP 工具</summary>

| MCP 服务 | 工具说明 | 函数 |
| :--- | :--- | :--- |
| `video_gen` | [`wavespeed-video-gen.md`](skills/core/wavespeed-video-gen.md) · [`ffmpeg-merge.md`](skills/core/ffmpeg-merge.md) · [`remotion-compose.md`](skills/core/remotion-compose.md) | `plan_video_shots`, `text2video_gen`, `image2video_gen`, `frame2frame_video_gen`, `video_extension`, `storyvideo_gen`, `entity2video`, `merge2videos`, `remotion_compose_video` |
| `image_gen` | [`wavespeed-image-gen.md`](skills/core/wavespeed-image-gen.md) | `text2image_generate`, `image2image_generate`, `sequential_image_gen` |
| `video_editing` | [`video-editing.md`](skills/core/video-editing.md) · [`ark-video-reference-upload.md`](skills/core/ark-video-reference-upload.md) | `depth_modify`, `style_transfer`, `repainting`, `pose_reference` |
| `video_understanding` | [`video-understanding.md`](skills/core/video-understanding.md) · [`media-index.md`](skills/core/media-index.md) | `vision2text_gen`, `index_video_media`, `update_video_index_segments`, `search_video_moments`, `get_video_moment` |
| `video_tracking` | [`video-tracking.md`](skills/core/video-tracking.md) | `video_referring_segmentation` |
| `audio_gen` | [`audio-gen.md`](skills/core/audio-gen.md) | `plan_audio_for_video`, `audio_gen`, `speech_gen`, `generate_audio_assets_from_plan`, `mux_audio_timeline` |
| `localization` | [`localization.md`](skills/core/localization.md) | `transcribe_media`, `translate_captions`, `prepare_localized_captions`, `generate_localized_voiceover`, `render_localized_video`, `validate_localized_media` |

</details>

## 能力边界与常见问题

| 情况 | 说明 / 排查方向 |
| --- | --- |
| 已配置，但供应商调用失败 | 检查所选 provider、密钥、模型 ID、base URL、区域、账号权限和额度；预检不验证真实供应商生成 |
| 安装失败或需要本地模型 | Python 声明为 3.10+，依赖兼容性仍取决于平台；`requirements.runtime.txt` 移除了固定的 CUDA/PyTorch 包，本地模型能力需另配兼容环境和权重 |
| 索引成功，但无法按内容搜索 | 当前持久索引搜索已写入的文本；需要可信的带时间码字幕、转写或分析进行补充，不等于开箱即用的语义或视觉检索 |
| 浏览器无法导出 MP4 | 使用支持 WebCodecs 的桌面 Chrome；其他浏览器的编解码支持可能不同 |
| 清理浏览器后项目丢失 | 本地项目和导入素材保存在当前浏览器存储中；清理前保留源文件并导出所需成片 |
| 想部署在线服务 | 本页使用回环地址和本地模式；联网认证模式需要额外配置，见环境配置指南 |

生成时长、分辨率、音频支持与费用由具体工具和供应商决定。Remotion 包装还需要 Node/Bun 依赖及浏览器运行环境，见 [Remotion 契约](skills/core/remotion-compose.md)。

## 开发检查

```bash
bun run lint
bun run check-types
bun run build:local
bun run check:repo
```

`.env` 和生成的 MCP 配置文件仅保存在本机。换机器后运行 `python scripts/configure_mcp_servers.py` 重新生成配置。

## 许可与致谢

仓库包含基于 OpenCut 的 Web 编辑器，前端工作区保留 `@opencut/*` 包名。代码许可见 [LICENSE](LICENSE)，其中保留 OpenCut 的 MIT 许可声明；演示素材的外部音频来源见[素材致谢](docs/assets/readme/skill-films/CREDITS.md)。模型、供应商服务和外部素材遵循各自的使用条款。

## 引用

```bibtex
@misc{guo2026univaskills,
  title        = {{UniVA-Skills}},
  author       = {Guo, Minghui and Liu, Linghao and Fei, Hao},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/UniVA-Verse/univa-skill}
}
@misc{liang2025univauniversalvideoagent,
      title={UniVA: Universal Video Agent towards Open-Source Next-Generation Video Generalist}, 
      author={Zhengyang Liang and Daoan Zhang and Huichi Zhou and Rui Huang and Bobo Li and Yuechen Zhang and Shengqiong Wu and Xiaohan Wang and Jiebo Luo and Lizi Liao and Hao Fei},
      year={2025},
      eprint={2511.08521},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2511.08521}, 
}
```
