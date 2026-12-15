<h1 align="center">sRTX</h1>

<p align="center"><b>NVIDIA RTX Video and Maxine video effects as native Nuke nodes.</b><br>
Upscale, frame generation, SDR to HDR, artifact removal, denoise and an AI matte, right in the
node graph: seven nodes, float in and float out, highlights kept.</p>

<p align="center">
  <a href="https://github.com/AlesUshakou/sRTX/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/AlesUshakou/sRTX?style=flat-square&color=76b900"></a>
  <img alt="Nuke 15.1 | 16.1 | 17.0 | 17.1" src="https://img.shields.io/badge/Nuke-15.1%20%7C%2016.1%20%7C%2017.0%20%7C%2017.1-f26a21?style=flat-square">
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-0078d4?style=flat-square">
  <a href="#linux-beta"><img alt="Linux x64 beta" src="https://img.shields.io/badge/Linux-x64%20beta-555555?style=flat-square"></a>
  <img alt="NVIDIA RTX" src="https://img.shields.io/badge/GPU-NVIDIA%20RTX-76b900?style=flat-square">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square"></a>
</p>


<p align="center">
  <a href="https://github.com/AlesUshakou/sRTX/releases/latest"><b>⬇ Download the latest release</b></a>
  &nbsp;·&nbsp; <a href="#the-nodes">The nodes</a>
  &nbsp;·&nbsp; <a href="#install">Install</a>
  &nbsp;·&nbsp; <a href="#linux-beta">Linux (beta)</a>
  &nbsp;·&nbsp; <a href="#troubleshooting">Troubleshooting</a>
</p>

