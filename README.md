<!-- ABOVE_THE_FOLD_START — DO NOT EDIT WITHOUT UPDATING ALL 3 REPOS (Plan 05-06 byte-equal gate) -->
# AI Internet Diagnostic

> Tells you the *specific* reason your Wi-Fi just dropped — evidence-grounded, confidence-scored attribution like _"your school's 802.1X session expired at 09:14:23 — here are the three telemetry signals that prove it."_

## Results

**Macro F1:** 0.974 (synthetic) · pending (real, Reality Anchor dogfood) · ECE 0.28

![Confusion matrix](https://huggingface.co/WolfDavid/ai-internet-diagnostic-model/resolve/main/artifacts/plots/confusion_matrix.png)

## Architecture

![Architecture](https://huggingface.co/WolfDavid/ai-internet-diagnostic-model/resolve/main/docs/architecture.png)

<details>
<summary>Mermaid source (renders on GitHub)</summary>

```mermaid
flowchart LR
  L["📡 Laptop telemetry"] --> S["📋 wifi-diag-schema"]
  S --> CLS["🔢 LightGBM 10-class classifier"]
  S --> ANO["📈 PyOD IForest anomaly detector"]
  CLS --> V["📊 Verdict + EvidenceItems"]
  ANO --> V
  V --> N["💬 Anthropic Haiku 4.5 narrator"]
  N --> UI["🖥️ Gradio Live tab + Agent CLI"]
  style CLS fill:#3498db,stroke:#1b4f72,stroke-width:3px,color:#fff
  style ANO fill:#3498db,stroke:#1b4f72,stroke-width:3px,color:#fff
  style V fill:#2ecc71,stroke:#196f3d,stroke-width:2px,color:#fff
```

</details>

_Trained models (blue) sit at the visual gravity center of the pipeline. The LLM narrator (green) is downstream — it explains what the classifier and anomaly detector found, with citations to specific telemetry fields. This is **not** a GPT wrapper._

## Try it live

🔗 **[Live demo on Hugging Face Spaces](https://huggingface.co/spaces/WolfDavid/wifi-diag)**

---

<!-- ABOVE_THE_FOLD_END -->
# AI Internet Diagnostic — Agent

Cross-platform local agent (Windows / macOS / Linux) that collects enterprise-Wi-Fi telemetry and either runs full local diagnosis (no network egress — privacy-by-default) or streams `TelemetryFrame`s to the [Hugging Face Space](https://huggingface.co/spaces/WolfDavid/wifi-diag) for live diagnosis.

**Status:** Per-OS collectors (Windows / macOS / Linux), the background daemon, local inference (LightGBM classifier + templated, LLM-free narrator) and the cloud upload path (`agent diagnose --cloud`, SSE to the Space with fallback to local) are implemented on `main`. Consent `local` (the default) blocks upload even when `--cloud` is passed. The model is downloaded from the Hugging Face Hub on first run, at a revision pinned to a commit sha, and read from the local cache after that.

**About the results above:** the Macro F1 (0.974) and ECE (0.28) figures come from the model repo ([`artifacts/eval_metrics.json`](https://huggingface.co/WolfDavid/ai-internet-diagnostic-model/blob/main/artifacts/eval_metrics.json)), measured on synthetic data only. They cannot be reproduced from this repo, and the real-network figure is still pending. An ECE of 0.28 means the confidence scores are poorly calibrated — read a verdict's confidence as a rough ranking, not a probability. The "Anthropic Haiku 4.5 narrator" in the diagram is not part of this agent: the local path uses the templated narrator and has no `anthropic` dependency.

## Known limitations

- `network_mode` is a hard-coded `"enterprise"` on every OS, and `rssi_dbm` is a hard-coded `-65` on Windows and Linux (`agent/collectors/baseline.py`); only the macOS collector reads a real RSSI.
- Drop detection is not wired: `buffer.flag_drop` exists but nothing in the daemon calls it, so `agent diagnose` works on a snapshot of recent frames, not on a detected drop.
- Categorical features are integer-encoded per telemetry window at inference time (`agent/inference.py`), so the codes may not match the encoding the classifier was trained with.

## Pin posture

- `wifi-diag-schema>=1.2,<2.0` (D-13), installed from PyPI.
- Python 3.13 (D-15).
- Per-OS extras: `pip install ai-internet-diagnostic-agent[windows]` / `[macos]` / `[linux]`. The package is not on PyPI yet (checked 2026-12-28); until it is, install from a clone of this repo, e.g. `pip install ".[windows]"`.

## HF mirror status

Per CONTEXT D-11: agent's HF Hub mirror is deferred. Install path is GitHub-driven; no `release.yml` ships in this repo.

## Supported platforms

| OS | Status | Notes |
|---|---|---|
| Windows 10 / 11 (incl. 24H2) | **Primary** (dogfood) | `pip install ai-internet-diagnostic-agent[windows]` — pulls `pywin32`. WLAN-AutoConfig event log readable without admin. |
| macOS Sonoma 14.4+ / Sequoia 15+ | Secondary | `pip install ai-internet-diagnostic-agent[macos]` — pulls `pyobjc-framework-CoreWLAN`. **Note:** ad-hoc-signed Python returns `None` for BSSID/SSID; agent runs in degraded mode. `agent doctor` will warn. |
| Linux + NetworkManager | Tertiary | `pip install ai-internet-diagnostic-agent[linux]` — pulls `dbus-next`. |

### Linux supported-distro list (v1)

Tested with NetworkManager + systemd:

- Ubuntu 22.04 LTS / 24.04 LTS
- Fedora 38+
- Pop!_OS 22.04+
- Linux Mint 21+
- Arch Linux with the `NetworkManager` package

Unsupported at v1 (the agent falls back to baseline-only — `psutil` + `icmplib` still work, so the daemon still produces valid `TelemetryFrame`s with `auth_event_class="none"`):

- Arch Linux with `iwd` (no NetworkManager)
- Distros using `systemd-networkd` standalone
- Alpine / Void without NM

`agent doctor` reports per-OS status; the agent never crashes on an unsupported stack — it just falls back to baseline-only telemetry collection (Pitfall 12 mitigation made structural).

## Privacy

The schema field allowlist on `TelemetryFrame` IS the privacy contract — written from the schema, not aspirationally. The privacy contract is enforced structurally by the `wifi_diag_schema.TelemetryFrame` model with `extra="forbid"`. The CI gate `tests/test_redaction_roundtrip.py` (hypothesis property test, 200 examples × 5 adversarial PII templates) fails the build on any PII leak.

See [PRIVACY.md](PRIVACY.md) for full data-flow documentation. `agent privacy` prints the same content plus the user's effective configuration (default consent, model revision pin, retention days).

## Try it on a real network

1. `pip install ai-internet-diagnostic-agent[<your-os>]` (windows / macos / linux extras)
2. `agent start` — launches the background daemon
3. After your next disconnect: `agent diagnose` — prints a verdict locally (default consent: Local — no telemetry leaves your laptop)
4. `agent stop` — terminates the daemon

Cloud-share consent options (`redacted`, `ssid`) are selectable; pair one with `agent diagnose --cloud` to stream the telemetry window over SSE to the [WolfDavid/wifi-diag](https://huggingface.co/spaces/WolfDavid/wifi-diag) Space.

## License

Apache-2.0.
