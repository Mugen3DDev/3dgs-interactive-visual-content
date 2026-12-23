# 73.1M Parameters, <200ms First Motion: Mugen Morph Audio-Driven Facial Animation API Guide (2D / ARKit / 3DGS + Unity/UE Plugins & 2D Open-Source Preview)

> **TL;DR:** **Mugen Morph** (Live developer preview: `https://mugen-morph.mugen3d.ai` | API console & credentials: `https://mugen3d.ai/api/developers/mugenmorph`) is a lightweight audio-driven facial animation engine built by Mugen3D. Its expression generation model has **73.1M parameters (<100M)** on a streaming **autoregressive (AR)** architecture, generating **~1 minute of facial motion in about 6–7 seconds** (`RTF ≈ 0.10–0.12`, ~`8.6×–10×` real-time) with **first motion output in under 200 ms**. Each output frame packs **61 little-endian `float32` values** (52 ARKit blendshapes + 9 head/eye rotation channels — only **7.15 KB/s** raw at 30 fps). The **Unity (MIT)** and **Unreal Engine 5.3+ (MetaHuman RigLogic)** plugins are available on GitHub now, and the **2D pipeline is planned for open-source release**. Cloud API pricing uses marginal monthly tiers with **no subscription fee** (as recorded October 13, 2026: `$0.002/s` down to `$0.001/s`; verify live dashboard rates before production budgeting).

![Mugen Morph English landing page overview — Turn every line into a performance](mugen-morph-01-hero-overview.png)

---

## 1. Why Real-Time Digital Humans & AI NPCs Stall at the Facial Layer

When building an `ASR → LLM → TTS → Avatar Rendering` dialogue pipeline — or automating a first pass on 3D character lip sync — teams typically run into four practical bottlenecks:

1. **Heavy video-diffusion talking-head models break live latency:** Diffusion-based 2D generators often deliver strong visuals offline, but large parameter counts and non-streaming inference make natural back-and-forth conversation difficult.
2. **Closed black-box MP4s cannot enter 3D production pipelines:** Animators and game engineers cannot tweak keyframes on close-ups or retarget baked video onto existing custom meshes, MetaHumans, or 3DGS characters.
3. **Jaw-flap lip sync lacks upper-face emotion:** Minimal audio-to-lip setups move the mouth while leaving brows, eyes, and cheeks static, which quickly looks stiff across longer lines.
4. **Local GPU setup & cross-engine friction:** Running local inference stacks requires dedicated GPUs, node graph wiring, and often custom bridges if your team targets both Unreal Engine and Unity.

Mugen Morph decouples facial motion generation into a **`<100M` streaming middleware layer** so a single voice track can drive **2D talking photos**, **ARKit blendshape rigs**, **MetaHumans**, and **interactive 3DGS avatars**.

![Natural lip sync and multi-emotion expression synergy (neutral plus six emotions)](mugen-morph-02-lip-sync-and-emotions.png)

*Caption: Natural lip-sync alignment and emotion synergy across neutral baseline + six core emotions (anger, disgust, fear, joy, sadness, and surprise; emotion tags inside the demo clip currently render in Chinese).*

---

## 2. Architecture & Technical Spec Sheet

A single text prompt or audio clip feeds the streaming AR expression model and fans out to three downstream pipelines depending on asset type and target platform:

![Architecture overview: a single audio stream driving 2D, ARKit and 3DGS](mugen-morph-architecture.png)

### Core Specifications at a Glance

