# Jarvis — Computer-Vision Home Security in a Personal AI Assistant

> Face recognition, object detection, and a stateful "lockdown" intrusion guard —
> one capability inside a larger local-first, voice-driven, multi-agent assistant.
> Source is private (see [Why no source](#why-no-source)); this repo shows the
> architecture and the system in action.

## What it does

Jarvis watches a room through one or more cameras and decides, autonomously, whether
what it sees is normal:

- **Recognizes faces** it already knows (ArcFace embeddings via InsightFace,
  `buffalo_l` model) and **learns new ones** the owner teaches it after a false alarm.
- **Detects and tracks objects** (YOLOv8n, ONNX runtime, 80 COCO classes) with
  ByteTrack multi-object tracking, flagging threat-classes and unattended objects.
- **Runs an always-on lockdown mode**: alarms on an unrecognized face or
  motion-without-owner, records an intrusion clip, uploads it to Drive, and lets the
  owner classify the event afterward.
- **Compares room snapshots over time** for a lower-key "did anything change" diff,
  independent of the full lockdown pipeline.

This is one module inside Jarvis, a broader personal assistant that also does voice
I/O, multi-agent orchestration, career automation, and OS control — see
[Beyond vision](#beyond-vision) below.

## Architecture

![Architecture diagram: camera feed splits into YOLOv8n object detection + ByteTrack tracking on one side and face crop + ArcFace embedding matching on the other, both feeding a lockdown decision engine that either stands down or triggers siren, recording, Drive upload, and owner notification](docs/architecture.svg)

## In action

![Illustrative mockup of the lockdown alert UI: a bounding box around a generic silhouette labeled "unknown, 0.31 similarity" under a red LOCKDOWN banner](docs/lockdown-mockup.svg)

*This is a stylized mockup, not a live capture — real lockdown events involve the
faces of real housemates and family members, which stay private. It illustrates the
actual detection → decision → alert flow implemented in the code, not a specific
recorded event.*

## Models

| Model | Size | Role |
|---|---|---|
| YOLOv8n (ONNX) | ~12 MB | Object detection, 80 COCO classes |
| InsightFace ArcFace `buffalo_l` | ~300 MB | Face embeddings / recognition |
| ByteTrack (via `supervision`) | — | Multi-object tracking across frames |

## Performance

<!-- Measured on the target machine, not benchmarked in this showcase repo.
     To reproduce: wrap the detection/embedding calls with time.perf_counter()
     and average over ~50 frames. -->

| Stage | Latency (CPU) |
|---|---|
| YOLOv8n inference | *not yet published* |
| ArcFace embedding extraction | *not yet published* |
| End-to-end frame → decision | *not yet published* |

## Beyond vision

Vision is one module in a larger system. Jarvis also:

- Routes every request through a **local-first LLM router** that tries an on-device
  model (Ollama/vLLM) before Anthropic's cloud, and learns per-call-site trust —
  once a local engine proves reliable for a given task, the cloud is dropped from
  that plan.
- Runs a **conversational orchestrator** that spawns specialized sub-agents
  (recruiter, lead-gen, coder) across roughly 40 tool integrations.
- Talks and listens fully offline (Whisper STT, Piper TTS, wake-word detection).
- Automates career workflows — resume scoring/tailoring against a job description,
  ATS keyword scanning — and a lead-gen pipeline (prospect → site → outreach →
  reply tracking).

## Why no source

Jarvis runs against my actual home cameras and the face embeddings of real family
members and housemates, holds live OAuth tokens for my personal Google/Discord/Zoom/
Outlook accounts, and stores personal financial and writing data. The source and data
directories can't be made public without exposing that. This repo shares the
architecture, the models, and the system in action instead.

## Tech

Python · Claude (Anthropic) API · Ollama / vLLM · OpenCV · InsightFace · Ultralytics
YOLOv8 · ONNX Runtime · `supervision` (ByteTrack) · Playwright · asyncio

---
[LinkedIn](https://www.linkedin.com/in/armaan-shivpuri) · [GitHub](https://github.com/ARMINSHIVES) · armaan@shivpuri.com
