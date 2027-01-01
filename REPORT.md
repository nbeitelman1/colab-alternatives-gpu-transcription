# Colab Alternatives for a Self-Hosted Batch Speech-Transcription Pipeline
**Researched: 2026-12-31 (all prices are December 2026 snapshots; GPU-cloud prices move often — re-check the vendor pricing page before committing)**

*Published January 2027. This is a workload-and-economics study of public services: all figures are public pricing for public offerings. No account identifiers, credentials, or payment details are included; the workload is described generically (a personal voice-recording pipeline) because the economics — not any specific account — are the subject.*

Workload assumed throughout: WhisperX large-v3 + pyannote diarization + ECAPA-TDNN matching against a personal enrolled-voice library + custom glossary; recordings 0.5–3 h; audio in Google Drive; normal volume 30–60 audio-hours/month, peak month 100+ audio-hours; must launch programmatically and run the user's own code unchanged. Modal excluded per instructions.

---

## Summary

- **Colab is not actually expensive — it is capped and manual.** At user-measured burn rates, Colab Pro's effective price is ~$0.11/GPU-h (T4) to ~$0.19/GPU-h (L4), cheaper per hour than every rental below. What failed is the model: a fixed monthly unit allotment, 90-day unit expiry, no background execution on Pro, no guaranteed GPU, and browser-mediated provisioning. Every Part A alternative fixes those four things and charges more per hour for it.
- **Part A winner: RunPod.** Per-second billing, no subscription, no minimum, $0 egress, a real REST API + CLI, and the cheapest *reliable* suitable cards: RTX A5000 24 GB at **$0.27/h** (Secure Cloud Pod, verified live) and L4 at **$0.69/h**; Serverless Flex 24 GB class at **$0.75/h** scales to zero for bursts. At the pipeline's current observed pace (~1 GPU-h per audio-h), a normal month costs roughly **$8–41 of compute** depending on card, a 100-hour peak month **$27–89**, plus ~$7–18/month for a network volume.
- **Second: Vast.ai** — cheapest raw RTX 4090 (median ~$0.45/h) and the only GPU provider here whose sync tool natively talks to Google Drive, but it is a third-party-host marketplace: per-host bandwidth charges, storage that bills until you *destroy*, and host variability make it a good overflow/peak provider rather than the unattended primary.
- **Part B surprise: the APIs are cost-competitive with renting GPUs at this pipeline's current speed** ($0.17–0.45 per audio-hour, i.e. $5–27/month at normal volume), because they charge per *audio* hour while the self-hosted pipeline currently burns ~1 *GPU* hour per audio hour. But almost none of them can do the pipeline's signature step:
  - **Deepgram, AssemblyAI, Gladia (self-serve): anonymous diarization only — no enrolled-voice identification.** AssemblyAI's product literally named "Speaker Identification" is *not* enrollment; AssemblyAI states it does not offer speaker enrollment or verification.
  - **Speechmatics is the only self-serve API with true enrolled speaker identification** (5–30 s clips, up to 50 identifiers) — but not on its cheapest model; you must use Standard ($0.45/h base) or Enhanced ($0.75/h base).
  - **OpenAI's `gpt-4o-transcribe-diarize` also accepts known-speaker reference clips (max 4 speakers, 2–10 s each) — and it is deprecated, shutting down 26 February 2027, with a 25 MB file cap.** Do not build on it.
  - **Gladia's speaker re-identification exists only on its negotiated Pro contract** (custom price).
  - Mitigation that preserves identity with *any* API: the APIs return diarized segments with timestamps, so ECAPA matching can stay **local on CPU** against the per-speaker audio segments. What you still lose is WhisperX/large-v3 itself, word-level alignment, pyannote (except Gladia, whose diarization is pyannoteAI), and on-device privacy.
- **Cheapest reliable configuration (verdict in full below):** a small controller script driving **RunPod Pods via the REST v2 API** (A5000 or L4 Secure Cloud) + a 100–200 GB network volume holding the environment/models/enrolled library, with `rclone` pulling each recording from Google Drive and pushing transcripts back, terminating the pod in a `finally` block. No subscription, nothing bills while idle except the volume (~$9–18/month). Estimated all-in: **~$17–59/month normal, ~$36–107 in a 100-hour peak month** — versus Colab Pro+ at $49.99/month that still locks you out.

**Correction to the brief's baseline:** December 2026 sources consistently list Colab Pro+ as **600 compute units** for $49.99/month (framed in some sources as Pro's 100 + 500), not 500. Pro at $9.99/100 units and PAYG at $9.99/100 / $49.99/500 match the brief, as does the 90-day expiry.

---

## Findings

### Cost model used for all estimates (read this first)

The mission states a run takes **1–4 hours of wall-clock GPU time for a 0.5–3 h recording** — i.e. the pipeline as-is runs at roughly **1 GPU-hour per audio-hour** (planning figure used below; the implied range is wide). That is far slower than raw ASR benchmarks — RunPod's own Whisper guide measures faster-whisper large-v3 (int8) at 15.5× realtime on an L4 and 19.7× on an RTX 4090, and WhisperX + pyannote diarization is commonly estimated at ~10 minutes per audio-hour on a 4090 — which means the current pipeline's bottleneck is probably *not* raw transcription (likely candidates: pyannote on long files, per-segment ECAPA, CPU alignment, Drive streaming I/O, model reloads per file, or a slow Colab T4). Two consequences:

1. All Part A "cost per audio-hour" figures below use **1 GPU-h per audio-h**. If the pipeline is profiled and sped up, divide accordingly — the *ranking* of providers barely changes.
2. **A faster GPU may not speed this pipeline up proportionally.** An A100 is likely wasted money until the bottleneck is known; a cheap 24 GB card (A5000/L4/3090/4090 class) is the right size. WhisperX large-v3 itself needs only ~10 GB VRAM; 16 GB (T4) is workable, 24 GB is comfortable headroom for diarization alongside it.

Monthly GPU-hour needs at the planning figure: **normal month = 30–60 GPU-h; peak month = 100 GPU-h.**

### Baseline: Google Colab Pro / Pro+