| Dimension | Specification / Observed Behavior | Practical Engineering Impact |
| :--- | :--- | :--- |
| **Model size** | **73.1M parameters (`<100M`)** for facial expression generation | Lightweight footprint suited to low-latency streaming and cloud concurrency |
| **Architecture** | **Autoregressive (AR)** streaming model | Processes audio continuously for smooth lip sync and expressions without hard clip cutoffs |
| **Offline throughput** | **~6–7 seconds** per 1 minute of facial motion | `RTF ≈ 0.10–0.12` (~`8.6×–10×` real-time); fast animation first passes |
| **Streaming latency** | **Under 200 ms** to first motion output | Preserves headroom for upstream LLM/TTS in live conversations (see Section 5) |
| **Emotional range** | Neutral + joy, surprise, anger, sadness, disgust, fear | Eyes, brows, and cheeks coordinate with speech rhythm and pauses |
| **Wire format** | **61 little-endian `float32` / frame** (default `30 fps`) | 52 ARKit blendshapes + 9 head/eye rotations; Protobuf preferred, JSON fallback |
| **Web test-page limits** | Text: `0/100` chars; Upload: `WAV / MP3 / M4A`, **up to 30 s** | Fast browser validation before integrating API credentials |
| **Engine & DCC ecosystem** | DCC: **Maya / Blender**; Realtime: **UE 5.3+ / Unity 2020.3 LTS+** | Official Unity (MIT) and UE plugins available; **2D pipeline planned open source** |
| **API pricing model** | Pay-as-you-go monthly tiers, **no subscription fee** | `$0.002/s` down to `$0.001/s` (as recorded Oct 13, 2026; verify live console) |

![Generation speed (~6–7s per minute, <200ms first motion) and multi-format output options](mugen-morph-03-speed-and-output-formats.png)

![Lightweight facial expression model — under 100M parameters (73.1M)](mugen-morph-04-lightweight-73-1m-params.png)

---

## 3. Cloud API Integration Guide & 5 Gotchas Worth Saving

Get your `Access Key` and `Secret Key` from the developer console before calling the API:

* **Developer Console & Docs:** `https://mugen3d.ai/api/developers/mugenmorph`
* **API Base URL:** `https://api.mugen3d.ai/`

### Endpoint Reference

| Step | Endpoint (relative to `https://api.mugen3d.ai/`) | Method | Request Headers & Body | Key Response Fields |
| :---: | :--- | :---: | :--- | :--- |
| **1. Auth** | `v1/access/auth` | `POST` | JSON body: `{"accessKey": "...", "secretKey": "..."}` | `accessToken` |
| **2. Drive face** | `v1/mugen-morph/offline-mesh`<br>*(Note: Unity SDK 0.0.8 uses `v1/audio-to-face/offline-mesh`; UE README also notes legacy `v1/audio-to-face/mesh` JSON — verify current default in your live console)* | `POST` | Headers:<br>`Authorization: <accessToken>`<br>`Accept: application/x-protobuf` (or JSON)<br>Body:<br>`{"traceId": "...", "data": "<base64-audio>"}` | `fps` (defaults to `30`)<br>`blendshapes` / `emoteKey` (61-float stream)<br>`audio` / `audioKey` (optional) |

### 5 Common Integration Gotchas

1. **No `Bearer ` prefix in the `Authorization` header:** Both official Unity and UE plugins pass the raw token directly (`Authorization: <accessToken>`). Adding `Bearer ` typically causes authentication failures.
2. **Never byte-slice long audio files:** API requests expect `wav` or `mp3` (`16 kHz / 16-bit mono PCM WAV` recommended), Base64 length **`≤ 8 MB`** (~6 MB decoded), and **`< 30 seconds` per clip**. Split long recordings **by time** so every segment retains a complete format header before Base64 encoding.
3. **Parse 61 floats per frame — not 52:** Every frame is `61 × 4 = 244 bytes` (little-endian `float32`):
   * Indices `0..51`: **52 standard ARKit blendshape weights**
   * Indices `52..54`: **Head rotation** (`HeadYaw`, `HeadPitch`, `HeadRoll`)
   * Indices `55..57`: **Left eye rotation** (`Yaw`, `Pitch`, `Roll`)
   * Indices `58..60`: **Right eye rotation** (`Yaw`, `Pitch`, `Roll`)
   Unpacking 52 floats per frame shifts subsequent frames out of sync.
