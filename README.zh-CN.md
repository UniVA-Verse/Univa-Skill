# UniVA Skill

用 Codex、Claude Code 等编程智能体生成视频、图片和音频，也可以分析或修改已有素材。项目还带了一个在浏览器里运行的本地视频剪辑台。

[官网](https://univa.online) · [论文](https://arxiv.org/abs/2511.08521) · [基准数据集](https://huggingface.co/datasets/UniVA-Agent/UniVA-Bench) · [排行榜](https://huggingface.co/spaces/UniVA-Agent/UniVA-Leaderboard) · [Discord](https://discord.gg/85GkGW897V) · [MIT 许可证](LICENSE) · [English](README.md)

## 架构

<a href="docs/assets/readme/architecture-film.mp4">
  <img src="docs/assets/readme/architecture-preview.webp" alt="UniVA 架构视频" />
</a>

编程智能体和 Python 后端共用同一套 Skill。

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

点击封面打开视频。[离线示例页](docs/showcase/index.html)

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

在 `.env` 中填入所需的服务密钥，再运行以下命令。

```bash
python scripts/configure_mcp_servers.py
python scripts/preflight_media_runtime.py
```

在编程智能体中打开仓库，让它先读 [`AGENTS.md`](AGENTS.md) 或 [`CLAUDE.md`](CLAUDE.md)。接下来可以直接让它制作短片、分析视频的剪辑方式，或把片段转成水彩动画。

[Codex 指南](skills/agent-integrations/codex-univa-video-ops/SKILL.md) · [Claude Code 指南](skills/agent-integrations/claude-code-univa-video-ops/SKILL.md) · [其他编程智能体](skills/agent-integrations/univa-external-agent-bridge/SKILL.md)

### 本地 Web 剪辑台

安装 Bun，在仓库根目录运行以下命令，再用桌面版 Chrome 打开[项目列表](http://127.0.0.1:3000/projects)。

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

## 开发检查

```bash
bun run lint
bun run check-types
bun run build:local
bun run check:repo
```

`.env` 和生成的 MCP 配置文件仅保存在本机。换机器后运行 `python scripts/configure_mcp_servers.py` 重新生成配置。

## 引用

```bibtex
@misc{guo2026univaskills,
  title        = {{UniVA-Skills}},
  author       = {Guo, Minghui and Liu, Linghao and Fei, Hao},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/univa-agent/univa-skill}
}
```
