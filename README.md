# Colab Alternatives for GPU Transcription

**How do you transcribe ~16 audio-hours a day — every day, unattended — without owning a GPU?**

This repo is a December 2026 pricing-and-fit study of every serious way to run a self-hosted speech-transcription pipeline once Google Colab stops being enough: rentable GPU clouds (RunPod, Vast.ai, Lambda, Paperspace, Lightning AI, Thunder Compute, Kaggle) and hosted transcription APIs (Deepgram, AssemblyAI, Gladia, Speechmatics, OpenAI).

The full write-up is in **[REPORT.md](REPORT.md)** — comparison tables, per-provider traps, and sources for every price.

## The problem

The pipeline under study runs WhisperX `large-v3` + pyannote diarization + ECAPA-TDNN speaker matching against an enrolled-voice library, with custom glossary handling. Recordings run 0.5–3 hours each, live in Google Drive, and arrive in bursts: long quiet stretches, then ~13 hours of audio in 48 hours. At continuous-recording volume that is roughly 16 audio-hours a day, or 30–60 audio-hours in a normal month and 100+ in a peak month. Two requirements are non-negotiable:

1. **Launchable programmatically** — API/CLI/scripted, no manual browser provisioning.
2. **Your own code, unchanged** — enrolled-voice identification is the pipeline's signature step, and almost no hosted API offers it.

## Why Colab failed (it wasn't the price)

Colab Pro is, per GPU-hour, the cheapest option in the entire study — roughly **$0.11/h (T4) to $0.19/h (L4)** at measured burn rates. What failed is the model: a fixed monthly compute-unit allotment that runs out mid-month, units that expire after 90 days, premium GPU tiers that lock out until renewal, no background execution on the base plan, and browser-mediated provisioning. Cheap and capped loses to slightly-less-cheap and scriptable.

## The verdict

| Option | Cost per audio-hour | Normal month (30–60 h) | Peak month (100 h) |
|---|---|---|---|
| **RunPod Pod — RTX A5000 24 GB (Secure Cloud)** | **$0.27** | **~$17–25 all-in** | **~$36 all-in** |
| RunPod Pod — L4 24 GB | $0.69 | ~$30–50 | ~$78 |
| Vast.ai — RTX 4090 (marketplace median) | ~$0.45 | ~$14–27 + bandwidth | ~$45 + bandwidth |
| Speechmatics Standard (hosted API, enrolled ID) | $0.45 base | $14–27 | $45 |
| Gladia Solaria-3 (hosted API, no enrolled ID) | ~$0.18 | ~$5–11 | ~$18 |
| Colab Pro+ (baseline) | ~$0.19 effective (L4) | $49.99 — and still locks you out | $49.99 + lockout risk |

**Primary: RunPod Pods via the REST API.** Per-second billing, no subscription, no minimum, $0 egress, and a 100 GB network volume (~$9/month) holding the environment, models, and voice library. A small controller creates a pod, pulls the recording from Drive with `rclone`, runs the pipeline, pushes transcripts back, and terminates the pod in a `finally` block. Nothing bills between bursts except the volume. Estimated all-in: **~$17–59/month normal, ~$36–107 in a 100-hour peak month.**

**Overflow: Vast.ai** — cheapest raw 4090s and the only provider whose sync tool natively talks to Google Drive, but per-host bandwidth charges and marketplace variability make it a second provider, not the unattended primary.

**Hosted-API escape hatch: Speechmatics Standard** — the *only* self-serve transcription API with true enrolled speaker identification (5–30 s enrollment clips, up to 50 identifiers). Deepgram, AssemblyAI, and Gladia (self-serve) offer anonymous diarization only; AssemblyAI's product literally named "Speaker Identification" is context inference, and the vendor itself states it does not offer enrollment. OpenAI's diarizing model accepts reference clips — and shuts down 26 February 2027. Do not build on it.

## The traps that matter

- **RunPod Serverless defaults kill long jobs:** the default execution timeout is 600 seconds. Raise it (up to 7 days), write results to the volume — `/run` results are retained only ~30 minutes — and bake models into the image so cold-start loading isn't billed against you.
- **Lambda has no pause button:** `sudo shutdown` does not stop billing; only terminate does, and it wipes the disk.
- **Vast.ai storage bills until you *destroy*** the instance, and bandwidth is billed both directions at host-set rates.
- **Paperspace bills per whole hour** — a 20-minute job costs an hour.
- **Gladia trains on your audio by default** on self-serve plans; Speechmatics' headline prices already assume you opted *in* to training. Read the footnote before you read the price.
- **A faster GPU may not help:** at the observed ~1 GPU-hour per audio-hour, the bottleneck is probably diarization/CPU/IO, not raw ASR (faster-whisper alone benchmarks at 15–20× realtime). Profile before buying A100s. Full analysis in the report.

## Scope and method

All prices are December 2026 snapshots from vendor pricing pages and documentation, cited inline in [REPORT.md](REPORT.md). GPU-cloud prices move often — re-check before committing. Modal was evaluated separately and is out of scope. Cost-per-audio-hour figures use the planning figure of 1 GPU-hour per audio-hour at the pipeline's observed pace; if you profile and speed the pipeline up, divide accordingly — the provider ranking barely changes.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026-2027 Nathan Beitelman.