4. **Use Protobuf for minimal wire overhead:** Sending `Accept: application/x-protobuf` avoids verbose JSON bloat. Raw 61-float binary payload bandwidth is only **`7.15 KB/s` (`57.2 kbps`) at 30 fps** and **`14.30 KB/s` (`114.4 kbps`) at 60 fps**.
5. **Keep credentials out of client builds:** Never bake `AccessKey` / `SecretKey` into shipped Unity/UE scenes, Blueprints, or `Resources/`. In production, exchange or proxy credentials through your own backend service.

---

## 4. API Pricing Tiers & Worked Monthly Cost Estimates

> **Pricing date note:** The marginal tier rates below reflect public Mugen Morph developer pricing **as recorded on October 13, 2026** (no subscription or monthly minimum; tiers reset on the 1st of each month). Always check `https://mugen3d.ai/api/developers/mugenmorph` for live account rates before finalizing production budgets.

### Monthly Audio-Duration Tiers

| Monthly Audio Processed | Equivalent Duration | Rate (USD / sec) | Effective Rate (USD / min) |
| :---: | :---: | :---: | :---: |
| **1 – 6,000 s** | 0 – 100 min | **`$0.0020 / s`** | `$0.120 / min` |
| **6,001 – 60,000 s** | 100 – 1,000 min | **`$0.0016 / s`** | `$0.096 / min` |
| **60,001 – 600,000 s** | 1,000 – 10,000 min | **`$0.0012 / s`** | `$0.072 / min` |
| **> 600,000 s** | > 10,000 min | **`$0.0010 / s`** | `$0.060 / min` |

### Worked Monthly Totals (Marginal Tier Billing)

| Example Workload | Audio / Month | Total Cost (USD) | Blended Rate / sec | Tier Breakdown |
| :--- | :---: | :---: | :---: | :--- |
| Quick prototype test clip | 10 s | **`$0.02`** | `$0.00200` | Tier 1 only |
| 1-minute character dialogue pass | 60 s | **`$0.12`** | `$0.00200` | Tier 1 only |
| Indie game / small demo | 3,600 s (1 hr) | **`$7.20`** | `$0.00200` | Tier 1 only |
| Interactive kiosk / mid demo | 10,000 s (~2.78 hr) | **`$18.40`** | `$0.00184` | `6,000×0.0020 + 4,000×0.0016` |
| Active AI NPCs / batch production | 60,000 s (1,000 min) | **`$98.40`** | `$0.00164` | Full Tiers 1–2 |
| High-volume interactive app | 600,000 s (10,000 min) | **`$746.40`** | `$0.00124` | Full Tiers 1–3 (`$0.001/s` beyond) |

*Note: Mugen3D also offers separate async generation APIs (such as 3DGS Model Generation and TalkingHead Generation); check the live console for current per-call rates.*

### Cloud Mugen Morph vs. Local NVIDIA Audio2Face-3D

| Criterion | Mugen Morph (Cloud API + Unity/UE Plugins) | NVIDIA Audio2Face-3D (e.g., Local Claire) |
| :--- | :--- | :--- |
| **Setup & cross-engine support** | Official **Unity (MIT)** and **UE 5.3+** plugins; UE adds menu-driven MetaHuman setup with no local GPU inference rig | Requires local GPU hardware, ACE plugin setup, and Animation Blueprint wiring; no equivalent official Unity plugin |
| **Upper-face expressiveness** | Noticeable brow raises, blinks, and mouth-corner lifts well-suited for virtual hosts and engaging NPCs | More restrained default upper-face motion in neutral tests; deep local parameter tuning available |
| **Network & latency** | Relies on HTTPS (offline clips include network wait; AR streaming driver yields `<200 ms` first motion) | Local inference avoids public internet jitter and can start playback sooner in single local offline runs |
| **Cost structure** | Zero GPU capex; elastic pay-per-second billing (`$0.001–$0.002/s`) | Zero per-second API fees; requires upfront GPU hardware and ops maintenance |

