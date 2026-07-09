<div align="center">

# <img src="https://api.iconify.design/lucide/camera.svg?color=%2364748b" width="30" height="30" align="absmiddle"/> Chip Vision

### Edge-to-Server Computer Vision System for Live Table-Game Chip & Card Detection

*A distributed system spanning edge capture devices and a central inference server, automating chip-count and hand-result capture across five live physical tables — with a full engineering audit and prioritized remediation roadmap.*

![Python](https://img.shields.io/badge/Python-Edge%20%26%20Server-3776AB?style=flat-square&logo=python&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv8-Segmentation-00FFFF?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-Capture%20Pipeline-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Flask](https://img.shields.io/badge/Flask--SocketIO-Realtime-000000?style=flat-square&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Monitoring-009688?style=flat-square&logo=fastapi&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20production-brightgreen?style=flat-square)

</div>

---

## <img src="https://api.iconify.design/lucide/file-text.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> Overview

Chip Vision automates chip-count and hand-result capture for physical table games. Each table has dual 4K cameras managed by an edge device, which forwards captured frames to a central inference server running YOLO segmentation models that count chips, identify table positions, and detect layout changes. Results are pushed to a third-party floor-management system, logged for analytics, and surfaced on live operator dashboards.

**Five tables run live** on this architecture. The codebase shows a clear evolution from hardcoded, per-table duplicated scripts toward a parameterized, config-driven architecture — a migration I audited end-to-end and mapped into a prioritized remediation roadmap covering security, correctness, and maintainability.

> **Confidentiality note:** venue identity, third-party integration partner, and internal network details have been generalized or removed. Architecture, defect analysis, and recommendations are accurately represented from firsthand engineering review.

---

## <img src="https://api.iconify.design/lucide/image.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> Product Screenshots

<div align="center">

<img src="screenshot-detection-overlay.png" width="90%" alt="Real-time chip/card detection overlay"/>

*Real-time detection overlay — dual-camera chip-stack segmentation and value tally on a live table*

<img src="screenshot-hand-data-review.png" width="90%" alt="Hand data review by cage"/>

*Hand-data review — per-cage chip totals and detected outcomes across zones*

<img src="screenshot-stream-monitoring.png" width="90%" alt="Multi-table stream monitoring"/>

*Multi-table stream monitoring — live feeds with rolling result summaries*

<img src="screenshot-batch-analysis.png" width="90%" alt="Batch capture/submission audit"/>

*Batch audit — capture-vs-submission timeline used to catch dropped hand records*

<img src="screenshot-audit-logs.png" width="90%" alt="Central audit log overview"/>

*Central audit overview — record throughput, error rate, and per-table performance*

</div>

> **On these screenshots:** all screens were captured from the live system, then run through an AI image-editing pass before publication here — every dealer/player face and hand is blurred, all internal endpoints/IDs were replaced with placeholders, and casino/table branding was removed or genericized. No real personal data or venue identifiers appear above.

---

## <img src="https://api.iconify.design/lucide/git-branch.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> Architecture

```mermaid
flowchart LR
    subgraph EDGE["Edge PC (per table)"]
        CAM[Dual 4K USB Cameras] --> CAP[Capture Agent<br/>Flask + SocketIO]
        CAP --> WD[Watchdog + Heartbeat]
    end

    CAP -->|POST /save_image<br/>multipart upload| INF

    subgraph SERVER["Central Inference Server"]
        INF[YOLO Segmentation Pipeline<br/>4 models per table] --> RES[Hand Result Assembly]
    end

    RES -->|POST /store_result| LOG[(Log Store<br/>CSV / REST API)]
    RES --> EXT[Third-Party Floor<br/>Management System]
    RES --> LIVE[Live Dashboards<br/>SocketIO]

    subgraph CONTROL["Command & Control"]
        CTRL[Control Dashboard] -->|heartbeat / commands| CAP
        MON[Monitoring Service<br/>FastAPI + WebSocket] -->|health checks, alerts| CAP
        MON --> CTRL
    end
```

---

## <img src="https://api.iconify.design/lucide/search-code.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> Detection Pipeline

Each inference server loads **4 YOLO segmentation models** per table:

| Model | Role | Input size |
|---|---|---|
| Extractor | Segments chip-stack blobs from the combined frame | 2048×2048 |
| Counter | Classifies chip denominations within each blob crop | 320×320 |
| Zone locator | Locates player/banker/tie zones | 640×640 |
| Sub-position labeler | Fine-grained position labeling within a zone | 320×320 |

**Pipeline stages:**
1. A low-res pass builds and caches a layout annotation (zone polygons), upscaled for use at full resolution.
2. Each real capture is segmented into chip-stack blobs; each blob's position is matched against cached zone polygons (containment check, with nearest-polygon-distance fallback).
3. Each blob crop is classified for chip denomination and tallied.
4. **Overlap suppression** — pairwise mask-IoU deduplication (0.7 threshold) prevents double-counting when segmentation produces duplicate masks for one physical chip stack.
5. Assembled hand data is posted to the floor-management system and pushed live to dashboards.

Independent of chip counting, an edge-side layout-change check re-runs the zone-locator model locally and compares zone centers against stored annotations to flag "the table setup changed" events in near real time.

---

## <img src="https://api.iconify.design/lucide/puzzle.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> Engineering Audit: Problems Found & Solutions Proposed

I performed a full-codebase audit of this system, ranking findings by production risk and proposing concrete remediations:

| # | Problem | Risk | Solution |
|---|---|---|---|
| 1 | No authentication on any endpoint across edge, server, or monitoring tiers; every server shares one hardcoded secret key | **Highest** — anyone on the network can trigger captures, pull logs, or remotely restart a table's detection process | Add shared-secret or mTLS auth between tiers at minimum; rotate secrets per deployment so a single leak doesn't compromise the whole fleet |
| 2 | Shared mutable state written from multiple threads with no locking | Silent data corruption under concurrent requests — a correctness bug, not a crash, making it hard to detect in production | Wrap shared state in locks (a pattern already proven elsewhere in the same codebase), or eliminate the globals in favor of local return values |
| 3 | Single-retry / no-backoff resilience on the legs that carry business-critical hand-result data | A transient network blip permanently loses that hand's data with no replay | Bounded-retry queue (3 attempts, exponential backoff) with local persistence of failed payloads |
| 4 | Command delivery is pop-once with no acknowledgment | A missed poll window silently and permanently drops a queued command (e.g. a remote restart) | Move to ack-based dequeue so commands persist until confirmed received |
| 5 | A configuration value for an external integration URL was dead — the code used a different hardcoded URL identically across all five table servers | Anyone editing the config believes they redirected the integration; they haven't | Read the URL from config at the call site; add a startup assertion or single source of truth |
| 6 | One table ran a materially different process topology with no independent watchdog | If that table's capture process hung, nothing external would detect or restart it | Migrate it onto the same supervised-process pattern used by the other four tables |
| 7 | ~80% duplicated logic across five near-identical per-table scripts | A fix applied to one table's copy had already, observably, failed to be ported to the others | Complete the migration to the parameterized, config-driven architecture already underway; consolidating the duplication represents roughly an **80% reduction in duplicated code to maintain** |
| 8 | The same zone-detection model ran twice per capture — once server-side, once edge-side, on essentially the same frame | Doubles GPU/CPU inference cost for that model across the fleet | Have the server return the zone-check result alongside the chip-count response, removing the need for a second edge-side model entirely |
| 9 | Dual-camera processing on the server runs fully sequentially | End-to-end latency roughly 2x what parallel processing would achieve | Adopt a thread-pool pattern already proven in an experimental variant elsewhere in the codebase |
| 10 | Unbounded disk growth for logs/annotations with no rotation policy | Silent disk exhaustion over months of operation | Extend an existing log-archival mechanism to cover the annotation/error trees; surface disk usage into existing monitoring alerts |

### Recommended priority order

```mermaid
flowchart TD
    A["1. Authentication<br/>(highest blast radius)"] --> B["2. Concurrency / locking<br/>(silent corruption risk)"]
    B --> C["3. Retry & command redelivery<br/>(data-integrity impact)"]
    C --> D["4. Dead config cleanup<br/>(quick, prevents future incidents)"]
    D --> E["5. Topology parity<br/>(closes the one outlier gap)"]
    E --> F["6. De-duplication<br/>(largest maintenance payoff)"]
    F --> G["7. Performance<br/>(latency wins once correctness is closed)"]
    G --> H["8. Log retention<br/>(operational hygiene)"]
```

---

## <img src="https://api.iconify.design/lucide/circle-check.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> What Was Already Working Well

- **Two-layer self-healing on the edge** — an outer supervisor restarts the whole agent if it dies, and an inner watchdog restarts just the capture process if it stalls, independent of the outer layer.
- **Real end-to-end latency observability** already computed in the log store — edge-side and server-side processing duration, daily/hourly success rate, per-table averages — a solid foundation for alerting and SLOs.
- **A genuinely well-scoped monitoring service** — async, low-overhead polling, rolling history, capped alert buffer, and transition-based alerting that only fires on state change rather than on every poll cycle.
- **Deliberate, documented hardware workarounds** — camera-open staggering and power-cycle reconnect logic exist as measured responses to observed firmware hangs, not unexplained hacks.
- **Overlap-suppression logic** for chip deduplication is a sensible, measurable safeguard against a real segmentation failure mode.

---

## <img src="https://api.iconify.design/lucide/bar-chart-3.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> Numbers

| Metric | Value |
|---|---|
| Live tables on this architecture | 5 |
| YOLO segmentation models per table | 4 |
| Cameras per table | 2 (4K) |
| Chip-overlap dedup threshold (mask IoU) | 0.7 |
| Duplicated-code reduction from completing the migration | ~80% |
| Audit findings ranked and prioritized | 10 |

---

## <img src="https://api.iconify.design/lucide/layers.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> Tech Stack

| Layer | Technology |
|---|---|
| Web framework (capture/inference/log) | Flask, Flask-SocketIO |
| Web framework (monitoring) | FastAPI, `asyncio`, native WebSocket |
| Computer vision | OpenCV, Ultralytics YOLO (segmentation) |
| Geometry / matching | NumPy, Shapely (polygon containment & distance matching) |
| Concurrency | `threading`, `queue.Queue`, `ThreadPoolExecutor` (experimental) |
| OS integration | `psutil`, `pywin32`, PowerShell-driven USB power-cycling |
| Persistence | Flat-file CSV/JSON, date-partitioned directory trees |
| External integration | REST POST to a third-party floor-management system |

---

## <img src="https://api.iconify.design/lucide/user.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> My Role

Engineering review and system audit across the full edge-to-server stack — traced the architecture, catalogued the coexisting legacy and refactored code generations, identified and risk-ranked ten production issues spanning security, correctness, and performance, and proposed concrete, prioritized remediations.

## <img src="https://api.iconify.design/lucide/brain-circuit.svg?color=%2364748b" width="22" height="22" align="absmiddle"/> Skills Demonstrated

`Distributed edge/server system architecture` · `Computer vision pipeline design (multi-model segmentation)` · `Security review (authN/authZ gaps, secret management)` · `Concurrency bug detection (race conditions, shared mutable state)` · `Resilience & retry design for business-critical data paths` · `Technical debt assessment and prioritized remediation planning` · `Code duplication / migration analysis across a live production fleet`