Native Nuke plugins (NDK) over the NVIDIA Video Effects SDK. Each node takes a float plate, handles
the colour encoding the NVIDIA models expect (display-referred 0..1) and gives float back; values above 1
keep their level instead of coming back as flat white. `sRTX-vX.Y-win64.zip` covers Nuke 15.1, 16.1, 17.0
and 17.1 on Windows x64. A **Linux beta** of the three RTX Video nodes is a separate download:
see [Linux (beta)](#linux-beta).

<p align="center"><img src="docs/collage.png" alt="The seven sRTX node panels" width="100%"></p>

| Node | What it does | NVIDIA component |
|---|---|---|
| [**sRTXSuperRes**](#srtxsuperres) | Upscale up to 4x, or denoise / deblur at the same size, 19 modes | RTX Video Super Resolution |
| [**sRTXFrameGen**](#srtxframegen) | Rebuild bad frames, frame-rate multiplication, slow motion, retime curve | RTX Video Frame Generation |
| [**sRTXVideoHDR**](#srtxvideohdr) | SDR to HDR: PQ, HLG, or linear Rec.709 / Rec.2020 / ACES | RTX Video HDR (TrueHDR) |
| [**sRTXArtifactReduction**](#srtxartifactreduction) | Removes blocking, ringing and mosquito noise of encoded video | Maxine Artifact Reduction |
| [**sRTXDenoise**](#srtxdenoise) | Temporal denoiser for camera noise | Maxine Video Noise Removal |
| [**sRTXGreenScreen**](#srtxgreenscreen) | Matte of the people in the frame, into the alpha | Maxine AI Green Screen |
| [**sRTXUpscale**](#srtxupscale) | 1.33x .. 4x upscale: AI Super Res (float) or fast Upscaler with sharpen | Maxine Super Resolution / Upscaler |

> Not affiliated with or endorsed by NVIDIA. The plugins only drive NVIDIA's runtime; the runtime itself is
> NVIDIA software and is **not included** in this download (see [Install](#install)).

## Requirements

| | |
|---|---|
| OS | Windows 10 / 11, x64 |
| Nuke | 15.1, 16.1, 17.0 or 17.1 (NukeX / Studio work the same) |
| GPU | NVIDIA RTX (Turing or newer). **Tested on RTX PRO 6000 Blackwell.** |
| Driver | 570.65 or newer |
| RTX Video nodes | NVIDIA's `nvidia-vfx` runtime, **not included**: `sRTX\get_runtime.bat` downloads it |
| Maxine nodes | The **NVIDIA Video Effects SDK** (0.7.x) installed on the machine, **not included**: [NVIDIA's download page](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-sdk/resources/), one installer per GPU architecture |

## The nodes

### sRTXSuperRes

NVIDIA **RTX Video Super Resolution**: upscale up to 4x, or denoise / deblur at the same size.

<p align="center"><img src="docs/sRTXSuperRes.png" alt="sRTXSuperRes panel" width="600"></p>

- **mode** (19): `Upscale` Low..Ultra for compressed video (cleans compression artifacts while upscaling),
  `High bitrate` Low..Ultra for clean sources (default Ultra), `Streaming`, `Denoise` and `Deblur` at the
  same size, `Bicubic` as a baseline.
- **output size**: `scale` (1..4) or a fixed `format`; **strength** 0..1.
- **input colorspace**: `sRGB (linear in Nuke)`, `gamma 2.4` or `none`; **bit depth** 10 bit (default) or 8 bit.
- **keep highlights**: values above 1 get their level back; **process alpha**: alpha through a second pass.

1080p to 4K in 3.5 ms for the effect alone; in Nuke about 230 ms per frame with the plate fetch and a 4K
EXR write (RTX PRO 6000).

### sRTXFrameGen

NVIDIA **RTX Video Frame Generation**: new frames between existing ones.

<p align="center"><img src="docs/sRTXFrameGen.png" alt="sRTXFrameGen panel" width="600"></p>

- **rebuild frames** (default): go to a bad, flashing, dropped or duplicated frame and press **this frame**.
  A key appears on the timeline and the frame is generated from the nearest good frames around it; several
  keyed frames in a row are each generated at their own position. **clear all** removes every key.
- **multiplier** (2x..8x): the frame range grows M times, every M-th frame is an original.
- **speed**: e.g. 0.5 = 2x slow motion. **frame curve**: animate `input frame` for a retime, Kronos style.
- **detect shot changes** and **cut frames**: no in-betweens across a cut.
- **keep highlights**: values above 1 and below 0 survive the 0..1 effect through an invertible curve and
  move with the picture (highlights up to 8.0 measured).

Integer input times pass the original frame through untouched. 7 ms per generated 1080p frame for the
effect alone.

### sRTXVideoHDR

NVIDIA **RTX Video HDR** (TrueHDR): SDR footage to HDR.

<p align="center"><img src="docs/sRTXVideoHDR.png" alt="sRTXVideoHDR panel" width="600"></p>

- **peak luminance** 400..2000 nits, **contrast**, **saturation**, **middle gray**, **debanding**.
- **output**: `PQ Rec.2020 (HDR10 signal)`, `HLG Rec.2020 (1000 nits)`, or display light as
  `linear Rec.2020 / Rec.709 / ACEScg / ACES2065-1`, divided by **nits per 1.0** (100 = SDR reference
  white, 203 = BT.2408 HDR reference white).
- Defaults (400 nits, saturation 50, middle gray 51, linear Rec.709, 250 nits per 1.0) were tuned by eye on
  a production shot.

Alpha and other layers pass through.

### sRTXArtifactReduction

NVIDIA **Maxine Artifact Reduction**: removes blocking, ringing and mosquito noise of encoded video at the
same size.

<p align="center"><img src="docs/sRTXArtifactReduction.png" alt="sRTXArtifactReduction panel" width="600"></p>

- **mode**: `conservative` (keeps detail, higher-bitrate sources) or `aggressive` (low-bitrate sources).
- **keep levels** (on): the model also brightens upper mid-tones; the node takes its tone shift off, so
  only the fine detail (where the artifacts live) comes from the model.
- **mix**, **input colorspace**, **keep highlights**. Frames above 1920x1080 go through the model in
  overlapping tiles.

### sRTXDenoise

NVIDIA **Maxine Video Noise Removal**: a temporal denoiser for camera noise.

<p align="center"><img src="docs/sRTXDenoise.png" alt="sRTXDenoise panel" width="600"></p>

- **mode**: `preserve texture` or `strong`.
- **history** (default 3, up to 8): every output frame starts from an empty state and feeds `history`
  earlier frames first, so a frame renders the same in any order: viewer scrubbing, farm chunks.
- **mix**, **input colorspace**, **keep highlights**; large frames in tiles.

### sRTXGreenScreen

NVIDIA **Maxine AI Green Screen**: a matte of the people in the frame without a green screen. The rgb
passes through, the matte goes to the alpha. A webcam-grade segmentation: good for a garbage matte or a
quick isolation, not for final edges.

<p align="center"><img src="docs/sRTXGreenScreen.png" alt="sRTXGreenScreen panel" width="600"></p>

- **mode**: `quality` or `performance`; **history** (default 2) as in sRTXDenoise.
- Input from 288 px high up to 3840x2160.

### sRTXUpscale

NVIDIA **Maxine Super Resolution and Upscaler**: 1.33x, 1.5x, 2x, 3x or 4x. A different (older) model than
sRTXSuperRes.

<p align="center"><img src="docs/sRTXUpscale.png" alt="sRTXUpscale panel" width="600"></p>

- **method**: `Super Res: conservative / aggressive` (AI, float, also cleans compression; tiles above the
  model's size limit) or `Upscale (fast, sharpen)` (any size, 8 bit, **sharpen** 0..1).
- Alpha is resized bilinearly.

## Install

> ⚠️ **NVIDIA's runtime is not in this download.** It is NVIDIA software, so it is **not redistributed**
> with the plugins, and **the nodes do nothing without it**. Step 2 gets it.

1. Download `sRTX-vX.Y-win64.zip` from the
   [latest release](https://github.com/AlesUshakou/sRTX/releases/latest) (not GitHub's "Source code"
   archive, it holds only this README) and unzip it. You get one folder, `sRTX`:

   ```
   sRTX\
     get_runtime.bat             downloads NVIDIA's runtime for all RTX Video nodes, checks the Maxine SDK (step 2)
     check_sdk.bat               the Maxine SDK check alone
     init.py, menu.py            add the node folders and the sTools > sRTX menu in the Nodes toolbar
     sTools.png                  the menu icon
     sRTXSuperRes\               RTX Video nodes: runtime\ (NVIDIA DLLs land here)
     sRTXFrameGen\
     sRTXVideoHDR\
     sRTXArtifactReduction\      Maxine nodes (use the installed NVIDIA Video Effects SDK)
     sRTXDenoise\
     sRTXGreenScreen\
     sRTXUpscale\
       15.1\ 16.1\ 17.0\ 17.1\   the plugin per Nuke version (in every node folder)
       init.py, README.md
   ```

2. Double-click **`sRTX\get_runtime.bat`**:
   - **RTX Video nodes** (sRTXSuperRes, sRTXFrameGen, sRTXVideoHDR): it downloads NVIDIA's `nvidia-vfx`
     0.2.0.0 wheel from [pypi.nvidia.com](https://pypi.nvidia.com/nvidia-vfx/) once (about 420 MB), checks
     its SHA-256 and puts only the DLLs each node needs into that node's `runtime\`. By downloading you
     accept NVIDIA's terms. Nothing to download by hand for these three. (Each of their folders also has its own
     `get_runtime.bat`.)
   - **Maxine nodes** (sRTXArtifactReduction, sRTXDenoise, sRTXGreenScreen, sRTXUpscale): they need the
     **NVIDIA Video Effects SDK**, which you download **by hand** from NVIDIA and install on every machine that
     renders these nodes. The end of `get_runtime.bat` (or `check_sdk.bat`) detects your GPU and prints the
     exact file to take. What to download:

     1. Open NVIDIA's page
        [Broadcast SDK - Download Resources](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-sdk/resources/).
     2. Find the section **Video Effects**, **Version 0.7.6**.
     3. Click the link for your GPU (one installer per GPU architecture, about 760-780 MB each):

        | Your GPU | Link on NVIDIA's page | File |
        |---|---|---|
        | GeForce RTX 50, RTX PRO Blackwell | *For NVIDIA GeForce RTX 50 Series* | [`nvidia_video_effects_sdk_installer_v0.7.6_blackwell.exe`](https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.6_blackwell.exe) |
        | GeForce RTX 40, RTX Ada (RTX 2000-6000 Ada) | *For NVIDIA GeForce RTX 40 Series or NVIDIA RTX Ada Generation GPUs* | [`nvidia_video_effects_sdk_installer_v0.7.6_ada.exe`](https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.6_ada.exe) |
        | GeForce RTX 30, RTX A2000-A6000 | *For NVIDIA GeForce RTX 30 Series or NVIDIA RTX Ampere Generation GPUs* | [`nvidia_video_effects_sdk_installer_v0.7.6_ampere.exe`](https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.6_ampere.exe) |
        | GeForce RTX 20, Quadro RTX | *For NVIDIA GeForce RTX 20 Series or NVIDIA Quadro RTX* | [`nvidia_video_effects_sdk_installer_v0.7.6_turing.exe`](https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.6_turing.exe) |

     4. Run the installer with the defaults, then restart Nuke.

     Not needed: *Version 1.3.0.0 - For NVIDIA RTX Spark Series* (another platform), the **Audio Effects** and
     **AR** sections, and the NVIDIA Broadcast app. By downloading you accept NVIDIA's terms.
3. Put the `sRTX` folder somewhere on your Nuke plugin path, usually `C:\Users\<you>\.nuke\`, and add to
   `C:\Users\<you>\.nuke\init.py` (create the file if it does not exist):

   ```python
   nuke.pluginAddPath('./sRTX')
   ```

4. Restart Nuke. The nodes are in the **sTools** menu of the Nodes toolbar (the sTools icon), submenu
   **sRTX**, or press Tab and type the name.

Studio / pipeline install: any directory on `NUKE_PATH` works the same way. Each node folder's own
`init.py` picks the build for the running Nuke; if there is none, the Nuke console says
`sRTX...: no build for Nuke X.Y`.

## Linux (beta)

`sRTX-vX.Y-beta-linux64.zip`: the three **RTX Video** nodes (sRTXSuperRes, sRTXFrameGen, sRTXVideoHDR) for
Nuke 15.1, 16.1, 17.0 and 17.1 on Linux x86_64. The four Maxine nodes are Windows only: NVIDIA's Linux
Video Effects SDK is a server product (NGC account, data-centre GPU models, NVIDIA AI Enterprise terms), not
something a workstation user can just install.

**What is tested.** The plugins are built on AlmaLinux 8 with gcc 11.2.1, the platform Foundry builds Linux
Nuke with.

| | Result |
|---|---|
| **sRTXSuperRes**, **sRTXVideoHDR**, **sRTXFrameGen** on a Linux workstation | ✅ all three work: Nuke 17.1, Linux Mint 22.3, GeForce RTX 4070 Ti, driver 620.73 (reported by a tester) |
| Linux Nuke 16.1v5 under WSL2, RTX PRO 6000 Blackwell: nodes load, `get_runtime.sh`, sRTXFrameGen bit-identical to the Windows build | ✅ |
| A node created before `get_runtime.sh` ran works once the runtime is there | ✅ |
| WSL2 itself | ⚠️ sRTXFrameGen only: under WSL2 NVIDIA's NGX does not create the SuperRes / VideoHDR models (`NvVFX_Load` error) |

It is still a beta: one workstation so far. If you run it, please tell how it went in
[Issues](https://github.com/AlesUshakou/sRTX/issues) (distribution, Nuke version, GPU, driver).

**Requirements:** Linux x86_64 with glibc 2.28 or newer (Rocky / Alma / RHEL 8 and later, as Nuke itself),
NVIDIA RTX GPU, NVIDIA driver 570.65 or newer, `curl` or `wget`, `python3` or `unzip`.

**Install:**

1. Download `sRTX-vX.Y-beta-linux64.zip` from the
   [releases](https://github.com/AlesUshakou/sRTX/releases) and unzip it. You get one folder, `sRTX`:

   ```
   sRTX/
     get_runtime.sh              downloads NVIDIA's runtime for the three nodes (step 2)
     init.py, menu.py            add the node folders and the sTools > sRTX menu in the Nodes toolbar
     sTools.png                  the menu icon
     sRTXSuperRes/  sRTXFrameGen/  sRTXVideoHDR/
       15.1/ 16.1/ 17.0/ 17.1/   the plugin (.so) per Nuke version
       runtime/                  NVIDIA libraries land here
       init.py, README.md
   ```

2. Run `bash sRTX/get_runtime.sh`. It downloads NVIDIA's `nvidia-vfx` 0.2.0.0 wheel for Linux from
   [pypi.nvidia.com](https://pypi.nvidia.com/nvidia-vfx/) once (about 420 MB), checks its SHA-256 and puts only
   the libraries each node needs into that node's `runtime/`. By downloading you accept NVIDIA's terms.
   Nothing to download by hand.
3. Put the `sRTX` folder into `~/.nuke/` and add to `~/.nuke/init.py`:

   ```python
   nuke.pluginAddPath('./sRTX')
   ```

4. Restart Nuke. The nodes are in the **sTools** menu of the Nodes toolbar, submenu **sRTX**, or press Tab and
   type the name.

## Notes

- The first frame in a session loads the model: about 1 s, up to 15-17 s the very first time on a machine
  while the driver builds its engine.
- Temporal nodes (sRTXDenoise, sRTXGreenScreen) give the same frame in any render order.
- Maxine models get their outermost pixels wrong; every frame goes through them with a mirrored margin of
  24 px, so edges are clean.
- Results are bit-identical in Nuke 15.1, 16.1, 17.0 and 17.1.
- Each node folder has its own README.md with every knob and the measurements.

## Troubleshooting

| Message / symptom | Meaning |
|---|---|
| `Unknown command sRTX...` | The `sRTX` folder is not on the plugin path, or no build for this Nuke version (see the console). |
| `NVIDIA runtime file not found` (RTX Video nodes) | `sRTX\get_runtime.bat` (Linux: `sRTX/get_runtime.sh`) has not run, or `runtime dir` points elsewhere. |
| Linux: `NvVFX_Load` error on sRTXSuperRes / sRTXVideoHDR | NVIDIA's NGX could not create the model. Known under WSL2 (use a native Linux install); otherwise check the driver (570.65+) and please report it in Issues. |
| `NVIDIA Video Effects SDK not found` (Maxine nodes) | Install the SDK; run `check_sdk.bat` to see what is missing. |
| A Maxine model fails to load | The installed SDK is for another GPU architecture: `check_sdk.bat` names the right installer. |
| `the input must be at least ... pixels` | Artifact Reduction / Upscale need 90 px, Denoise 80 px, Green Screen 288 px high. |

## Credits

- NVIDIA RTX Video (Super Resolution, Frame Generation, HDR) and NVIDIA Maxine Video Effects - NVIDIA
  Corporation.
- Plugins: Aleš Ushakou, 2026 — [LinkedIn](https://www.linkedin.com/in/ale%C5%A1-ushakou-84250814) ·
  [GitHub](https://github.com/AlesUshakou). See also [sNeuralRender](https://github.com/AlesUshakou/sNeuralRender)
  (NVIDIA DLSS 5 Neural Rendering in Nuke).

## License

The plugins are MIT licensed (see `LICENSE`). NVIDIA components are NVIDIA software under NVIDIA's terms and
are not part of this download. RTX and Maxine are trademarks of NVIDIA Corporation.