![Mugen Morph production workflows for animators (Maya/Blender) and live developers (Unreal Engine/Unity)](mugen-morph-05-animation-and-live-workflows.png)

*Caption: Official workflow overview for animation production (Maya/Blender) and live interactive characters (Unreal Engine/Unity) — note the embedded "Workflow illustration" badges in the product page graphic.*

---

## 5. End-to-End Latency Budget (TTFA) & Reusable Engineering Code

In a live voice-agent loop, perceived responsiveness depends on **TTFA** (Time To First Action — from user finish speaking to first audible syllable + synchronized facial frame):

```text
TTFA = T(LLM first clause) + T(TTS first chunk) + T(facial driver) + T(network / render)
```

For a typical text-turn configuration:
* LLM first clause: `~400–800 ms`
* TTS first audio chunk: `~200–400 ms`
* **Facial expression driver:** `< 200 ms`

The upstream LLM + TTS stages already consume roughly **75%–85%** of an `800–1400 ms` turn budget. Keeping facial motion generation under `200 ms` (~`14%–25%` max share) prevents the avatar layer from dominating conversational lag.

### 5.1 FFmpeg Audio Normalization & Safe `<25s` Time Segmentation

```bash
# 1) Normalize raw speech to 16 kHz, 16-bit mono PCM WAV and trim rumble below 80 Hz
ffmpeg -i input_raw.m4a -af "highpass=f=80" -ac 1 -ar 16000 -c:a pcm_s16le clean_16k.wav

# 2) Split long clips into 25-second chunks (strictly <30s, valid WAV header in every segment)
mkdir -p segments
ffmpeg -i clean_16k.wav -f segment -segment_time 25 -c copy segments/part_%03d.wav
```

### 5.2 Python API Client: Auth, Audio Request, 61-Float Decoder & Cost Estimator

```python
import base64
import struct
import uuid
import requests

BASE_URL = "https://api.mugen3d.ai"


def get_access_token(access_key: str, secret_key: str, timeout: int = 15) -> str:
    """Step 1: Exchange Access Key / Secret Key for an accessToken."""
    resp = requests.post(
        f"{BASE_URL}/v1/access/auth",
        json={"accessKey": access_key, "secretKey": secret_key},
        timeout=timeout,
    )
    resp.raise_for_status()
    data = resp.json()
    token = data.get("accessToken") or data.get("data", {}).get("accessToken")
    if not token:
        raise RuntimeError(f"Auth response missing accessToken: {data}")
    return token


def request_mugenmorph_json(
    token: str,
    wav_path: str,
    endpoint: str = "/v1/mugen-morph/offline-mesh",
    timeout: int = 60,
) -> dict:
    """Step 2: Send a single <30s WAV/MP3 clip (Base64 <= 8 MB).
    Important: pass raw token in Authorization (no 'Bearer ' prefix).
    For compact binary transport in production, request Accept: application/x-protobuf.
    """
    with open(wav_path, "rb") as f:
        raw_audio = f.read()

    b64_audio = base64.b64encode(raw_audio).decode("ascii")
    if len(b64_audio) > 8 * 1024 * 1024:
        raise ValueError("Base64 payload exceeds 8 MB; split audio by time (<30s) first.")

    resp = requests.post(
        f"{BASE_URL}{endpoint}",
        headers={
            "Authorization": token,  # No "Bearer " prefix
            "Accept": "application/json",
            "Content-Type": "application/json",
        },
        json={"traceId": str(uuid.uuid4()), "data": b64_audio},
        timeout=timeout,
    )
    resp.raise_for_status()
    return resp.json()


def decode_mugenmorph_frames(raw_bytes: bytes) -> list[dict]:
    """Decode little-endian float32 stream: 61 floats (244 bytes) per frame."""
    bytes_per_frame = 61 * 4
    if len(raw_bytes) % bytes_per_frame != 0:
        raise ValueError(f"Buffer length {len(raw_bytes)} is not a multiple of {bytes_per_frame}")

    frames = []
    for offset in range(0, len(raw_bytes), bytes_per_frame):
        vals = struct.unpack("<61f", raw_bytes[offset : offset + bytes_per_frame])
        frames.append({
            "arkit_52": list(vals[:52]),
            "head_rot": vals[52:55],       # HeadYaw, HeadPitch, HeadRoll
            "left_eye_rot": vals[55:58],   # Left Eye Yaw, Pitch, Roll
            "right_eye_rot": vals[58:61],  # Right Eye Yaw, Pitch, Roll
        })
    return frames


def estimate_mugenmorph_cost(seconds: float) -> dict:
    """Estimate monthly marginal API cost (Oct 13, 2026 tiers; no subscription fee)."""
    if seconds < 0:
        raise ValueError("seconds must be non-negative")
    tiers = [
        (6_000, 0.0020),
        (54_000, 0.0016),
        (540_000, 0.0012),
        (float("inf"), 0.0010),
    ]
    rem, total = float(seconds), 0.0
    for cap, rate in tiers:
        if rem <= 0:
            break
        used = min(rem, cap)
        total += used * rate
        rem -= used
    return {
        "seconds": seconds,
        "minutes": round(seconds / 60.0, 2),
        "total_usd": round(total, 4),
        "effective_usd_per_sec": round(total / seconds, 6) if seconds > 0 else 0.0,
    }
```