| Item | Figure | Source |
|---|---|---|
| Pro | $9.99/mo, 100 compute units/mo | Colab pricing page as read 19 Dec 2026 |
| Pro+ | $49.99/mo, **600 units/mo** (brief said 500 — see correction above) | Same |
| Pay-as-you-go | $9.99 / 100 units; $49.99 / 500 units, no subscription | Same |
| Unit expiry | **90 days**, all sources of units; non-refundable, non-transferable | Colab pricing FAQ |
| Effective $/GPU-h (user-measured burn, Google publishes none) | T4 ~1.15 CU/h → **~$0.11/h**; L4 ~1.94 CU/h → **~$0.19/h**; A100-40 ~6.73 CU/h → **~$0.67/h** | Live-probed Nov 2026 measurements; consistent with Mar/Jul 2026 measurements (T4 ~1.19, L4 ~1.71, A100-40 ~5.40) |
| What 100 units buys | ~87 T4-h, ~52 L4-h, ~15–19 A100-40-h | Arithmetic from burn rates above |
| Background execution | **Pro+ only** (up to 24 h); Pro requires the browser session | Colab plan comparisons, Dec 2026 |
| Deterioration signal | Since 29 Oct 2026, users on Colab's issue tracker report burn rates up ~20–30% for the same GPUs (e.g. A100 reported at 13.1 CU/h in December); Google has not commented | Fastero re-check, 25 Dec 2026 |

So the peak event (~100 GPU-h) needs ~194 L4-CU — more than Pro's monthly 100, roughly a third of Pro+'s 600 — and when the balance hits zero the account drops to free-tier limits until more units are bought. PAYG top-ups exist on paper, which makes the experienced "locked out until renewal" a provisioning/availability failure rather than a hard product limit — but either way it is the opposite of unattended.

### Part A — Rentable GPU Compute

#### RunPod (Pods and Serverless) — *verified live*

Official pricing page (updated 15 Dec 2026, read live 31 Dec 2026):

| GPU (Pods, Secure Cloud) | VRAM | $/GPU-h |
|---|---|---|
| RTX A5000 | 24 GB | **$0.27** |
| RTX 3090 | 24 GB | $0.50 |
| L4 | 24 GB | $0.69 |
| RTX A6000 | 48 GB | $0.69 |
| RTX 4090 | 24 GB | $0.89 |
| L40S | 48 GB | $1.09 |
| A100 PCIe / SXM | 80 GB | $2.09 / $2.19 |

Community Cloud (third-party hosts, cheaper, no availability guarantee — and RunPod is **no longer accepting new Community Cloud hosts**): 4090 $0.34/h, L4 $0.44/h, A100 $1.19–1.39/h.

**Serverless (Flex workers, per-second, scale to zero):** 16 GB class $0.58/h; **24 GB class (L4/A5000/3090) $0.75/h**; RTX 4090 PRO $1.34/h; A100 $2.99/h. Billing runs from worker start to full stop, *including cold start and model loading*, plus the idle-timeout tail (default 5 s).

- **Billing:** per second, prepaid credits, no minimum, no subscription; pods stop automatically at $0 balance. Pods bill for all *running* time, idle included — your script must terminate them.
- **Storage:** container disk $0.10/GB/mo (erased on stop); volume disk $0.10 running / **$0.20 stopped**; **network volume $0.09/GB/mo** on the current pricing page (the S3-API docs page still says $0.07 — flagging the discrepancy), high-performance $0.14. Network volumes persist independently of pods, attach to Pods and Serverless, and are reachable via an **S3-compatible API without booting a pod**. **No ingress/egress fees.**
- **Programmatic launch:** REST API (build on **REST v2** — v1 stopped working 15 Nov 2026 and the GraphQL API retires in Jan 2027, per Vast's migration docs and RunPod's current docs structure), `runpodctl` CLI, templates/custom Docker images, SSH/Jupyter. This is a first-class API-first surface, well suited to a create → run → terminate controller.
- **Google Drive:** **No native Drive mount, and RunPod Cloud Sync does not support Google Drive** (it supports S3, GCS, Azure Blob, Backblaze B2, Dropbox). RunPod's own migration documentation says to use **`rclone` inside the Pod** for Drive — which works fine (copy in, copy results out; prefer `rclone copy` over mounting for large-file batch work).
- **Session limits:** Pods — none practical (they run until stopped/terminated or balance exhaustion). Serverless — see traps: default **execution timeout is 600 s**.
- **Fit/reputation:** The most "Colab-shaped but scriptable" option; Secure Cloud runs in vetted data centers. Main risks are price churn (rates moved several times in autumn 2026) and Community Cloud capacity.

#### Vast.ai

Marketplace of independent hosts; prices are snapshots, not a rate card (public-offer snapshots, 13–31 Dec 2026):

| GPU | On-demand typical | Notes |
|---|---|---|
| RTX 4090 24 GB | **~$0.45–0.47/h median** (offers from ~$0.27–0.37) | Interruptible ~$0.39/h — do not use for 1–4 h jobs |
| RTX 3090 24 GB | ~$0.29/h median (Oct snapshot) | |
| A100 80 GB | from ~$0.83–0.86/h | |

