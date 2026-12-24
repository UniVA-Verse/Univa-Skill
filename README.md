<p align="center">
  <a href="docs/assets/readme/univa-skill-trailer.mp4">
    <img src="docs/assets/readme/univa-skill-trailer.jpg" alt="UniVA-Skill trailer" width="800" />
    <br />
    <strong>▶ Watch the UniVA-Skill trailer</strong>
  </a> · 2:12
</p>

<h1 align="center">
  <img src="docs/assets/readme/wordmark.svg" alt="UniVA Skill" width="560" />
</h1>

<!-- <p align="center">Film production via coding agents: from request and plan review to execution and delivery</p> -->

<p align="center">
  <a href="https://univa-verse.github.io/Univa-Skill/">Website</a> ·
  <a href="https://arxiv.org/abs/2511.08521">Paper</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

UniVA-skills turns natural-language requests into reviewable production plans, then uses existing MCP media tools to generate, edit, and analyze video, images, and audio. Codex, Claude Code, and the Python backend share skills and tool contracts. A local Web Studio provides media management, timeline editing, and MP4 export.

Use it to make multi-shot films, analyze reference videos, propose style edits, or translate captions and add dubbing. **Review the exact plan before generation or editing, then execute the approved content.** Generation requires the selected provider APIs or corresponding local models; manual local editing and export need no generation API keys.

## Choose your entry point

