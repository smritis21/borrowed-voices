<p align="center">
  <img src="docs/assets/banner.jpg" alt="Borrowed Voices: a songbird rising from a gramophone on ribbons of colour. Record a sound, RAVE rebuilds it, live-code it into a beat." width="100%">
</p>

<p align="center">
  <img alt="Neural model: RAVE v1" src="https://img.shields.io/badge/neural%20model-RAVE%20v1-9b2f4c?style=flat-square&labelColor=fbe9e2">
  <img alt="Trained on ESC-50" src="https://img.shields.io/badge/trained%20on-ESC--50-9b2f4c?style=flat-square&labelColor=fbe9e2">
  <img alt="Server: FastAPI + TorchScript" src="https://img.shields.io/badge/server-FastAPI%20%2B%20TorchScript-1f6470?style=flat-square&labelColor=fbe9e2">
  <img alt="Live coding: Strudel" src="https://img.shields.io/badge/live%20coding-Strudel-1f6470?style=flat-square&labelColor=fbe9e2">
  <a href="https://smritis21.github.io/borrowed-voices/"><img alt="Website: live" src="https://img.shields.io/badge/website-live-9b2f4c?style=flat-square&labelColor=fbe9e2"></a>
  <img alt="Licence: non-commercial" src="https://img.shields.io/badge/licence-non--commercial-6e2f17?style=flat-square&labelColor=fbe9e2">
</p>

<p align="center">
  <a href="https://smritis21.github.io/borrowed-voices/"><b>Website</b></a> ·
  <a href="https://smritis21.github.io/borrowed-voices/demo/"><b>Live demo</b></a> ·
  <a href="#watch">Watch</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#findings">Findings</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#run-it-online">Run it online</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#good-to-know">Good to know</a> ·
  <a href="#credits-and-licences">Credits</a> ·
  <a href="#team">Team</a>
</p>

---

**Borrowed Voices** is an interactive neural-audio installation. You give it a short everyday sound (a knock on the table, footsteps, typing, a clap) and a **RAVE** model trained on the **ESC-50** environmental-sound dataset rebuilds it in its own voice. The result drops straight into a **Strudel** live-coding editor, where it loops as a beat you can rewrite while it plays.

It runs in any modern browser, needs nothing installed on the visitor's side, and works fully offline on a single laptop, so it is ready for an exhibition floor as well as the open web.