- **Billing:** per second, prepaid. **Storage charges begin at creation and continue while an instance is stopped; only *destroying* the instance stops all charges.** **Bandwidth is billed per GB in both directions at host-set rates** (`inet_up_cost`/`inet_down_cost` in each offer) — pulling models/datasets and pushing results is not free, unlike RunPod/Lambda.
- **Programmatic launch:** arguably the best CLI in this set — `vastai search offers 'gpu_name=RTX_4090 verified=true reliability>=0.99 …'`, `vastai create instance <offer> --image … --onstart-cmd …`, plus REST API and Python SDK. The docs themselves warn: if an instance lands in `exited`/`unknown`/`offline` it will never reach `running`, and a naive poll loop will loop forever **while disk charges accrue** — your controller needs a timeout-and-destroy branch.
- **Google Drive:** the standout — **Vast Cloud Sync natively connects Google Drive** (per RunPod's own migration comparison), plus `vastai copy`/scp.
- **Session limits:** each offer carries a host-set max duration (7–14 days typical in live listings; some much longer) — irrelevant at 1–4 h per job, but check the offer.
- **Fit/reputation:** cheapest raw compute and best Drive story, but you are renting a stranger's machine: performance, network speed, and reliability vary by host. Mitigate with verified hosts, reliability ≥99%, on-demand (not interruptible), and a destroy-on-failure controller. Personal recordings on arbitrary third-party hosts is also a privacy posture change vs. a data-center cloud.

#### Lambda Cloud

Fixed rate card (official pricing page as read 17–18 Dec 2026), per-minute billing, **$0 ingress/egress**, plus tax:

| GPU | VRAM | $/GPU-h |
|---|---|---|
| Quadro RTX 6000 | 24 GB | $0.69 |
| RTX A6000 | 48 GB | $1.09 |
| A10 | 24 GB | $1.29 |
| A100 (PCIe or SXM) | 40 GB | $1.99 |
| H100 PCIe / SXM | 80 GB | $3.79 / $4.89 |

No T4/L4/3090/4090 — the cheapest suitable cards are the $0.69 RTX 6000 and $1.29 A10, so Lambda is mid-priced for this workload despite its premium reputation.

- **Programmatic launch:** clean REST API (`POST /instance-operations/launch` / `terminate`, capacity discovery via instance-types endpoint), SSH, cloud-init `user_data`. Very automatable.
- **The trap that defines Lambda: there is no stop/pause.** Instances can only be launched, restarted, or terminated; **`sudo shutdown` does not stop billing**; termination wipes the local SSD. Persistent filesystems are region-locked NFS, **attachable only at launch**, and bill **~$0.20/GiB/mo even while unmounted** until deleted.
- **Google Drive:** no native support; `rclone` on the VM works.
- **Fit/reputation:** the most "serious cloud" feel (own data centers, Lambda Stack image, no marketplace risk), but popular single-GPU types frequently sell out by region, and a forgotten instance is an unbounded bill (a forgotten H100 weekend ≈ $303 at $4.89/h). For a spiky 30–100 GPU-h/month workload it costs 2–5× RunPod for no functional gain.

#### Paperspace Gradient (DigitalOcean)

Rate card (Dec 2026 reads of DigitalOcean's Paperspace pricing): A4000 16 GB $0.76/h, A5000 $1.38/h, A6000 $1.89/h, A100 $3.09/h, A100-80G $3.18/h, H100 $5.95/h — **all billed per hour** (a 20-minute job costs a full hour), on top of Gradient plans (Free / Pro $8/mo / Growth $39/mo) that gate which notebook machines you may use.

- **Programmatic launch:** CLI, REST API and Terraform exist, and Notebooks have configurable auto-shutdown (1 h–1 week; free machines capped at 6 h) — genuinely useful. But the legacy Gradient/Core APIs were retired in May 2024 in favour of a new API, the product has visibly drifted since the DigitalOcean acquisition (a second, separate GPU Droplets product is sold alongside it), free-tier GPU is a 2015-era M4000 8 GB, and **Machines' disks keep billing while the machine is off**.
- **Google Drive:** no native mount; upload or `rclone`.
- **Verdict within Part A:** most expensive suitable compute, coarsest billing granularity, and platform-drift risk. Only interesting if you specifically want its notebook UX — which is what you're leaving Colab to escape.

#### Lightning AI

Credit-metered (1 credit = $1), **billed per second**: T4 16 GB **$0.55/h**, L4 24 GB **$0.79/h**, A100-40 $2.19/h, H100 $5.45/h (lowest listed prices; some GPUs show multiple listings at different prices). Plans: Free ($0, starter credits), Pro $50/mo monthly or $20/mo billed annually, Teams $140/mo or $119 annual. **Purchased credits expire after 12 months.** Sleeping Studios cost $0; Studios auto-sleep after ~10 min inactivity.

- **Programmatic launch: genuinely good, and the most "batch-native" after RunPod Serverless.** Lightning has a real **Jobs** product — `lightning job run --machine T4/L4/… --command "python …"` via CLI, or `lightning_sdk.Job.run(...)` in Python — running either a Docker image or a snapshot of a Studio, **terminating when the command finishes**. That is exactly this pipeline's shape, with no terminate-it-yourself discipline required.
- **Session limits:** on the Free plan, A100/H100/H200 *Studio* sessions are capped at **4 hours** (T4/L4/L40S unlimited) — a 4-hour cap is a hard edge for 1–4 h runs; whether the same cap binds paid Jobs was not clearly documented in the sources read (see Could not verify).
- **Google Drive:** no native mount; use a Studio data connection / S3-style path mapping or `rclone` in the job.
- **Reputation note:** in October 2026 Lightning disclosed a security incident in which customer credentials were compromised and Studio access was temporarily revoked (restored progressively through November; clusters/managed K8s unaffected). Also, its pricing page and docs disagreed with each other on free credits, free GPU hours (50 vs 80) and storage caps during Nov–Dec 2026, and GPU rates were repriced three times Sep–Nov 2026 (e.g. T4 $0.19 → $0.55). Powerful tooling, noisy platform.

#### Other serious contenders

- **Thunder Compute** — A6000 $0.35/h, **A100 80 GB $1.09/h**, H100 $3.20/h, per-minute billing, no egress fee (Oct–Nov 2026 reads of its pricing page). US-only, tiny catalog (no 4090 in the Dec 25 read), CLI/VS Code-centric, and some December trackers already show higher A100 prices ($1.49) — worth a trial as a second source for A100-class work, not yet a primary for an unattended pipeline.
- **DigitalOcean GPU Droplets** — mentioned only to disambiguate from Paperspace: fixed plans, per-second billing with a 5-minute minimum, RTX 4000 Ada 20 GB at $0.76/h (Oct 2026 read); **powered-off Droplets still bill until destroyed.**

#### Kaggle — the $0 baseline

- **Free:** T4 ×2 (2 × 16 GB) — the P100 option was retired 15 Sep 2026. **~30 GPU-hours/week** (sometimes more), **sessions up to 12 h**, 20 GB of saved output, background "Save & Run All" execution, and notebooks can be pushed and run programmatically via the Kaggle API.
- Fit: WhisperX uses one GPU, so T4 ×2 doesn't double throughput, but a 16 GB T4 fits large-v3 and a 12 h session swallows any single 1–4 h run. ~120 GPU-h/month of quota would, on paper, cover even a peak month — in practice there is no availability guarantee, queueing happens, output storage is small, and Drive access is via API/`rclone` plumbing rather than a mount. **A legitimate free overflow valve, not a primary unattended pipeline.**

#### Part A comparison table

Costs use the planning figure **1 GPU-h per audio-hour**; "Normal" = 30–60 GPU-h/month, "Peak" = 100 GPU-h/month. Storage/egress extras noted separately. All prices Dec 2026, USD.

| Provider / config | GPU (VRAM) | $/GPU-h | Billing | Est. $/audio-h | Normal month | Peak month (100 h) | Programmatic launch | Google Drive |
|---|---|---|---|---|---|---|---|---|
| **Colab Pro (baseline)** | T4 16 GB / L4 24 GB | ~$0.11 / ~$0.19 effective | Monthly CU allotment, 90-day expiry | ~$0.11–0.19 | $9.99 (100 CU ≈ 52 L4-h) | Pro+ $49.99 (600 CU) + lockout risk | ❌ Browser-mediated; background only on Pro+ | ✅ Native mount |
| **Kaggle (free)** | T4 ×2 (16 GB ea.) | $0 | 30 GPU-h/week quota, 12 h sessions | $0 | $0 | $0 (quota-bound) | ⚠️ API push/run notebooks | ❌ rclone/API plumbing |
| **RunPod Pod — Secure** | RTX A5000 24 GB | **$0.27** | Per second, prepaid, no minimum | $0.27 | **$8–16** | **$27** | ✅ REST v2 + CLI | ❌ rclone in pod (Cloud Sync lacks Drive) |
| RunPod Pod — Secure | L4 24 GB | $0.69 | Per second | $0.69 | $21–41 | $69 | ✅ | ❌ rclone |
| RunPod Pod — Community | RTX 4090 24 GB | $0.34 | Per second | $0.34 | $10–20 | $34 | ✅ | ❌ rclone |
| RunPod Serverless Flex | 24 GB class (L4/A5000/3090) | $0.75 | Per second, scale-to-zero, cold start billed | $0.75 | $23–45 | $75 | ✅ Endpoint API (`/run`) | ❌ Volume + rclone/S3 API |
| RunPod Serverless Flex | RTX 4090 PRO 24 GB | $1.34 | Per second | $1.34 | $40–80 | $134 | ✅ | ❌ |
| **Vast.ai** | RTX 4090 24 GB | **~$0.45 median** | Per second, marketplace | ~$0.45 | ~$14–27 | ~$45 | ✅ Excellent CLI/API/SDK | ✅ **Cloud Sync supports Drive** |
| Vast.ai | A100 80 GB | from ~$0.85 | Per second | ~$0.85 | ~$26–51 | ~$85 | ✅ | ✅ |
| Lambda Cloud | RTX 6000 24 GB / A10 24 GB | $0.69 / $1.29 | Per minute, **no pause** | $0.69–1.29 | $21–77 | $69–129 | ✅ REST API | ❌ rclone |
| Lambda Cloud | A100 40 GB | $1.99 | Per minute | $1.99 | $60–119 | $199 | ✅ | ❌ |
| Paperspace | A4000 16 GB | $0.76 | **Per hour** (rounding) + plan $0–39/mo | ≥$0.76 | ≥$23–46 + plan | ≥$76 + plan | ✅ CLI/API/Terraform | ❌ Upload/rclone |
| Paperspace | A100 40 GB | $3.09 | Per hour + plan | ≥$3.09 | ≥$93–185 + plan | ≥$309 + plan | ✅ | ❌ |
| Lightning AI | T4 16 GB / L4 24 GB | $0.55 / $0.79 | Per second, credits expire 12 mo | $0.55–0.79 | $17–47 (+ plan if needed) | $55–79 | ✅ **Jobs CLI/SDK** | ❌ Data connections/rclone |
| Thunder Compute | A6000 48 GB / A100 80 GB | $0.35 / $1.09 | Per minute | $0.35–1.09 | $11–65 | $35–109 | ⚠️ CLI-centric | ❌ rclone |

Add to RunPod/Vast rows: persistent storage — RunPod network volume ≈ **$9/100 GB/mo** (at the current $0.09 rate); Vast storage is bundled into each offer's disk charge and bills until destroy. Add to Vast: per-host bandwidth charges both ways. Lambda filesystem, if used: ~$0.20/GiB/mo.

### Part B — Hosted Transcription APIs

#### The speaker-identification question, answered plainly

The pipeline's ECAPA step is **enrolled-voice identification**: match each diarized speaker against a stored library of known voices, across recordings. That is a different capability from diarization (anonymous "Speaker 0/1" within one file), and vendors' marketing blurs it. Verified position, Dec 2026:

| Service | Enrolled-voice identification? |
|---|---|
| Deepgram | **No.** Diarization is acoustic clustering, scoped to the request; no enrollment, no cross-file identity. |
| AssemblyAI | **No — despite the product name.** Its "Speaker Identification" infers names/roles from conversational context and any participant list you supply. AssemblyAI's own explainer: *"AssemblyAI does not offer speaker enrollment or speaker verification."* |
| Gladia | **Not on self-serve.** Speaker re-identification is listed on the pricing page under **Pro only, custom pricing** (negotiated contract). |
| Speechmatics | **Yes — the only self-serve one.** Enroll from 5–30 s solo clips, generate speaker identifiers, pass up to 50 per job; works in Batch and Realtime. **Not supported on Melia 1 or Oak 1** — requires Standard or Enhanced. Identifiers are model-specific (regenerate on model updates) and account-scoped. |
| OpenAI | **Yes, but dying.** `gpt-4o-transcribe-diarize` accepts up to 4 known speakers with 2–10 s reference clips per request. The model is **deprecated and shuts down 26 Feb 2027**; its named replacement `gpt-transcribe` has no documented diarization/speaker-label support. |

**What is lost by switching to each API** is stated per service below. One general mitigation applies to all of them: every API here returns diarized segments with timestamps, so you can **keep ECAPA matching local (CPU is enough for embedding extraction/matching)** — feed it the audio spans the API attributed to each speaker. Identity is then preserved even with Deepgram/AssemblyAI/Gladia; what you cannot recover is the rest of the self-hosted stack (see "lost" rows).

#### Deepgram

- **Price (verified live, deepgram.com/pricing, 31 Dec 2026):** Nova-3 Monolingual **pre-recorded $0.0043/min = $0.258/audio-h**; streaming is a promo $0.0048/min (list $0.0077; promo reported to run to 13 Feb 2027). **Diarization: included on pre-recorded**; +$0.0020/min ($0.12/h) on streaming. **Keyterm Prompting (its glossary mechanism): +$0.0013/min = $0.078/h.** → **Pre-recorded + diarization + keyterms ≈ $0.34/audio-h.** Billed per second of audio, no minimums; $200 free credit that does not expire; the cheaper Growth tier is a **$4,000+/year prepaid** commitment — irrelevant at this volume.
- **Diarization:** per-word speaker integers + `speaker_confidence` on batch (v2 diarizer; v1 on streaming); no speaker-count hint parameter; labels meaningless across files.
- **Glossary:** Keyterm Prompting boosts specified terms; that is the whole custom-vocabulary story.
- **Lost by switching:** enrolled identification (unless you keep ECAPA local as above), WhisperX large-v3 and its word-level alignment, pyannote diarization behaviour, and data locality — personal recordings go to a third party (mitigations: EU endpoint, `mip_opt_out`).

#### AssemblyAI

- **Price (verified live pricing page + Dec 2026 add-on reads):** flagship **AssemblyAI-STT-3.7 pre-recorded $0.21/h**; Universal-2 $0.15/h. Add-ons (pre-recorded): **diarization +$0.02/h**, **keyterms prompting +$0.05/h** on STT-3.7 (included on Universal-2), contextual "speaker identification" +$0.02/h (low effort) / +$0.10/h (medium). → **$0.28/audio-h** (STT-3.7 with diarization + keyterms) or **$0.17/audio-h** (Universal-2 with diarization, keyterms included). Prorated to the second; new accounts get $50 credit.
- **Diarization:** vendor-reported DER 10.7% on pre-recorded audio (its own launch measurements — best claimed figure in this set, treat as vendor marketing until tested on your audio); labels A/B/C per file.
- **Glossary:** Keyterms prompting (up to 1,000 words on STT-3.7) plus custom spelling.
- **Lost by switching:** enrolled identification — its "identification" guesses names from context (names spoken in the recording, a participant list you pass), which will silently produce plausible-but-wrong names for recurring personal speakers who are never named aloud; WhisperX/pyannote stack; data locality.

#### Gladia

- **Price (verified live, gladia.io/pricing, 31 Dec 2026):** async **Solaria-3 €0.17/audio-h** (0–100 h band; €0.16/h at 100–500 h), **Solaria-1 €0.28/h** (100+ languages, code-switching). Gladia's own USD equivalents: ~$0.18 / ~$0.30. **Diarization included on async; custom vocabulary included.** €50 free credit (valid 1 year); top-up credits never expire; prepaid wallet with optional auto-top-up.
- **Diarization:** the closest to the current pipeline — async diarization is **pyannoteAI (Precision-2)**; Gladia cites 16.6% DER on DIHARD III. Live diarization is a +€0.11/h add-on and capped at 8 speakers; async has no such stated cap.
- **Glossary:** custom vocabulary included in every request.
- **Privacy trap:** on Free/Self-serve, **model training on your audio is ON by default** (opt-out available in settings, applies going forward). For personal recordings, opt out before the first job.
- **Lost by switching:** self-serve enrolled identification (re-identification is Pro-contract-only, custom price — although Gladia publishes a build-it-yourself re-ID architecture, which is essentially "keep doing ECAPA-style matching yourself"); WhisperX large-v3 (Solaria is a different ASR model); EUR billing.

#### Speechmatics

- **Price (verified live, speechmatics.com/pricing, 31 Dec 2026) — read the footnote:** the headline rates **already include a 33% discount for opting in to let Speechmatics train on your audio/transcripts**: Melia 1 $0.16/h, Standard $0.30/h, Enhanced $0.50/h, Oak 1 $0.20/h. **Base rates with training OFF (the default) are Melia $0.24/h, Standard $0.45/h, Enhanced $0.75/h, Oak $0.30/h.** Diarization and custom dictionary are included on all models. Credits: sign-up/pack/annual credits last 12 months; **monthly-subscription credits last only 2 months**; $100 sign-up credit.
- **The enrolled-identification configuration:** speaker identification is **not supported on Melia 1 or Oak 1**, so the comparable-to-current-pipeline price is **Standard at $0.45/h base ($0.30 with training opt-in)** or Enhanced at $0.75/h ($0.50). Enrollment: diarized transcription of a 5–30 s solo clip → stored speaker identifier → pass identifiers (max 50/session) with your labels on later jobs. Identifiers break when the underlying model is updated and must be regenerated — an operational chore the ECAPA library doesn't have.
- **Diarization/glossary:** diarization included (per-word labels, `max_speakers`, `speaker_sensitivity` tuning); custom dictionary included.
- **Data handling:** if not opted into training, pre-recorded data auto-deletes after 7 days; on-prem/on-device deployment exists on Enterprise.
- **Lost by switching:** WhisperX/pyannote; your existing ECAPA library does not transfer (you must re-enroll everyone into Speechmatics' proprietary identifiers, and re-enroll again on model updates); per-file consistency depends on their matcher, not your thresholds.

#### OpenAI transcription

- **Price:** `gpt-transcribe` (the current recommended file model) **$0.0045/min = $0.27/h** — but no diarization or speaker labels are documented for it. `whisper-1` $0.006/min = $0.36/h. **`gpt-4o-transcribe-diarize` ~$0.006/min ≈ $0.36/h** (token-billed; the per-minute figure is OpenAI's estimate) — the only one with speaker labels and known-speaker references (≤4 speakers, 2–10 s clips).
- **Fatal traps for this workload:** (1) `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe` and **`gpt-4o-transcribe-diarize` all shut down on 26 February 2027**; (2) **25 MB file cap** — a 0.5–3 h recording must be compressed/chunked (`chunking_strategy` is mandatory over 30 s), and chunking degrades diarization continuity; (3) the diarize model **does not support prompts**, so there is no glossary mechanism on the one model that diarizes.
- **Lost by switching:** everything, on a deadline. Not a candidate; listed for completeness.

#### Part B comparison table

"With diarization + glossary" is the like-for-like configuration. EUR converted at Gladia's own published USD equivalents. Normal = 30–60 audio-h/mo; Peak = 100 audio-h/mo.

| Service / config | $/audio-h (diarization + glossary) | Normal month | Peak month | Enrolled-voice ID? | Glossary mechanism | What you lose vs. current pipeline |
|---|---|---|---|---|---|---|
| Deepgram Nova-3, pre-recorded | **~$0.34** ($0.258 base + $0.078 keyterms; diarization incl.) | $10–20 | $34 | ❌ Anonymous only | Keyterm Prompting (+$0.0013/min) | Enrolled ID (unless ECAPA kept local), WhisperX alignment, pyannote, data locality |
| AssemblyAI STT-3.7 | **$0.28** ($0.21 + $0.02 diar. + $0.05 keyterms) | $8–17 | $28 | ❌ Context-guessing only, explicitly no enrollment | Keyterms (≤1,000 words) + custom spelling | Same as Deepgram; plus risk of plausible wrong names from context inference |
| AssemblyAI Universal-2 | $0.17 ($0.15 + $0.02; keyterms incl.) | $5–10 | $17 | ❌ | Keyterms included | Same; lower-accuracy model than STT-3.7 |
| Gladia Solaria-3 (async) | **~$0.18** (€0.17; diar. + vocab incl.) | ~$5–11 | ~$18 | ❌ Self-serve (Pro contract only) | Custom vocabulary included | Enrolled ID on self-serve, WhisperX model; training-on-by-default must be opted out |
| Gladia Solaria-1 (async) | ~$0.30 (€0.28) | ~$9–18 | ~$30 | ❌ Self-serve | Included | Same |
| Speechmatics Melia 1 | $0.24 base / $0.16 training-opt-in (diar. + dictionary incl.) | $7–14 / $5–10 | $24 / $16 | ❌ **Not on this model** | Custom dictionary included | Enrolled ID entirely at this tier |
| **Speechmatics Standard** | **$0.45 base / $0.30 training-opt-in** | **$14–27 / $9–18** | **$45 / $30** | ✅ **Yes — enrolled identifiers (≤50, 5–30 s clips)** | Custom dictionary included | ECAPA library doesn't transfer; re-enroll per model update; WhisperX/pyannote |
| Speechmatics Enhanced | $0.75 base / $0.50 opt-in | $23–45 / $15–30 | $75 / $50 | ✅ Yes | Included | Same as Standard |
| OpenAI `gpt-4o-transcribe-diarize` | ~$0.36 (estimated, token-billed) | $11–22 | $36 | ⚠️ Yes (≤4 ref clips) — **model shuts down 26 Feb 2027** | ❌ No prompt support on this model | Everything, plus 25 MB file cap forces chunking. **Do not build on it.** |
| OpenAI `gpt-transcribe` | $0.27 | $8–16 | $27 | ❌ No diarization documented | Prompt (non-diarize models) | Diarization and enrolled ID entirely |

---

### Verdict: best fit for a spiky, unattended workload

The workload's defining features — long quiet stretches, sudden 13-hour bursts, 1–4 h jobs, own code unchanged, enrolled-voice matching — select for: **per-second billing with no subscription and no idle cost, programmatic create/destroy, no session cap below ~4 h, and storage that survives between bursts.** Ranked:

**1. RunPod (primary recommendation) — two viable shapes:**
- **Pods via REST v2 API (recommended starting point).** A controller script: create Pod (custom Docker image with WhisperX/pyannote/ECAPA pre-baked; network volume attached holding models + enrolled library) → `rclone copy` the new recording(s) from Drive → run pipeline → `rclone copy` transcripts back to Drive → **terminate the pod in a `finally` block**. Use **RTX A5000 Secure ($0.27/h)** as the budget card or **L4 Secure ($0.69/h)** if profiling shows GPU-bound stages; skip A100. No subscription, nothing bills between bursts except the volume.
- **Serverless Flex (the "truly hands-off" v2).** Package the pipeline as a Serverless worker on the **24 GB class ($0.75/h)**: scale-to-zero means quiet weeks cost $0, and a 13-hour burst just queues jobs. This is the best *burst* shape, but only after fixing the traps below (execution timeout, result delivery, cold-start model loading). For 1–4 h jobs, Pods are the lower-risk first implementation.
- **Cheapest reliable configuration:** RunPod Pod (A5000 Secure) + 100 GB network volume + rclone-to-Drive controller, Colab cancelled. **≈ $8–16 compute + ~$9 storage = ~$17–25 in a normal month; ~$27 + $9 = ~$36 in a 100-hour peak month.** With L4 instead: ~$30–50 normal, ~$78 peak. Either way: no allotment, no lockout, no browser.

**2. Vast.ai (peak overflow / second provider).** Same controller pattern via the `vastai` CLI, RTX 4090 at ~$0.45/h median, and native Google Drive Cloud Sync removes the rclone step. Use it when RunPod capacity/pricing is unfavourable or to parallelise a burst across providers — with verified ≥99%-reliability hosts, on-demand only, and destroy-don't-stop discipline. Not the primary because host variability and per-host bandwidth/storage billing are exactly the kind of surprise an unattended pipeline shouldn't have.

**3. Speechmatics Standard (the Part B escape hatch).** If operating *any* GPU — even scripted — proves to be the babysitting the owner wants to escape, Speechmatics is the only hosted API that preserves the pipeline's defining feature (enrolled speaker identification) without a sales contract: **$0.45/audio-h base ($13.50–27/month normal, $45 peak)**, diarization and custom dictionary included, training opt-in *off* by default. Budget the re-enrollment work (5–30 s clips per known speaker, re-enroll on model updates) and accept a different ASR model. Runners-up in Part B: **Gladia** (cheapest, pyannote-based diarization, ~$0.18/h) or **AssemblyAI** ($0.28/h) *if* ECAPA matching is kept local on their diarized segments — that hybrid keeps identity, loses WhisperX, and costs $5–20/month at normal volume.

**Keep for free:** Kaggle (30 GPU-h/week, 12 h sessions) as a zero-cost overflow for non-urgent recordings, and note that **Colab Pro at $9.99 remains the cheapest *per hour* option in this entire report** — if the owner ever wants a manual fallback, Pro + PAYG top-ups is it; it just can't be the unattended system.

### Traps (consolidated)

**Idle / forgotten-resource billing**
- RunPod Pods bill for all running time, idle included; a stopped Pod's volume disk bills at **double** ($0.20/GB/mo) — terminate pods, keep data on network volumes ($0.09/GB/mo).
- Lambda has **no pause**: `sudo shutdown` does *not* stop billing; only terminate does, and it wipes local disk. Filesystems bill ~$0.20/GiB/mo **even unmounted**, are region-locked, and can only be attached at launch.
- Vast.ai: storage bills from creation and **while stopped**; only destroy stops everything. A poll loop waiting on a dead (`exited`/`offline`) instance accrues disk charges.
- Paperspace bills **per whole hour** and Machines' disks bill while off; DigitalOcean GPU Droplets bill while powered off until destroyed.

**Session caps that break 1–4 h jobs**
- **RunPod Serverless default execution timeout is 600 s (10 min)** — a transcription job will be killed unless you raise it (range up to 7 days) and raise job TTL accordingly. Also: `/run` results are retained only ~30 minutes in RunPod's own Dec 2026 test — **write results to the network volume / Drive from inside the worker, never return them as the job payload**; and cold-start model downloads are *billed* and count against the initialization timeout (default 420 s) — bake models into the image or keep them on the network volume.
- Lightning AI: 4-hour Studio-session cap on A100/H100/H200 (Free plan) sits exactly on top of this pipeline's 1–4 h runtime; T4/L4 are uncapped.
- Kaggle: 12 h sessions (fine) but ~30 GPU-h/week quota (a 13-hour burst week is fine; a 100-hour peak month is ~3.3 quota-weeks).
- Colab: background execution only on Pro+; Pro runtimes die with the browser session.

**Expiring money**
- Colab units: 90 days. Lightning credits: 12 months (and its GPU rates were repriced 3× in Sep–Nov 2026). Speechmatics monthly-subscription credits: **2 months**. RunPod/Vast are prepaid balances — pods/instances stop at $0, so an unattended pipeline needs a balance alert/auto-reload. Gladia top-up credits never expire (the €50 free credit lasts 1 year); Deepgram's $200 free credit doesn't expire.

**Egress / transfer**
- RunPod and Lambda: $0 egress. **Vast: bandwidth billed both directions at host-set rates** — a 13-hour burst of large audio files plus model pulls is a real line item; filter offers on bandwidth cost. Paperspace Machines: no bandwidth charges noted.

**API / platform churn**
- RunPod REST v1 retired 15 Nov 2026, GraphQL retires Jan 2027 — build only on **REST v2 / runpodctl**. Paperspace retired its legacy APIs in May 2024 and the product is drifting under DigitalOcean. Lightning had an Oct 2026 credential-compromise incident and internally inconsistent pricing/docs through Nov–Dec 2026. OpenAI is deleting its only diarizing model on 26 Feb 2027. Deepgram's headline Nova-3 streaming price is a **promo ending 13 Feb 2027** (list price is ~60% higher); its pre-recorded rate is the one to budget on.

**Privacy (personal recordings)**
- **Gladia trains on your audio by default** on Free/Self-serve — opt out before first use. **Speechmatics' headline prices require opting *in* to training** — the honest no-training price is the base rate (Standard $0.45/h). Deepgram: set the model-improvement opt-out. Vast Community/RunPod Community tiers put recordings on third-party hosts — prefer Secure Cloud / verified hosts for personal audio.
- Google Drive is natively mountable **only on Colab**. Everywhere else the pattern is `rclone copy` in/out with your **own** Google OAuth client ID (rclone's shared client ID is being retired during 2026, per rclone's docs) — budget an hour of setup, prefer copy over `rclone mount` for large files, and scope the token to the pipeline's folders.

**Marketing-name traps**
- AssemblyAI "Speaker Identification" ≠ enrolled identification (context inference; the vendor itself disclaims enrollment). Speechmatics' cheapest model (Melia) is the one *without* speaker identification. RunPod's pricing page network-storage rate ($0.09) and its docs ($0.07) currently disagree — budget on $0.09.

---

## Could not verify

- **Lightning AI Jobs runtime caps on paid plans:** the 4-hour cap is documented for Free-plan Studio sessions on A100/H100/H200; whether paid `lightning job run` jobs have a max-runtime default that binds at 1–4 h was not clearly documented in sources read. Check `max_runtime` in the SDK before relying on it.
- **RunPod network-volume price discrepancy:** pricing page (live, 31 Dec 2026) says $0.09/GB/mo standard; the S3-API docs page says $0.07/GB/mo for the first TB. Budgeted at $0.09.
- **Thunder Compute's current A100 price:** Oct–Nov 2026 reads of its own pricing page say $1.09/h; some Dec 2026 trackers show $1.49/h. Unresolved — treat as ~$1.09–1.49.
- **Deepgram diarization on pre-recorded audio:** the live pricing page lists diarization as a $0.0020/min add-on without splitting modes; multiple December 2026 reads of that page report it as *included* for pre-recorded. Budgeted as included; worst case it adds $0.12/audio-h ($0.46/h total with keyterms).
- **Why the current pipeline runs at ~1× realtime** when WhisperX benchmarks suggest 10×+ is possible: cannot be determined from the web. This is the single highest-value unknown — profiling it could cut every Part A figure in this report by up to ~10× and would make even the cheapest card effectively free at this volume.
- **Diarization accuracy on the owner's actual recordings:** all DER figures quoted (AssemblyAI 10.7%, Gladia 16.6% DIHARD III, Deepgram's) are vendor-published on vendor-chosen benchmarks. A 2–3 recording bake-off is the only way to verify.
- Colab Pro+ unit count: mission stated 500; all Dec 2026 sources found say 600. Flagged rather than silently corrected in the tables (baseline row uses the mission's framing where noted).

## Sources

All read 2026-12-31 unless a different read date is stated. `verified live` = fetched/opened directly in this session; `index` = search-index read of the page.

**Baseline / Colab**
- Colab pricing analysis, prices from colab.research.google.com/signup read 19 Dec 2026 — Pro $9.99/100 CU, Pro+ $49.99/600 CU, PAYG $9.99/100 & $49.99/500, 90-day expiry — https://askgpu.com/google-colab-pricing/ (`index`)
- Colab Pro guide, re-checked 25 Dec 2026 — Pro+ 600 CU, background execution/H100/G4 Pro+-only, burn-rate increases reported since Oct 2026 — https://fastero.com/blog/google-colab-pro (`index`)
- Colab GPU burn rates, user-measured Mar/Jul 2026 (T4 ~1.1–1.2, L4 ~1.5–1.7, A100-40 ~5.3–5.4 CU/h) — https://fastero.com/blog/google-colab-gpu (`index`)
- Live-probed Colab rates, 24–26 Nov 2026 (T4 1.15, L4 1.94, A100-40 6.73 CU/h) — https://localaipicks.com/colab-gpus (`index`)

**Part A**
- **RunPod official pricing — VERIFIED LIVE 31 Dec 2026** (page updated 15 Dec 2026): Pods Secure A5000 $0.27, 3090 $0.50, L4 $0.69, A6000 $0.69, 4090 $0.89, L40S $1.09, A100 $2.09/$2.19; Serverless 16 GB $0.58, 24 GB $0.75, 4090 PRO $1.34, A100 $2.99; storage container $0.10, volume $0.10/$0.20, network $0.09/$0.14 per GB/mo — https://www.runpod.io/pricing (`verified live`)
- RunPod pricing deep-dive, RunPod pricing page read 27 Dec 2026 — Community Cloud rates (4090 $0.34, L4 $0.44, A100 $1.19–1.39), per-second billing, no new Community hosts — https://devshot.co/blog/runpod-pricing (`index`)
- RunPod S3-compatible API docs — network volumes $0.07/GB/mo first TB (see discrepancy note), S3 access without a Pod — https://docs.runpod.io/storage/s3-api (`index`)
- RunPod Serverless endpoint settings docs — defaults: idle timeout 5 s, **execution timeout 600 s (range 5 s–7 days)**, job TTL 24 h, init timeout 420 s — https://docs.runpod.io/serverless/endpoints/endpoint-configurations (`index`)
- RunPod blog, tested 17 Dec 2026 — long-running Serverless jobs, `/run` result retention ~30 min, gateway/sync timeouts — https://www.runpod.io/blog/long-running-serverless-inference (`index`)
- RunPod migration docs — Cloud Sync providers (no Google Drive; use rclone), Vast comparison — https://docs.runpod.io/migrate/vast-ai (`index`)
- RunPod Whisper GPU guide — faster-whisper large-v3 int8 realtime factors (L4 15.5×, 4090 19.7×, A100 PCIe 18.1×), rates as of 15 Sep 2026 — https://www.runpod.io/articles/guides/best-gpu-for-whisper (`index`)
- Vast.ai marketplace snapshot, offers read 13 Dec 2026 — 4090 median $0.47/h on-demand — https://dev.to/frasertests/vastai-review-2026-what-a-gpu-really-costs-on-a-marketplace-and-the-storage-rule-that-bites-137e (`index`)
- Vast.ai live offers, 31 Dec 2026 — 4090 from $0.37, typical $0.45, 853 offers — https://operationrange.com/gpu/rtx-4090/ (`index`)
- Vast.ai interruptible vs on-demand, 31 Dec 2026 — 4090 $0.39 interruptible vs $0.47 on-demand — https://aliteq.com/vast-ai-interruptible-vs-on-demand (`index`)
- Vast.ai CLI docs — create/poll/destroy lifecycle, storage bills from creation, stopped = disk charges continue, dead-instance poll warning — https://docs.vast.ai/cli/hello-world (`index`)
- Vast.ai RunPod-migration docs — bandwidth billed per GB both ways at host rates; RunPod REST v1/GraphQL retirement dates — https://docs.vast.ai/examples/migrations/runpod-to-vast (`index`)
- Lambda pricing review, official pricing page read 18 Dec 2026 — RTX 6000 $0.69, A6000 $1.09, A10 $1.29, A100-40 $1.99, H100 $3.79/$4.89; per-minute billing; no stop state; `sudo shutdown` doesn't stop billing; filesystem ~$0.20/GiB/mo unmounted — https://devplace.net/news/5438f3f871cf-lambda-cloud-review-2026-per-minute-billing-no-pause-button-and-what-one-gpu-really-costs (`index`)
- Lambda pricing, read 17 Dec 2026 — corroborating rate card — https://askgpu.com/lambda-pricing/ (`index`)
- Paperspace review, pricing read 13–16 Dec 2026 — Pro $8 / Growth $39 plans, A100 $3.09, A100-80G $3.18, H100 $5.95, free M4000/6 h sessions — https://fastero.com/blog/paperspace-gradient and https://cloudgpuhub.com/providers/paperspace/ (`index`)
- Paperspace billing analysis, Dec 2026 — all resources billed per hour; legacy APIs retired May 2024 — https://vramfarm.com/en/blog/paperspace-alternatives/ (`index`)
- Lightning AI pricing analysis, checked Nov–Dec 2026 — T4 $0.55, L4 $0.79, A100-40 $2.19, H100 $5.45 per second from credits; credits expire 12 mo; Free-plan 4 h cap on A100/H100/H200 — https://fastero.com/blog/lightning-ai-studio (`index`)
- Lightning AI pricing tracker — rates repriced Sep/Oct/Nov 2026; Pro $20/mo annual (240 credits/yr) / $50 monthly — https://www.usagepricing.com/blueprint/lightning-ai (`index`)
- Lightning Jobs CLI examples (official) — `lightning job run`, image and Studio-snapshot jobs — https://lightning.ai/docs/sdk/stable/examples/jobs-cli (`index`)
- Lightning AI review, Nov 2026 — Oct 2026 credential-compromise incident disclosure — https://www.alt-cloud.org/lightning-ai/ (`index`)
- Thunder Compute comparisons, pricing pages read 25–27 Nov & 25 Dec 2026 — A6000 $0.35, A100-80G $1.09, H100 $3.20, per-minute, no egress — https://openrelay.inc/gpu-cloud-providers and https://aliteq.com/runpod-alternatives (`index`)
- Kaggle limits, docs checked Nov–Dec 2026 — T4 ×2 / P100 (retired 15 Sep 2026), ~30 GPU-h/week, 12 h sessions, 20 GB output — https://axiomi.si/guides/google-colab-vs-kaggle-gpu and https://study.scholay.com/en/news/draft-253d5efd-56a5-43cf-8bea-2fd9200b9548/ (`index`)
- rclone Drive-to-GPU pipeline guide, checked 17 Oct 2026 — own OAuth client ID required (shared ID retiring 2026), copy-don't-mount for batch — https://mnemelabs.si/blog/google-drive-to-cloud-gpu-rclone-media-pipeline (`index`)

**Part B**
- **Deepgram official pricing — VERIFIED LIVE 31 Dec 2026** — Nova-3 mono streaming promo $0.0048/min (list $0.0077), diarization add-on $0.0020/min, keyterm $0.0013/min, $200 non-expiring credit, Growth $4,000+/yr — https://deepgram.com/pricing (`verified live`)
- Deepgram pricing analysis, checked 26 Dec 2026 — pre-recorded Nova-3 mono $0.0043/min ($0.258/h), **diarization included on pre-recorded**, promo to 13 Feb 2027 — https://devshot.co/blog/deepgram-pricing and https://paywithlocus.com/guides/deepgram-pricing (`index`)
- Deepgram diarization analysis — labels scoped to the request, no enrollment/cross-session identity — https://www.pyannote.ai/deepgram-alternatives (`index`)
- **AssemblyAI official pricing — VERIFIED LIVE 31 Dec 2026** — STT-3.7 $0.21/h, Universal-2 $0.15/h — https://www.assemblyai.com/pricing (`verified live`)
- AssemblyAI pricing analysis, official page read Dec 2026 — diarization +$0.02/h pre-recorded, keyterms +$0.05/h (STT-3.7), speaker identification +$0.02/+$0.10 — https://dasha.ai:443/blog/assemblyai-pricing (`index`)
- AssemblyAI on speaker recognition (official blog) — *"AssemblyAI does not offer speaker enrollment or speaker verification"*; identification = context inference, no enrollment — https://www.assemblyai.com/blog/speaker-recognition-vs-verification (`index`)
- **Gladia official pricing — VERIFIED LIVE 31 Dec 2026** — Solaria-3 async €0.17/h (0–100 h), €0.16 (100–500 h); Solaria-1 €0.28/h; diarization + custom vocabulary included async; **speaker re-identification Pro/custom only**; training on by default (opt-out); €50 credit valid 1 year — https://www.gladia.io/pricing (`verified live`)
- Gladia diarization page — pyannoteAI Precision-2 async diarization; live diarization +€0.11/h, ≤8 speakers live — https://www.gladia.io/product/audio-intelligence/speaker-diarization (`index`)
- **Speechmatics official pricing — VERIFIED LIVE 31 Dec 2026** — headline rates include 33% training opt-in discount (Melia $0.16, Standard $0.30, Enhanced $0.50); diarization + custom dictionary included; credit expiry (monthly-sub credits 2 months) — https://www.speechmatics.com/pricing (`verified live`)
- Speechmatics pricing analysis, official page read 22 Dec 2026 — base rates without training opt-in (Melia $0.24, Standard $0.45, Enhanced $0.75) — https://apirank.vip/tutorials/speechmatics-api-review-2026/ (`index`)
- Speechmatics speaker-identification docs (official) — enrollment from 5–30 s clips, ≤50 identifiers, **not supported on Melia 1 / Oak 1**, identifiers model-specific and account-scoped — https://docs.speechmatics.com/speech-to-text/features/speaker-identification (`index`)
- OpenAI transcription pricing analyses, official pricing page read Nov–Dec 2026 — `gpt-transcribe` $0.0045/min, `gpt-4o-transcribe-diarize` ~$0.006/min, `whisper-1` $0.006/min; **all but `gpt-transcribe` shut down 26 Feb 2027**; 25 MB file cap — https://www.getaight.ai/blog/openai-transcription-api-pricing/ and https://business.fairufy.com/2026/12/speech-to-text-pricing-deepgram-whisper-assemblyai.html (`index`)
- OpenAI speech-to-text guide (official) — known-speaker references: ≤4 speakers, 2–10 s clips, `gpt-4o-transcribe-diarize` only, deprecated — https://developers.openai.com/api/docs/guides/speech-to-text?lang=curl (`index`)