| Your goal | Entry point | Requirements |
| --- | --- | --- |
| Produce or analyze media in Codex, Claude Code, or another coding agent | [Coding agents](#coding-agents) | Python, FFmpeg, and task-specific model configuration; no Web or backend startup |
| Edit existing media manually and export MP4 | [Local Web Studio](#local-web-studio) | Bun and desktop Chrome with WebCodecs |
| Plan and generate media through studio chat | [Optional backend](#optional-backend-for-studio-chat) | Web Studio, Python backend, and task-specific service credentials |

## Architecture

<a href="docs/assets/readme/architecture-film.mp4">
  <img src="docs/assets/readme/architecture-preview.webp" alt="UniVA architecture video" />
</a>

```text
Request → Skills and preferences → Production plan / storyboard / edit proposal
        → Validation and human review → Approved tool calls → Output checks and delivery records
```

- **Skills**: `core` defines tool contracts; `creative` and `themes` guide creative decisions; `meta` defines planning, review, and delivery rules.
- **Execution**: direct runners support local coding-agent use; the Python backend uses YAML workflows for multi-stage tasks, sessions, and pause/resume.
- **Editing**: Web Studio supports local editing and can connect to the backend to import generated results.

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

Click a thumbnail to open the video. [Watch the showcase](https://univa-verse.github.io/Univa-Skill/)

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

Examples illustrate possible visual results; models, service availability, and output depend on your configuration. Some demo music uses external assets; see the credits below.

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

Configure `.env` for the task you want to try; you do not need to enable every service. The table uses repository provider defaults. When switching providers, also check the model IDs and base URLs.

| Use case | Configuration starting point |
| --- | --- |
| Video shot planning, in-tool prompt expansion, and API video understanding | `LLM_OPENAI_API_KEY`, plus the `llm` model and base URL in `config.yaml` |
| Default Ark image / video generation and video editing | `ARK_API_KEY`; check `IMAGE_GEN_PROVIDER`, `VIDEO_GEN_PROVIDER`, and `VIDEO_EDITING_PROVIDER` |
| Dedicated music, sound effects, or speech generation | `WAVESPEED_API_KEY`; check `AUDIO_GEN_PROVIDER` |
| Backend AI Chat planning and execution | Configure `PLAN_MODEL_*` and `ACT_MODEL_*` in addition to media tool credentials |

The default video workflow attempts to provide non-voice audio; a dedicated audio service requires its credentials. A valid key does not guarantee access to the selected model. See [`.env.example`](.env.example) for variables and [`config.yaml`](univa/config/mcp_tools_config/config.yaml) for model and service defaults.

Then configure MCP and run the preflight check:

```bash
python scripts/configure_mcp_servers.py
python scripts/preflight_media_runtime.py
```

In the preflight report, `LOCAL_PASS` means the local merge check passed; `READY_UNTIL_PROVIDER` means local prerequisites are ready but the provider has not been tested. The check covers several capabilities, so unused ones may show `CHECK_FAILED`; inspect the report for your task's requirements.

Open the repository in your coding agent and ask it to read [`AGENTS.md`](AGENTS.md) or [`CLAUDE.md`](CLAUDE.md). You can then ask it to make a short film, analyze how a video is cut, or convert a clip to watercolor animation.

[Codex guide](skills/agent-integrations/codex-univa-video-ops/SKILL.md) · [Claude Code guide](skills/agent-integrations/claude-code-univa-video-ops/SKILL.md) · [Other coding agents](skills/agent-integrations/univa-external-agent-bridge/SKILL.md)

### First task: review a short-film plan

After setup, enter this request in your coding agent:

```text
Read AGENTS.md first. Plan an 8-second product film for a fictional desktop clock,
16:9, two shots, soft natural light, no voiceover. Show the storyboard, complete
prompts, durations, and audio plan. Stop at awaiting_human for my approval
before generating media.
```

1. The agent loads relevant skills, gathers relevant references, records assumptions and limitations, and prepares a plan using the direct runner.
2. Review `shot_plan.json`, `storyboard_validation.json`, and `storyboard_review.json` in the run directory under `results/`. No video has been generated yet; planning may call an LLM and incur costs.
3. Request revisions if needed. Then explicitly approve the displayed version, for example: “Approve this storyboard; generate according to this plan.”
4. The agent executes it with `--approved-plan <run_dir>/shot_plan.json`. Check `delivery_report.json` for status and output paths; inspect errors if the run fails.

Video edits use `edit_proposal.json` and its review file. Image and audio tasks use equivalent media plans and review records. Analysis alone does not require media-mutation approval. See the agent guides above for direct-runner usage.

### Local Web Studio

Install Bun (the workspace declares `bun@1.2.18`), clone this repository if needed, and run these commands from its root. Open [the project list](http://127.0.0.1:3000/projects) in desktop Chrome.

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

## Limits and troubleshooting

| Situation | Explanation / next check |
| --- | --- |
| Configured provider calls fail | Check provider selection, key, model ID, base URL, region, account permissions, and quota; preflight does not verify actual provider generation |
| Installation fails or local models are needed | Python is declared as 3.10+, but dependency compatibility depends on the platform; `requirements.runtime.txt` removes pinned CUDA/PyTorch packages, and local-model features need compatible dependencies and weights |
| Indexing succeeds but content search is empty | The durable index searches stored text; enrich it with trusted timed captions, transcripts, or analysis. It does not provide semantic or visual retrieval out of the box |
| Browser cannot export MP4 | Use desktop Chrome with WebCodecs; codec support varies across browsers |
| Projects disappear after clearing browser data | Local projects and imported media live in the current browser's storage; retain source files and export required videos before clearing it |
| Deploying an online service | This page uses loopback addresses and local mode; authenticated online mode needs additional setup in the platform guide |

Duration, resolution, audio support, and costs depend on the tool and provider. Remotion packaging also requires Node/Bun dependencies and a browser runtime; see the [Remotion contract](skills/core/remotion-compose.md).

## Development checks

```bash
bun run lint
bun run check-types
bun run build:local
bun run check:repo
```

Keep `.env` and generated MCP configuration files local. On a new machine, run `python scripts/configure_mcp_servers.py` to recreate the configuration.

## License and acknowledgments

The repository includes a Web editor based on OpenCut; frontend workspace packages retain the `@opencut/*` names. See [LICENSE](LICENSE) for the code license and retained OpenCut MIT notice, and [demo credits](docs/assets/readme/skill-films/CREDITS.md) for external audio sources. Models, provider services, and external assets have their own terms.

## Citation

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