### 5.3 Streaming Session Skeleton: Clause Splitting, Barge-In Cancellation & Frame Smoothing

```python
import asyncio
import struct
from typing import AsyncIterator, Awaitable, Callable, Protocol

PUNCT = set(".!?;:\n\u3002\uff01\uff1f\uff1b")


def split_ready_clauses(buffer: str, min_chars: int = 12) -> tuple[list[str], str]:
    """Flush short clauses on punctuation so TTS and facial motion start earlier."""
    clauses, start = [], 0
    for i, ch in enumerate(buffer):
        if ch in PUNCT and (i + 1 - start) >= min_chars:
            clauses.append(buffer[start:i + 1].strip())
            start = i + 1
    return clauses, buffer[start:]


class ExponentialSmoother:
    """Low-latency EMA smoother for 61-float frames (52 ARKit weights + 9 rotations).
    Clamps blendshapes to [0, 1] while preserving signed head/eye rotation values.
    """

    def __init__(self, alpha: float = 0.45):
        if not 0.0 < alpha <= 1.0:
            raise ValueError("alpha must be in (0, 1]")
        self.alpha = alpha
        self.prev: list[float] | None = None

    def update(self, frame_61: list[float]) -> list[float]:
        if len(frame_61) != 61:
            raise ValueError(f"Expected 61 floats per frame, got {len(frame_61)}")
        cleaned = [max(0.0, min(1.0, float(v))) for v in frame_61[:52]] + [float(v) for v in frame_61[52:]]
        if self.prev is None:
            self.prev = cleaned
            return self.prev
        self.prev = [self.alpha * c + (1.0 - self.alpha) * p for p, c in zip(self.prev, cleaned)]
        return self.prev

    def reset(self) -> None:
        self.prev = None


class StreamingDriver(Protocol):
    async def stream_drive(
        self, audio_pcm: bytes, emotion: str, cancel_event: asyncio.Event
    ) -> AsyncIterator[list[float]]:
        ...


class RealtimeAvatarSession:
    """Single-session controller with clean barge-in cancellation."""

    def __init__(self, driver: StreamingDriver, smooth_alpha: float = 0.45):
        self.driver = driver
        self.smoother = ExponentialSmoother(alpha=smooth_alpha)
        self._cancel: asyncio.Event | None = None
        self._task: asyncio.Task | None = None

    async def interrupt(self) -> None:
        """Cancel in-flight generation immediately when the user interrupts."""
        if self._cancel is not None:
            self._cancel.set()
        if self._task is not None and not self._task.done():
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass
        self.smoother.reset()

    async def speak_stream(
        self,
        llm_tokens: AsyncIterator[str],
        tts_fn: Callable[[str], Awaitable[bytes]],
        send_bytes: Callable[[bytes], Awaitable[None]],
        emotion: str = "auto",
    ) -> None:
        await self.interrupt()
        cancel_event = asyncio.Event()
        self._cancel = cancel_event

        async def _runner() -> None:
            buf = ""
            async for token in llm_tokens:
                if cancel_event.is_set():
                    return
                buf += token
                ready, buf = split_ready_clauses(buf)
                for clause in ready:
                    pcm = await tts_fn(clause)
                    async for raw_61 in self.driver.stream_drive(pcm, emotion, cancel_event):
                        if cancel_event.is_set():
                            return
                        smoothed = self.smoother.update(raw_61)
                        await send_bytes(struct.pack("<61f", *smoothed))

            if buf.strip() and not cancel_event.is_set():
                pcm = await tts_fn(buf.strip())
                async for raw_61 in self.driver.stream_drive(pcm, emotion, cancel_event):
                    if cancel_event.is_set():
                        return
                    smoothed = self.smoother.update(raw_61)
                    await send_bytes(struct.pack("<61f", *smoothed))

        self._task = asyncio.create_task(_runner())
        await self._task
```

