# UniVA Skill

Create video, images, and audio, or analyze and edit existing footage with Codex, Claude Code, and other coding agents. UniVA also includes a local video editor that runs in your browser.

[Website](https://univa.online) · [Paper](https://arxiv.org/abs/2511.08521) · [Benchmark](https://huggingface.co/datasets/UniVA-Agent/UniVA-Bench) · [Leaderboard](https://huggingface.co/spaces/UniVA-Agent/UniVA-Leaderboard) · [Discord](https://discord.gg/85GkGW897V) · [MIT License](LICENSE) · [简体中文](README.zh-CN.md)

## Architecture

<a href="docs/assets/readme/architecture-film.mp4">
  <img src="docs/assets/readme/architecture-preview.webp" alt="UniVA architecture video" />
</a>

Coding agents and the Python backend share the same skills.

<details>
<summary><strong>Repository structure</strong></summary>

```text
univa-skill/
├── skills/
│   ├── core/                # MCP tool contracts
│   ├── creative/            # Briefs, storyboards, and sound
│   ├── themes/              # Guides by subject and style
│   ├── meta/                # Planning and review
│   ├── pipelines/           # Instructions for each workflow stage
│   ├── agent-integrations/  # Guides for coding agents
│   └── user/                # User preferences
├── pipeline_defs/          # YAML workflow definitions
├── univa/                  # Python runtime and backend
│   └── mcp_tools/           # MCP tool implementations
├── apps/
│   └── web/                 # Local video editor
├── packages/               # Shared packages
├── schemas/                # Data schemas
├── scripts/                # Runners and checks
└── docs/                   # Setup guides and examples
```

</details>

## Examples

Click a thumbnail to open the video. [Offline showcase](docs/showcase/index.html)

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/assets/readme/skill-films/midnight-interrogation.mp4">
        <img src="docs/assets/readme/skill-films/midnight-interrogation.jpg" alt="Midnight Interrogation · 00:17" width="100%" />
      </a>
      <br /><strong>Midnight Interrogation · 00:17</strong>
    </td>
    <td width="50%" valign="top">
      <a href="docs/assets/readme/skill-films/cyber-hunt.mp4">
        <img src="docs/assets/readme/skill-films/cyber-hunt.jpg" alt="Cyber Hunt · Rain &amp; Titanium" width="100%" />
      </a>
      <br /><strong>Cyber Hunt · Rain &amp; Titanium</strong>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/neon-alley.mp4">
        <img src="docs/assets/readme/skill-films/neon-alley.jpg" alt="Neon Alley One-Take" width="100%" />
      </a>
      <br /><strong>Neon Alley One-Take</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/snowbound.mp4">
        <img src="docs/assets/readme/skill-films/snowbound.jpg" alt="The Snowbound Relay" width="100%" />
      </a>
      <br /><strong>The Snowbound Relay</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/confrontation-1147.mp4">
        <img src="docs/assets/readme/skill-films/confrontation-1147.jpg" alt="The Confrontation at 11:47" width="100%" />
      </a>
      <br /><strong>The Confrontation at 11:47</strong>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/ink.mp4">
        <img src="docs/assets/readme/skill-films/ink.jpg" alt="A Crane Opens the Mountains" width="100%" />
      </a>
      <br /><strong>A Crane Opens the Mountains</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/skill-films/story.mp4">
        <img src="docs/assets/readme/skill-films/story.jpg" alt="The Last Light" width="100%" />
      </a>
      <br /><strong>The Last Light</strong>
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
<summary>More examples</summary>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/tokyo-olympics-promo-with-audio.mp4">
        <img src="docs/assets/readme/olympics.png" alt="Sports Promo" width="100%" />
      </a>
      <br /><strong>Sports Promo</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/stadium-crowd-story.mp4">
        <img src="docs/assets/readme/smooth-crossfade-poster.jpg" alt="Stadium Crowd" width="100%" />
      </a>
      <br /><strong>Stadium Crowd</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/desert-car.mp4">
        <img src="docs/assets/readme/desert.png" alt="Desert Drive" width="100%" />
      </a>
      <br /><strong>Desert Drive</strong>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/ev-ad-captioned.mp4">
        <img src="docs/assets/readme/ev-ad-poster.jpg" alt="EV Commercial" width="100%" />
      </a>
      <br /><strong>EV Commercial</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/anime-fight-captioned.mp4">
        <img src="docs/assets/readme/anime-fight-poster.jpg" alt="Anime Action Short" width="100%" />
      </a>
      <br /><strong>Anime Action Short</strong>
    </td>
    <td width="33%" valign="top">
      <a href="docs/assets/readme/editor-basics-demo.mp4">
        <img src="docs/assets/readme/editor-basics-preview.png" alt="Web Studio Export" width="100%" />
      </a>
      <br /><strong>Web Studio Export</strong>
    </td>
  </tr>
</table>

[Editor recording](docs/assets/readme/editor-basics-workflow.webm)

</details>

[Demo credits](docs/assets/readme/skill-films/CREDITS.md)

## Quickstart

### Coding agents

Install Python 3.10+ and FFmpeg (including `ffprobe`). See the [platform setup guide](docs/local-setup-reference.md#quickstart).

```bash
git clone https://github.com/univa-agent/univa-skill.git
cd univa-skill

python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.runtime.txt

cp .env.example .env
```

Add the credentials you need to `.env`, then configure MCP and run the preflight check.

```bash
python scripts/configure_mcp_servers.py
python scripts/preflight_media_runtime.py
```

Open the repository in your coding agent and ask it to read [`AGENTS.md`](AGENTS.md) or [`CLAUDE.md`](CLAUDE.md). You can then ask it to make a short film, analyze how a video is cut, or convert a clip to watercolor animation.

[Codex guide](skills/agent-integrations/codex-univa-video-ops/SKILL.md) · [Claude Code guide](skills/agent-integrations/claude-code-univa-video-ops/SKILL.md) · [Other coding agents](skills/agent-integrations/univa-external-agent-bridge/SKILL.md)

### Local Web Studio

Install Bun and run these commands from the repository root. Open [the project list](http://127.0.0.1:3000/projects) in desktop Chrome.

```bash
bun install
bun run --cwd apps/web dev:local
```

The editor has a multitrack timeline, a media library, stickers, filters, color controls, transitions, freeze frames, and undo and redo. It supports manual captions and SRT/VTT import. Projects are saved in the browser with IndexedDB, and MP4 export uses WebCodecs and the same frame composition as the preview. Local editing and export require no API keys.

### Optional backend for studio chat

After completing the Python setup, start the backend in a second terminal. From the editor, you can then plan, review, and generate media and import the results into the timeline.

```bash
source .venv/bin/activate
UNIVA_SERVER_HOST=127.0.0.1 AUTH_ENABLED=false python -m univa.univa_server
```

## Media review

UniVA writes a plan and pauses at `awaiting_human` before generating or editing media. Review the prompts and parameters, then approve the plan to run it. UniVA verifies the output and records it in `delivery_report.json`.

For video generation, the review files include `shot_plan.json`, `storyboard_validation.json`, and `storyboard_review.json`. The runner uses the approved shot prompts and parameters. FFmpeg assembles the clips, and Remotion can add titles or captions. Videos include music, ambience, or sound effects by default. Voiceover and dialogue are added on request.

[Media review guide](skills/meta/media-review-gate.md) · [Artifact records and costs](skills/meta/artifact-provenance.md)

## Pipelines

| Pipeline | What it does |
| --- | --- |
| [Master router](pipeline_defs/master.yaml) | Selects a pipeline or plans a workflow for the request. |
| [Story video](pipeline_defs/story-video.yaml) | Develops a script, plans scenes, creates assets, and assembles the shots. |
| [Creative proposal](pipeline_defs/creative-proposal.yaml) | Offers creative directions and turns the chosen direction into a storyboard. |
| [Video editing](pipeline_defs/video-edit.yaml) | Analyzes the source, proposes changes, and applies the approved edits. |
| [Video analysis](pipeline_defs/video-understand.yaml) | Indexes footage by timecode and produces a structured report. |
| [Localization](pipeline_defs/localization.yaml) | Transcribes speech, translates subtitles, and can add dubbing. |
| [Image and audio](pipeline_defs/media-atomic.yaml) | Handles image generation and editing, music, sound effects, and speech. |

## Technical reference

See the [skill index](skills/INDEX.md) for the full list of skills and MCP tool contracts. The [`.env.example`](.env.example) file lists the available credentials and [`config.yaml`](univa/config/mcp_tools_config/config.yaml) contains service defaults.

<details>
<summary>MCP tools</summary>

| MCP Server | Tool contracts | Functions |
| :--- | :--- | :--- |
| `video_gen` | [`wavespeed-video-gen.md`](skills/core/wavespeed-video-gen.md) · [`ffmpeg-merge.md`](skills/core/ffmpeg-merge.md) · [`remotion-compose.md`](skills/core/remotion-compose.md) | `plan_video_shots`, `text2video_gen`, `image2video_gen`, `frame2frame_video_gen`, `video_extension`, `storyvideo_gen`, `entity2video`, `merge2videos`, `remotion_compose_video` |
| `image_gen` | [`wavespeed-image-gen.md`](skills/core/wavespeed-image-gen.md) | `text2image_generate`, `image2image_generate`, `sequential_image_gen` |
| `video_editing` | [`video-editing.md`](skills/core/video-editing.md) · [`ark-video-reference-upload.md`](skills/core/ark-video-reference-upload.md) | `depth_modify`, `style_transfer`, `repainting`, `pose_reference` |
| `video_understanding` | [`video-understanding.md`](skills/core/video-understanding.md) · [`media-index.md`](skills/core/media-index.md) | `vision2text_gen`, `index_video_media`, `update_video_index_segments`, `search_video_moments`, `get_video_moment` |
| `video_tracking` | [`video-tracking.md`](skills/core/video-tracking.md) | `video_referring_segmentation` |
| `audio_gen` | [`audio-gen.md`](skills/core/audio-gen.md) | `plan_audio_for_video`, `audio_gen`, `speech_gen`, `generate_audio_assets_from_plan`, `mux_audio_timeline` |
| `localization` | [`localization.md`](skills/core/localization.md) | `transcribe_media`, `translate_captions`, `prepare_localized_captions`, `generate_localized_voiceover`, `render_localized_video`, `validate_localized_media` |

</details>

## Development checks

```bash
bun run lint
bun run check-types
bun run build:local
bun run check:repo
```

Keep `.env` and generated MCP configuration files local. On a new machine, run `python scripts/configure_mcp_servers.py` to recreate the configuration.

## Citation

```bibtex
@misc{guo2026univaskills,
  title        = {{UniVA-Skills}},
  author       = {Guo, Minghui and Liu, Linghao and Fei, Hao},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/univa-agent/univa-skill}
}
```
