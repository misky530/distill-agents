# Distill Agents — Architecture

> 本文档反映实际落地的技术实现（Qwen Cloud Hackathon 提交版本）。

## System Architecture

```
Browser
  │
  │  HTTP (synchronous request)
  ▼
Alibaba Cloud ECS (公网 IP)
  │
  ├── nginx (reverse proxy)
  │
  └── Docker container
        │
        └── Next.js 15 (App Router · TypeScript)
              │
              ├── /api/transcribe
              │     │
              │     ├── yt-dlp          ← download audio from Bilibili
              │     ├── ffprobe         ← validate duration (silent-failure guard)
              │     └── SiliconFlow ASR ← cloud transcription (SenseVoiceSmall)
              │                              → transcript string
              │
              └── /api/debate
                    │
                    └── Debate Loop (apps/web/lib/agents/debate-loop.ts)
                          │
                          │  Round N:
                          │  ┌──────────────────────────────────────────┐
                          │  │  Coverage Agent     Structure Agent       │
                          │  │  (qwen-max)         (qwen-plus)           │
                          │  │  Breadth-first       Hierarchy-first      │
                          │  │       │                   │               │
                          │  │       └────────┬──────────┘               │
                          │  │                ▼                          │
                          │  │         Judge Agent (qwen-max)            │
                          │  │         - scores both outputs             │
                          │  │         - delivers structured feedback    │
                          │  │         - identifies specific weakness    │
                          │  └──────────────────────────────────────────┘
                          │
                          │  score delta < threshold?
                          │  ├─ Yes → return winner + full debate trace
                          │  └─ No  → weaker agent revises with feedback
                          │           → next round (max 2 rounds)
                          │
                          └── All LLM calls → Qwen Cloud
                                  API: https://dashscope-intl.aliyuncs.com/compatible-mode/v1
                                  SDK: OpenAI Node.js (OpenAI-compatible)
```

## Deployment Stack

```
Internet
  │
  ▼
Alibaba Cloud ECS (公网 IP)
  │
  ├── nginx      ← TLS termination, reverse proxy to :3000
  │
  └── Docker Compose
        └── web container (Next.js 15, Node.js 20-alpine)
              PORT 3000
```

No Kubernetes, no external queue. Single-container deployment intentionally kept simple for the hackathon scope.

## Agent Roles

| Agent | Model | System prompt identity | Optimization target |
|---|---|---|---|
| Coverage Agent | `qwen-max` | "Knowledge completeness expert" | Recall — never omit key points |
| Structure Agent | `qwen-plus` | "Clarity and hierarchy expert" | Precision — clean, navigable structure |
| Judge Agent | `qwen-max` | "Strict independent reviewer" | Produce actionable per-dimension feedback |

All three models are accessed through the same Qwen Cloud API key. The Coverage Agent and Structure Agent are called in parallel (`Promise.all`) to minimize round latency.

## Debate Loop Logic

```typescript
for round in 1..MAX_ROUNDS:
  [outputA, outputB] = await Promise.all([
    callQwen(promptA, 'qwen-max'),   // Coverage Agent
    callQwen(promptB, 'qwen-plus'),  // Structure Agent
  ])

  verdict = await judgeRound(outputA, outputB)
  // verdict = { winner, scoreA, scoreB, feedbackForA, feedbackForB }

  if abs(scoreA - scoreB) < CONVERGENCE_THRESHOLD or round == MAX_ROUNDS:
    return winner, full_trace
  else:
    // weaker agent gets targeted revision prompt built from judge feedback
    weaker_prompt = buildRevisionPrompt(weaker_output, judge_feedback)
```

Key design decisions:

- **Convergence threshold** (not just max rounds): the loop ends early if the score gap closes, saving latency and tokens on inputs where both agents already agree.
- **Targeted revision, not regeneration**: the losing agent's new prompt includes its previous output plus the judge's specific critique. It is not starting from scratch.
- **Judge output is structured JSON**, not free text: `{ winner, scoreA, scoreB, feedbackForA, feedbackForB, reasoning }`. This makes the feedback machine-readable for building the revision prompt, and human-readable for the UI trace.
- **Stronger agent does not revise**: in each non-converging round, only the weaker agent gets a new prompt. The stronger agent's output from the previous round is carried forward as-is. This prevents quality regression and reduces token cost.

## Transcription Pipeline

```
POST /api/transcribe { url }
  │
  ▼
yt-dlp
  │  --cookies (Bilibili auth)
  │  --force-overwrites --no-continue (prevent stale cache on retry)
  │  format: audio-only first, video+audio fallback on retry
  ▼
ffprobe duration check
  │  duration < 10s → CDN truncation detected → retry (max 3x)
  │  strategy switches on each retry to use a different CDN path
  ▼
SiliconFlow ASR
  │  POST https://api.siliconflow.cn/v1/audio/transcriptions
  │  model: FunAudioLLM/SenseVoiceSmall
  ▼
transcript string → /api/debate
```

## Technology Stack

| Layer | Technology | Notes |
|---|---|---|
| LLM inference | Qwen Cloud (qwen-max, qwen-plus) | OpenAI-compatible API |
| Agent orchestration | Custom TypeScript in `apps/web/lib/agents/` | Embedded in Next.js process |
| ASR | SiliconFlow (SenseVoiceSmall) | Cloud API |
| Video download | yt-dlp + ffprobe | Duration validation + retry |
| Frontend | Next.js 15 (App Router), React, TypeScript | |
| Deployment | Docker Compose | Single container |
| Infrastructure | Alibaba Cloud ECS, nginx | Public IP, TLS via nginx |

## Known Limitations

- Synchronous HTTP: very long videos (45min+) may approach reverse-proxy timeout limits. Async queueing is roadmap.
- Max 2 debate rounds by design: beyond 2 rounds, latency becomes unacceptable for a synchronous request. The architecture supports N rounds; the limit is a configuration constant.
- Bilibili cookie requires manual export on Windows due to DPAPI restrictions on `--cookies-from-browser`.