---

## 6. Official Unity & Unreal Engine Plugins (Quick Start)

### Unity (2020.3 LTS+, Built-in / URP / HDRP — MIT License)

* **Repository:** `https://github.com/sumeurai/MugenMorph-For-Unity`
* **Install via UPM Git URL:** `Window → Package Manager → + → Install package from git URL`:
  ```text
  https://github.com/sumeurai/MugenMorph-For-Unity.git?path=/Mugen3D
  ```
* **Configure Keys:** `Tools → Mugen3D → API Settings` (saved in Editor preferences; excluded from player builds).
* **Minimal C# snippet** (supports ARKit substring naming and `Mesh{n}` indexed aliases, plus multi-character registration and `Interrupt()`):

```csharp
using Mugen3D;
using Mugen3D.API;
using Mugen3D.MugenMorph;
using UnityEngine;

public class MyMugenMorphSetup : MonoBehaviour
{
    [SerializeField] SkinnedMeshRenderer[] faceMeshes;
    [SerializeField] Transform rootBone;

    void Start()
    {
        MugenMorphManager.GetInstance().RegisterModel(
            id: 0, sex: Sex.Female,
            skinnedMeshRenderers: faceMeshes,
            RootBone: rootBone,
            motionType: MotionType.ARKit);
        APIManager.Instance.Login();
    }

    public void PlayWav(byte[] wavBytes)
    {
        MugenMorphManager.GetInstance().PlayFromAudio(
            wavBytes,
            onSuccess: () => Debug.Log("MugenMorph started"),
            onError: err => Debug.LogError(err));
    }
}
```

### Unreal Engine (UE 5.3+, Native MetaHuman RigLogic)

* **Repository:** `https://github.com/sumeurai/MugenMorph-For-UE` (also distributed via Fab)
* **4-step setup:**
  1. Copy `Mugen3D` into your project's `Plugins/` directory and enable `Mugen3D`, `LiveLink`, `AudioCapture`, and `RigLogic`.
  2. Enter `Access Key` and `Secret Key` under `Edit → Project Settings → Mugen3D → MugenMorph API`.
  3. Run `Mugen3D → Create MugenMorph Demo Level` and place your MetaHuman or ARKit-named character.
  4. Select the character and run `Mugen3D → Setup MugenMorph on Selected Actor` — this attaches `UMugenMorphComponent` and maps ARKit names onto MetaHuman `CTRL_expressions_*` curves before `RigLogic`. Hit Play and press `J` (local WAV) or `R` (mic record).