**Try it now:** [https://smritis21.github.io/borrowed-voices/demo/](https://smritis21.github.io/borrowed-voices/demo/) · **Project website:** [https://smritis21.github.io/borrowed-voices/](https://smritis21.github.io/borrowed-voices/)

## Watch

<p align="center">
  <a href="https://smritis21.github.io/borrowed-voices/watch/">
    <img src="docs/assets/media/pitch-poster.jpg" alt="Watch the 72-second narrated pitch: every sound can become an instrument" width="80%">
  </a>
</p>

<p align="center"><a href="https://smritis21.github.io/borrowed-voices/watch/"><b>Watch the 72-second narrated pitch</b></a></p>

Eight narrated clips of under ten seconds each, with the real audio underneath: a blackbird and a pig remade by RAVE, two birds blended in latent space, a toothbrush turned into a shaker, and *A Day in the House*, the track built from remade everyday sounds.

## What it does

| | Step | What you see and hear |
| --- | --- | --- |
| 🎙️ | **Record** | Capture up to 4 seconds from the microphone, or upload a clip. |
| 🧠 | **Rebuild** | The model encodes the sound and decodes it again. Play the original and the RAVE version side by side. |
| 🥁 | **Play** | The RAVE version loops inside a Strudel pattern with drums. Edit the code and the beat changes live. |

## How it works

```mermaid
flowchart LR
    subgraph B["Browser · docs/index.html"]
        R["🎙️ Record or upload"] --> C["🔊 Original vs RAVE"]
        C --> S["🥁 Strudel live code + beat"]
    end
    subgraph M["Model server · server/app.py"]
        P["Resample to 48 kHz mono"] --> X["RAVE v1 TorchScript<br/>model(x)"]
        X --> N["Normalise and return WAV"]
    end
    R -- "WAV clip" --> P
    N -- "WAV result" --> C
```

The website is static HTML, so it can be hosted anywhere (GitHub Pages works out of the box). The model runs in a small FastAPI server, either on your own laptop or on a hosted service such as a Hugging Face Space.

| Part | What it is |
| --- | --- |
| [`docs/`](docs/) | The website: [home](docs/index.html), [demo](docs/demo/index.html) (recorder, comparison player, Strudel editor), [watch](docs/watch/index.html), [pipeline](docs/pipeline/index.html) and [docs](docs/docs/index.html). |
| [`server/app.py`](server/app.py) | FastAPI server that runs the model. Endpoints: `/health`, `/reconstruct`. |
| [`server/Dockerfile`](server/Dockerfile) | Container image for hosting the server online. |
| [`server/start_demo.bat`](server/start_demo.bat) | One-click setup and start on Windows. |
| [`tools/make_dummy_model.py`](tools/make_dummy_model.py) | A stand-in model with RAVE's interface, for testing without the real one. |

## Findings

> **When AI remakes a recording, what is worth keeping?**
> RAVE encodes a sound, compresses it into a small learned space and rebuilds it. What comes back keeps the *shape* of the original and redraws its *surface*.

<table>
<tr>
<td width="33%" valign="top">

#### 🐦 Birdsong
**5.233 ± 0.737**<br>
<sub>spectral distance · 50 held-out clips</sub>

| Species | Distance |
| --- | --- |
| Blackbird | 4.57 |
| Nightingale | 4.88 |
| Robin | 5.31 |
| Wren | 6.26 |

The melody's main contour survives; fine detail blurs. The wren's rapid, high notes lose the most.

<sub>RAVE v2 · 32 kHz · 4 species · 2,190 train / 250 held-out</sub>

</td>
<td width="33%" valign="top">

#### 🐖 Everyday sounds
**11.06**<br>
<sub>spectral distance · one held-out clip per category</sub>

The rhythm of a pig's grunts survives; their texture is redrawn.

2,000 sounds became **50 sample banks**, which we used to compose *A Day in the House* (116 BPM · 4:08) in Strudel.

<sub>RAVE v1 · ESC-50 · 50 categories × 40 · 1,600 train / 400 test</sub>

</td>
<td width="33%" valign="top">

#### 🔀 Latent space
**5 blends**<br>
<sub>α = 0 · .25 · .5 · .75 · 1</sub>

Morphing a blackbird into a nightingale by moving through the model's learned space, not by crossfading the audio.

</td>
</tr>
</table>

Lower spectral distance means a closer copy. The bird and ESC-50 models use different settings, so compare scores within a domain, not across. Our starting point was a reproduction of RAVE v1 on VCTK speech (3M steps).

**Takeaway:** neural synthesis expands the palette of sounds; live coding gives them structure.

## Quick start

The most reliable setup runs everything on one laptop. The server also serves the page, so one command is all you need, and no internet connection is required.

### 1. Export the model (once)

In your RAVE v1 environment, export a **non-cached** TorchScript model:

```bash
python export_rave.py --run /path/to/esc50_7day_run --fidelity 0.99 --name esc50_7day_099
# produces rave_esc50_7day_099.ts
```

Copy the `.ts` file into `server/models/`.

> [!WARNING]
> Model files are large. GitHub rejects files over 100 MB, so keep them out of the repository (or use Git LFS).

### 2. Install and run

```bash
cd server
python -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export RAVE_MODEL=models/rave_esc50_7day_099.ts
# Windows PowerShell: $env:RAVE_MODEL="models/rave_esc50_7day_099.ts"

uvicorn app:app --host 0.0.0.0 --port 7860
```

> [!TIP]
> On Windows, double-click `server/start_demo.bat` instead: the first run sets up everything for you.

### 3. Open it

Go to **http://localhost:7860/demo/** in Chrome or Edge (the rest of the website is served too, from http://localhost:7860/). The status pill above the title should say **Model ready**.

> [!TIP]
> - Strudel and its drum samples load from the internet. Offline, the page switches to its built-in beat player automatically.
> - In a noisy room, use a headset or a close microphone.
> - No model yet? Run `python tools/make_dummy_model.py server/models/dummy.ts` and set `RAVE_MODEL=models/dummy.ts`.

## Run it online

Host the page and the model server separately, then point one at the other.

<details open>
<summary><b>1 · Page on GitHub Pages</b></summary>

<br>

The workflow in `.github/workflows/pages.yml` publishes `docs/` on every push to `main`. The site appears at:

```text
https://<user>.github.io/<repo>/
```

</details>

<details open>
<summary><b>2 · Server on a Hugging Face Space</b></summary>

<br>

1. Create a new Space with **Docker** as the SDK.
2. Upload the contents of `server/`, with your model saved as `models/rave.ts` (Spaces store large files with Git LFS).
3. Optionally set `ALLOWED_ORIGINS=https://<user>.github.io`.
4. Once it is running, the server lives at `https://<user>-<space>.hf.space`.

</details>

<details open>
<summary><b>3 · Connect them</b></summary>

<br>

Open the page with the server address in the URL:

```text
https://<user>.github.io/<repo>/demo/?server=https://<user>-<space>.hf.space
```

or paste the address under the settings button on the demo page; it is remembered for next time. An https page can also talk to a server on `http://localhost:7860` on the same computer, which is handy for testing.

</details>

## Configuration

The server reads these environment variables:

| Variable | Default | Meaning |
| --- | --- | --- |
| `RAVE_MODEL` | `models/rave.ts` | Exported TorchScript model |
| `MAX_SECONDS` | `8` | Longest clip accepted (the page records up to 4 s) |
| `ALLOWED_ORIGINS` | `*` | Web origins allowed to call the server |
| `TORCH_THREADS` | `4` | CPU threads for inference |

## Good to know

- **Record, then convert.** The page captures a short clip and transforms it; it is not real-time streaming.
- **Nothing is stored.** Audio is processed in memory and discarded after the response.
- **Stochastic, but repeatable.** RAVE's output varies by nature; the server fixes the random seed (42) per request so the same clip gives the same result.
- **Browser support.** Recording is tested in Chrome and Edge.

## Credits and licences

| Component | Licence | Reference |
| --- | --- | --- |
| [RAVE](https://github.com/acids-ircam/RAVE) | CC BY-NC 4.0 | Caillon & Esling, 2021 |
| [ESC-50](https://github.com/karolpiczak/ESC-50) | CC BY-NC | Piczak, 2015 |
| [BirdSet](https://huggingface.co/datasets/DBD-research-group/BirdSet) | see dataset | Rauch et al., 2025 |
| [Strudel](https://strudel.cc) | AGPL-3.0 | Loaded from its CDN |

Because the model is trained on ESC-50 with RAVE, **Borrowed Voices is for non-commercial use only.** Keep forks public and non-commercial. The banner artwork is illustrative.

## Team

**Smriti Sridhar** · **Juan Sebastián Meléndez G.**
