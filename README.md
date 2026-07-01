# Distill Agents — Multi-Agent Knowledge Debate

> 🏆 Built for [Global AI Hackathon Series with Qwen Cloud](https://qwencloud-hackathon.devpost.com/) | Track 3: Agent Society

**Paste a video link or text, watch agents debate, get better knowledge.** Two specialist AI agents generate competing knowledge outputs from the same transcript — then an independent judge agent evaluates both, delivers structured feedback, and the weaker agent revises. The loop continues until outputs converge.

🌐 **Live at [wd-ai.cloud](https://wd-ai.cloud)** | Powered entirely by [Qwen Cloud](https://qwencloud.com)

---

## The Problem

China's 200M+ exam-prep students (考研/考公) routinely face 3-hour lecture videos on Bilibili. Tools like NotebookLM serve YouTube and English content — this audience has nothing equivalent. And more fundamentally: a single LLM pass produces a single perspective. Lecture content is complex enough that different framings — breadth-first vs depth-first, coverage-focused vs structure-focused — genuinely serve different learners differently. The question isn't just "can AI summarize this?" but "which kind of summary is actually better, and how do we know?"

## What it does

Paste a Bilibili video URL (or raw text directly), and Distill Agents:

1. **Transcribes** the video audio automatically via cloud ASR
2. **Deploys two specialist agents** — a Coverage Agent (breadth-first, completeness-focused) and a Structure Agent (depth-first, hierarchy-focused) — which generate competing outputs in parallel
3. **Runs a Judge agent** that scores both outputs on coverage, structure, and faithfulness to the source, then delivers specific, actionable feedback to the weaker agent
4. **Triggers a targeted revision round** — the weaker agent rewrites with the judge's feedback in hand, not from scratch
5. **Converges to a winner** once the score delta drops below a threshold or max rounds are reached
6. **Shows the full debate trace** in the UI — every round, every score, every piece of judge feedback — so users understand *why* the winning output won

All agents run on Qwen Cloud. All inference is on Alibaba Cloud infrastructure.

## Agent Society design

```
┌─────────────────── Agent Society ─────────────────────┐
│                                                        │
│  Coverage Agent          Structure Agent               │
│  (qwen-max)              (qwen-plus)                   │
│  Breadth-first           Hierarchy-first               │
│       │                       │                        │
│       └──────────┬────────────┘                        │
│                  ▼                                     │
│           Judge Agent (qwen-max)                       │
│           Scores both + delivers                       │
│           structured feedback                          │
│                  │                                     │
│         delta < threshold?                             │
│         ├─ Yes → output winner                         │
│         └─ No  → weaker agent revises → repeat        │
└────────────────────────────────────────────────────────┘
```

The key distinction from a simple "compare two LLM outputs" setup: the judge's feedback is **structured and targeted** — it identifies the specific weakness that caused the score gap, and the revision prompt is built around that feedback. The agent isn't regenerating blindly; it's responding to a critique.

## What's new in this hackathon

Everything in this repo was built for the Qwen Cloud hackathon:

- **Multi-agent debate loop** — Coverage Agent and Structure Agent generate in parallel; Judge Agent evaluates, gives targeted feedback, and the loop iterates until convergence (max 2 rounds to stay within timeout budgets)
- **Full Qwen Cloud stack** — all three agent roles use Qwen models via `dashscope-intl.aliyuncs.com`; no other LLM provider
- **Debate trace UI** — every round's outputs, scores, and judge feedback are visible to the user, not just the final result
- **Bilibili ingestion pipeline** — paste a video URL, the system downloads audio (yt-dlp), validates duration via ffprobe, transcribes via SiliconFlow ASR, and feeds the transcript straight into the agent debate

## Architecture

```
Browser
  │  HTTP
  ▼
Next.js 15 (App Router) — Alibaba Cloud ECS
  │
  ├── /api/transcribe
  │     yt-dlp (audio download + duration validation)
  │     → SiliconFlow ASR (SenseVoiceSmall)
  │     → transcript
  │
  └── /api/debate
        ┌──────────────────────────────────────┐
        │           Debate Loop                │
        │  Round N:                            │
        │    Coverage Agent  Structure Agent   │
        │    (qwen-max)      (qwen-plus)       │
        │         └────────────┘              │
        │           Judge Agent               │
        │           (qwen-max)                │
        │     score delta < threshold?        │
        │     ├─ Yes → return winner + trace  │
        │     └─ No  → revision → next round  │
        └──────────────────────────────────────┘
```

Full diagram: [docs/architecture.md](docs/architecture.md)

All LLM inference runs on Qwen Cloud (`https://dashscope-intl.aliyuncs.com/compatible-mode/v1`). The API is OpenAI-compatible — the agent layer uses the OpenAI Node.js SDK pointed at Qwen Cloud endpoints.

## Quick start (local)

```bash
# 1. Clone
git clone https://github.com/misky530/distill-agents.git
cd distill-agents

# 2. Configure environment
cp .env.example .env.local
# Required: QWEN_CLOUD_API_KEY (from qwencloud.com)
# Required: SILICONFLOW_API_KEY (for ASR)
# Optional: BILIBILI_COOKIES_PATH, YT_DLP_PATH, FFMPEG_PATH (for video ingestion)

# 3. Install & run
pnpm install
pnpm --filter web dev
```

> The agent debate works with direct text input without any video tooling configured. Video ingestion requires yt-dlp, ffmpeg, and a Bilibili cookie file.

## Tech stack

| Layer | Technology |
|---|---|
| LLM inference | Qwen Cloud (qwen-max, qwen-plus) via OpenAI-compatible API |
| Agent orchestration | Custom debate loop in `apps/web/lib/agents/` |
| ASR | SiliconFlow cloud API (FunAudioLLM/SenseVoiceSmall) |
| Video ingestion | yt-dlp + ffprobe (duration validation + retry) |
| Frontend | Next.js 15 (App Router), TypeScript |
| Deployment | Docker Compose, Alibaba Cloud ECS, nginx |

## Judging criteria alignment

| Criterion | How this project addresses it |
|---|---|
| Technical depth (30%) | Multi-round agent loop with structured feedback; judge output is parsed JSON with per-dimension scores, not a free-text winner declaration; revision prompts are built from the feedback object, not generic retries |
| Innovation (30%) | Agent Society framing: agents have distinct identities (coverage vs structure), the judge's role is to produce actionable critique, not just a verdict; the convergence threshold creates a genuine stopping condition tied to output quality |
| Problem value (25%) | Real users, real pain: Chinese exam-prep students with 3-hour lecture videos and no equivalent of NotebookLM |
| Presentation (15%) | Debate trace visible in UI; architecture diagram in docs; this README |

## Deployment proof

Backend runs on Alibaba Cloud ECS. See [docs/alibaba-cloud-proof.md](docs/alibaba-cloud-proof.md) for the recorded verification and the relevant `docker-compose.yml` + nginx config.

## Known limitations

- Processing is synchronous HTTP; very long videos (45min+) may approach timeout limits
- Bilibili cookie file requires manual export on Windows (platform restriction — see [docs/EXPERIENCE.md](docs/EXPERIENCE.md))
- Two-round debate loop is intentional for latency reasons; the architecture supports N rounds

## Roadmap

- [ ] SSE progress streaming so users see the debate unfold in real time
- [ ] Third agent role: a "Devil's Advocate" agent whose job is to identify factual gaps in whoever is currently winning
- [ ] Pluggable judge (swap qwen-max judge for a different model via one config change)
- [ ] Async task queue (BullMQ + Redis) for 1h+ video support
- [ ] Semantic cache to skip re-generating outputs for repeated transcripts

## License

MIT — see [LICENSE](LICENSE)
