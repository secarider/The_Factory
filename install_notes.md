![The_Factory Logo](TheFactory.png)
# THE_FACTORY

Factory Automates Complex, Repetitive Workflows Such As Intro Detection, Clean Cutting, Subtitle Handling, Metadata Repair, And Batch Normalization—While Preserving Original Files At Every Stage.

---
# SMCUT — SmartCut-Based Intro Removal System

![SmartCut_Logo](logo_head.png)

Inspired by [SmartCut](https://github.com/skeskinen/smartcut).

Support them here: [Smart Media Cutter](https://smartmediacutter.com/).

---

**Installation notes aligned with THE_FACTORY V245.23 — dependency graceful degradation hotfix.**

These commands are for Debian/Ubuntu/Linux Mint and compatible apt-based distributions. Other Linux distributions require their equivalent packages. The required commands and Python imports are the same.

## Notes

- ffprobe and ffplay normally ship with ffmpeg.
- df is normally provided by coreutils.
- findmnt is normally provided by util-linux.
- mkvpropedit is included with mkvtoolnix.
- Smart Media Cutter (SMC) is Factory's preferred cutting engine. The older pipx SmartCut and PATH fallback are no longer supported.
- Python 3 is a core startup requirement because shared media helpers use its standard library.
- SceneDetect and the five specialized Python fingerprinting modules are **feature dependencies, not startup requirements**. Missing or unusable modules restrict only dependent operations.
- Existing CSV-driven cuts, manual trims, FFmpeg joins and other unaffected operations remain available without fingerprinting support, subject to their own dependencies.
- Smart Media Cutter is required for SMC-driven operations, but its absence does not prevent Factory from starting or performing unrelated operations.
- Most Factory workflows prefer MKV whenever practical. You Should Too.
- less is OPTIONAL; note screens can fall back to plain cat behavior.
- iconv is OPTIONAL; some detox/transliteration behavior may be reduced without it.

---

## Installation

### Core Install (Startup)

For a minimal Factory installation on Debian/Ubuntu/Linux Mint:

```bash
sudo apt update && sudo apt install -y ffmpeg bc gawk sed grep coreutils python3
```

The startup check requires `ffmpeg`, `ffprobe`, `bc`, `awk`, `sed`, `grep`, `df` and `python3`. This is not a complete installation for every workflow; install feature tools as needed.

### Full Install (Recommended)

For all fingerprinting modes, SceneDetect and the additional optional Linux-side tools, install the following packages first:

```bash
sudo apt update && sudo apt install -y ffmpeg bc gawk sed grep coreutils \
    python3 python3-pip pipx mkvtoolnix util-linux less \
    python3-opencv python3-pil python3-scipy python3-pywt
```

Install SceneDetect as an isolated command-line application:

```bash
pipx ensurepath
pipx install "scenedetect[opencv]"
```

If `pipx ensurepath` changes your PATH, open a new terminal before launching Factory. If SceneDetect is already installed and available on PATH, there is no need to install it again.

Install ImageHash into the ordinary Python 3 environment, using the version specified in Factory's dependency help wall:

```bash
python3 -m pip install --user --no-deps --break-system-packages "ImageHash==4.3.2"
```

The preceding command is Factory's documented Debian/Ubuntu/Mint recipe for ImageHash. The `--break-system-packages` flag explicitly overrides the externally managed Python environment protection on distributions that enforce it. Run it as your ordinary user, not with sudo; the other Python libraries are installed through apt. If your distribution provides a suitable ImageHash package, you may use that instead, provided the required imports succeed.

Do not install SmartCut through pipx. Install the Smart Media Cutter AppImage separately as described below.

### Verify The Installation

```bash
command -v ffmpeg ffprobe bc awk sed grep df python3
# Optional fingerprinting features:
command -v scenedetect
python3 -c 'import imagehash, cv2, PIL, scipy, pywt'
```

The Python command should complete without an import error. SceneDetect's isolated pipx environment does not supply the Python modules used by Factory itself.

Launch Factory normally. Missing core commands stop startup and display installation guidance. Missing SceneDetect or Python fingerprinting modules do not stop startup.

The startup diagnostics show availability of the fingerprint report, scene scout, temporal scout and currently selected IntroFind/OutroFind hash modes. If support is limited, the missing dependencies are identified. Availability checks verify command presence and module importability, not a successful fingerprint match.

To refresh the checks after installing a missing module, use **Utility / Advanced Tools → Probes / Diagnostics → Dependency Status**, or restart Factory. An operation that requires an unavailable feature reports the missing dependency and returns to its menu. Intro templates may still be created or imported; fingerprint generation is deferred until the report dependencies are available. Blackdetect Only remains independent of visual hashing.

---

## Dependencies

### ffmpeg

The primary media engine used throughout Factory.

Used for:
- Remuxing
- Rebuilding
- Joining clips
- Archival encoding
- Rescue workflows
- Audio repair
- Custom cuts

---

### ffprobe

Factory's media inspection tool.

Used for:
- Duration detection
- Stream analysis
- Codec discovery
- Resolution reporting
- General media verification

---

### Smart Media Cutter (SMC / AppImage)

Inspired and Powered by [SmartCut](https://github.com/skeskinen/smartcut).

Factory's preferred cutting engine.

Used by:
- SmartCut (SMC)
- Intro removal
- Outro removal
- Pilot validation workflows
- CSV-driven batch cutting

Provides frame-accurate cuts while minimizing re-encoding.

Download the Linux AppImage from [smartmediacutter.com](https://smartmediacutter.com/) and make it executable. Factory supports two installation arrangements:

**Local / portable AppImage:** Name the executable `smc.app` (or `SMC.app`) and keep it alongside Factory, in its TOOLBOX, or in the working folder, as appropriate. For example:

```bash
chmod +x smc.app
```

**Registered AppImage:** Keep the manufacturer's filename and store the executable in any convenient permanent location. Make it executable using the file manager or `chmod +x` with its actual path. If Factory cannot find a local or previously registered engine, interactive startup offers **Locate And Register An Installed AppImage**. Supply its full path and approve registration after Factory checks its identity.

Factory creates a small per-user symbolic link at:

```text
~/.local/share/the_factory/smc.app
```

The AppImage itself is not copied or renamed. Existing local/TOOLBOX AppImages take priority over the registered locator. If the registered executable is moved or removed, its locator may need to be registered again when no other engine is found.

The older pipx-installed SmartCut command is excluded from engine discovery. Neither a PATH-installed SmartCut command nor `pipx install smartcut` is a supported substitute.

Startup diagnostics report discovered engines, their version and CLI flags when available. Factory also reports the presence and modification time of the default SMC license record when available. This is not verification of license validity, activation, entitlement or expiration. Smart Media Cutter manages its own licensing.

Support them here: [Smart Media Cutter](https://smartmediacutter.com/).

---

### scenedetect

Scene analysis utility, normally installed through pipx as `scenedetect[opencv]`.

Required for the scene-driven intro fingerprint passes (1–4) and structural episode scouting. Optional at startup. Existing temporal scouting and standalone OutroFind do not require the SceneDetect command.

Used by:
- Detection workflows
- Template generation workflows
- Diagnostic utilities

The `scenedetect` command must be available on PATH. Its isolated Python environment is separate from Factory's ordinary Python 3 environment.

---

### bc

Decimal math engine used for:
- Timing calculations
- Percentages
- Duration comparisons
- Offset calculations

---

### awk

Factory's primary text-processing tool.

Used for:
- CSV handling
- Reporting
- Parsing
- Workflow automation

---

### sed

Stream editor used for:
- Text cleanup
- Normalization
- Replacement operations
- Configuration editing

---

### grep

Pattern matching utility used for:
- Filtering
- Decision making
- Workflow control
- Validation checks

---

### python3

Required for:
- IntroFind / OutroFind
- xHash / pHash detection engines
- Fingerprint generation and comparison
- Media inspection and verification
- Helper scripts
- Various Factory subsystems

Factory requires `python3` at startup and checks the following feature modules in that same interpreter without blocking startup:

| Python import | Installation package in the recommended recipe |
|---|---|
| `cv2` | `python3-opencv` |
| `PIL` | `python3-pil` |
| `scipy` | `python3-scipy` |
| `pywt` | `python3-pywt` |
| `imagehash` | `ImageHash==4.3.2` (Python package) |

These are feature dependencies. Installing them only inside a pipx environment is not sufficient. Startup checks importability, not exact package versions; the ImageHash version above is the documented installation recipe.

| Feature | Required specialized dependencies |
|---|---|
| Complete intro fingerprint report | SceneDetect command, `imagehash`, `PIL` |
| Structural episode scout | SceneDetect command |
| Temporal visual scout | `imagehash`, `PIL` |
| xHash dHash / aHash | `imagehash`, `cv2`, `PIL` |
| xHash pHash / Outro Hash Compare | `imagehash`, `cv2`, `PIL`, `scipy` |
| xHash wHash | `imagehash`, `cv2`, `PIL`, `pywt` |

All Python imports must actually succeed, including any transitive requirements of the installed packages. A missing module can therefore affect another module's importability. The complete installation remains recommended for unrestricted use. Factory does not silently substitute a different hash mode.

---

### python3-pip

Python package installer used by the recommended ImageHash installation procedure. It is installation tooling, not a separate mandatory runtime check.

---

### pipx

Isolated Python application installer used for SceneDetect. Pipx itself is optional at runtime if the required SceneDetect command is already available.

It is no longer used to install Factory's SmartCut engine and does not provide Factory's ordinary Python fingerprinting modules.

---

### mkvtoolnix / mkvpropedit

Optional at startup, but strongly recommended for MKV metadata operations.

MKV metadata utilities used by:
- BARFIX
- BARFIX Lite
- Title repair
- Playback-default management

Provides fast metadata editing without rebuilding media files.

---

### iconv

Optional at startup.

Character conversion helper used during:
- SUBTOX operations
- Filename cleanup
- Text normalization

---

### ffplay

Optional at startup.

Lightweight playback utility useful for:
- Pilot review
- Sanity checks
- Quick validation

---

### findmnt

Optional at startup.

Used to display:
- Drive labels
- Mount points
- Storage information

---

### df

Disk-space reporting utility.

Used to:
- Check free space
- Warn before large operations
- Verify storage availability

---

### less

Optional at startup.

Scrollable pager used for:
- Notes
- Reports
- Logs
- Long information screens

---