---

## 7. 3-Minute Developer Test Checklist & Upcoming 2D Open-Source Release

The web demo is currently aimed at developer evaluation ahead of the **2D open-source release**:

* **English Developer Preview:** `https://mugen-morph.mugen3d.ai` *(desktop browser recommended for 3DGS)*
* **API Console & Credentials:** `https://mugen3d.ai/api/developers/mugenmorph`

![Mugen Morph English interactive workspace — Talking photo, 3DGS character, and ARKit facial animation tabs](mugen-morph-06-talking-photo-workspace.png)

*Caption: Interactive web workspace showing text (`0/100` chars) or audio input (`WAV / MP3 / M4A · Up to 30 seconds`), voice/language/expression controls, and three output tabs.*

### Suggested 3-Minute Evaluation Flow

1. **Test pure lip sync on the ARKit white mesh first:** Switch to **ARKit facial animation** and feed a clip with plosives (`p / b / m`) and natural pauses. Inspecting without skin textures makes timing accuracy easy to judge.
2. **Compare emotions on Talking Photo:** Run the same short line across expressions (`Calm`, plus `joy`, `anger`, `surprise`, etc.) to evaluate brow, eye, and cheek coordination.
3. **Check 3DGS & live interaction on desktop:** Open the **3DGS character** tab and live conversation mode on a desktop GPU browser to test interactive camera rotation while speaking, plus stop/reconnect behavior. *(For mobile end-users, consider falling back to 2D rendering.)*

### Help Shape the 2D Open-Source Release

Before we publish the **2D driver repository**, what would make day-one adoption easiest in your stack? Drop a reply with `A / B / C / D` (or describe your current pipeline bottleneck):

* **`A.`** One-command Docker + FastAPI streaming WebSocket demo
* **`B.`** ONNX / TensorRT inference scripts tuned for consumer GPUs
* **`C.`** End-to-end LLM + TTS + facial driver voice-agent template
* **`D.`** Blender / Maya importer script for 61-float ARKit keyframes

---

## 8. FAQ

**Q: How large is the facial expression model and why `<100M` parameters?**
A: The expression generation model has **73.1M parameters (`<100M`)** using an autoregressive streaming design, enabling ~6–7 s generation per minute of audio and `<200 ms` first motion output during live dialogue.

**Q: How is the Mugen Morph API billed?**
A: As recorded on October 13, 2026, pricing has no monthly fee or minimum commitment and uses marginal monthly audio-duration tiers (resetting the 1st of each month): `$0.0020/s` (1–6,000 s), `$0.0016/s` (6,001–60,000 s), `$0.0012/s` (60,001–600,000 s), and `$0.0010/s` (>600,000 s). Confirm live rates inside the developer dashboard.

**Q: Why does each decoded frame contain 61 floats instead of 52?**
A: Each little-endian `float32` frame (`244 bytes`) packs 52 standard ARKit blendshapes (`0..51`) followed by 3 head rotation channels (`52..54`) and 6 left/right eye rotation channels (`55..60`).

**Q: How should I handle audio longer than 30 seconds?**
A: Keep every API payload `wav/mp3`, `<30 s`, and `≤ 8 MB` after Base64 encoding. Never slice raw bytes — use FFmpeg (`-f segment -segment_time 25 -c copy`) so every chunk keeps a valid audio header.

**Q: Are the 2D models already open source?**
A: The **Unity (MIT)** and **Unreal Engine** plugins are already on GitHub, while the **2D driver pipeline is planned for open source** and currently in developer preview. The repository URL and license details will be posted once released.
