![THE_FACTORY logo](TheFactory.png)

# THE_FACTORY

**A Linux terminal workshop for preparing, repairing, trimming, and organizing video collections.**

THE_FACTORY brings intro/outro detection, precision cutting, subtitle and metadata work, compatibility conversion, media rescue, collection cleanup, and archival processing into one menu-driven Bash application. Routine episode trimming uses **Smart Media Cutter**; specialized FFmpeg workflows remain available when source material needs more attention.

**Guiding principle:** inspect and validate first. Factory favors separate outputs, pilot reviews, collision checks, and recoverable operations. Some explicitly selected finalize, rename, and archival actions can move or alter files, so review their prompts before accepting.

**Project:** [secarider/The_Factory](https://github.com/secarider/The_Factory)  
**Cutting engine:** [Smart Media Cutter](https://smartmediacutter.com/) ([project source](https://github.com/skeskinen/smartcut))

**Installation help:** [Installation Notes](install_notes.md) — Complete dependency requirements, installation commands, Python fingerprinting dependencies, and Smart Media Cutter setup.

**Emergency help:** [Terminal recovery procedure](terminal_recovery.md) — if Factory appears frozen after processing.

## Important update — startup dependency correction

**Affected versions:** V245.05 Stage 4 (V245.05-S4) through V245.22, including intervening development builds. **First corrected version: V245.23.**

During the development of Factory's fingerprinting capabilities, we introduced a startup dependency check that prevented the entire application from running if SceneDetect or any of the required fingerprinting Python modules were missing. This was an oversight on our part and contrary to Factory's intended principle of graceful degradation. A user should not be denied access to unrelated FFmpeg, Smart Media Cutter, filename, metadata, or other available operations simply because an optional feature cannot operate.

V245.23 corrects this behavior. Fingerprinting dependencies are now checked at startup for capability reporting and enforced where the associated operations require them. Missing fingerprinting support no longer prevents Factory from starting, provided the core dependencies are satisfied. Full installation is still recommended for access to all features.

### Check your Factory version

If Factory starts, the version number is displayed near the top of the main menu. If Factory cannot start, open a terminal in the folder containing your copy of `factory.sh` and enter:

```bash
grep -m1 '^FACTORY_VERSION=' ./factory.sh
```

A corrected V245.23 copy reports:

```text
FACTORY_VERSION="V245.23"
```

You can also open the script in a text editor and look for `FACTORY_VERSION` near the beginning of the file. If your script has a different filename, use that filename instead of `factory.sh`. The version inside the script is authoritative; renaming the file does not update its contents.

### Replace an affected copy

1. Obtain the complete corrected V245.23 script, or a later supported version, from the [Factory project](https://github.com/secarider/The_Factory) when available there, or directly from the project maintainer.
2. Exit any running Factory session normally before replacing its script. Retain a backup of the old script outside your active working copies if desired.
3. Replace the affected `factory.sh` with the complete corrected script, retaining the filename `factory.sh` if that is how you normally invoke Factory. Do not replace your media, template repositories, CSV maps, OEM archives, configuration, or registered Smart Media Cutter AppImage.
4. From the folder containing the replacement, verify the version again and restore executable permission if necessary:

   ```bash
   grep -m1 '^FACTORY_VERSION=' ./factory.sh
   chmod +x ./factory.sh
   ./factory.sh
   ```

5. Repeat for any other portable copies of Factory that you use in separate working folders or TOOLBOX locations. Updating one copy does not automatically update the others.

We recommend withdrawing affected copies from active use even if all fingerprinting dependencies are presently installed. The correction is in the Factory script itself; reinstalling fingerprint packages is not a substitute for updating the script.

We apologize for the unnecessary restriction. Graceful degradation and startup with missing optional feature dependencies are now explicit regression-test requirements for future Factory revisions.

## Contents

- [Important update — startup dependency correction](#important-update--startup-dependency-correction)
- [What Factory does](#what-factory-does)
- [Requirements and installation](#requirements-and-installation)
- [Smart Media Cutter setup](#smart-media-cutter-setup)
- [Getting started](#getting-started)
- [The standard episode workflow](#the-standard-episode-workflow)
- [IntroFind and OutroFind](#introfind-and-outrofind)
- [SmartCut and pilot review](#smartcut-and-pilot-review)
- [COMPAT, REKEY, and throughput processing](#compat-rekey-and-throughput-processing)
- [Repair and utility tools](#repair-and-utility-tools)
- [Collection Detox and playlist repair](#collection-detox-and-playlist-repair)
- [Archival Array](#archival-array)
- [File safety and output naming](#file-safety-and-output-naming)
- [Troubleshooting and notes](#troubleshooting-and-notes)
- [Credits](#credits)

## What Factory does

| Area | Capabilities |
| --- | --- |
| **Episode preparation** | Inspect sources, identify stream and container problems, stage originals, and prepare subtitle or filename repairs. |
| **Intro/outro detection** | Match episode material against one or more templates with adjustable perceptual-hash and scene/fingerprint controls. |
| **Precision cutting** | Build cut plans from CSV maps, review pilots, and trim with Smart Media Cutter without routine whole-file re-encoding. |
| **Playback metadata** | Set title-bar presentation, audio/subtitle defaults, and related MKV metadata through Barfix tools. |
| **Compatibility and rescue** | Convert HEVC to H.264 with COMPAT; use REKEY, remuxing, audio correction, and video rescue for difficult sources. |
| **Collection maintenance** | Plan and review filename cleanup, episode naming, CSV authority changes, playlist repairs, and reversible renames. |
| **Archiving** | Apply one of four compression tiers with separately chosen audio and metadata policies. |
| **Diagnostics and workshops** | Media probes, clip/join operations, audio-level tools, time compression, and terminal appearance controls. |

The normal path is **SmartCut-first**. Full-file conversion and keyframe normalization are optional tools, not prerequisites for ordinary intro removal.

## Requirements and installation

For comprehensive installation instructions, dependency explanations, and verification procedures, see [Installation Notes](install_notes.md).

THE_FACTORY is a **Bash** application designed for Linux. The following recommended full installation example matches the script's documented setup for **Debian, Ubuntu, and Linux Mint** systems; other distributions require equivalent packages.

```bash
sudo apt update && sudo apt install -y \
  ffmpeg bc gawk sed grep coreutils python3 python3-pip pipx \
  mkvtoolnix util-linux less \
  python3-opencv python3-pil python3-scipy python3-pywt

pipx install 'scenedetect[opencv]'
python3 -m pip install --user --no-deps --break-system-packages 'ImageHash==4.3.2'
```

**Why both Python commands?** `scenedetect` is installed as its own command with `pipx`; Factory's fingerprint passes also import packages from the ordinary `python3` environment. An isolated pipx installation does not supply those ordinary Python imports.

Check the modules needed for full fingerprinting support with:

```bash
python3 -c 'import imagehash, cv2, PIL, scipy, pywt'
command -v scenedetect
```

As of V245.23, Factory requires the core commands `ffmpeg`, `ffprobe`, `bc`, `awk`, `sed`, `grep`, `df`, and `python3` at startup. Missing core dependencies trigger an installation/help report and prevent startup. SceneDetect and the specialized Python fingerprinting modules are feature dependencies: missing components are reported, and only the affected operations are restricted. Unaffected operations remain available. Dependency Status can refresh the capability checks after installation.

Other tools used by particular workflows include `mkvpropedit` (from MKVToolNix), `ffplay`, `findmnt`, and `iconv` where available. `less` supports convenient viewing of long text reports.

> **Python packaging note:** The ImageHash command above reflects the script's current Linux Mint/Ubuntu setup instructions. The `--break-system-packages` flag bypasses an externally managed Python environment safeguard; review your distribution's package-management policy before using it.

## Smart Media Cutter setup

![Smart Media Cutter logo](logo_head.png)

For licensing information and developer support, see [Smart Media Cutter — Licensing and Support](LICENSE.SMC.md).

**Smart Media Cutter is a separate application.** It is not installed by the `apt` or `pipx` commands above and may have its own licensing requirements.

Factory's supported cutting engine is the **Smart Media Cutter AppImage**, not the older pipx-installed SmartCut program.

Factory searches for a usable executable AppImage in its supported local locations, including `smc.app` alongside the script or in an associated TOOLBOX directory. Alternatively, one centrally installed AppImage can be registered for multiple portable Factory copies:

```text
~/.local/share/the_factory/smc.app
```

That path is a **symbolic link** to the installed AppImage, not another copy of the program. If no engine is found, interactive startup can offer to locate and register it. The original AppImage filename does **not** need to be renamed when using registration; Factory verifies the candidate before saving the link.

An absent AppImage disables SmartCut-dependent operations but does not prevent unrelated Factory tools from operating, provided the general startup dependencies are satisfied.

## Getting started

Place or invoke `./factory.sh` from the directory containing the episodes you want to work on. For example:
Many Will Find Within The Displayed Working Folder, A Right Click "Open Terminal From Here", Then Only Need To Invoke `./factory.sh` Once And The Command Stays In Your Scrollback, That Way Many Terminals For Different Working Folders Can Be Managed Without A Lot Of Different "Folders/locations/factory.sh" Cluttering Up The Scrollback Of Your Terminal Commands

Otherwise:

```bash
cd '/path/to/Show/Season 03'
bash '/path/to/factory.sh'
```

The current directory is the media working directory. Factory is portable; it does not require one fixed development or installation path.

The main menu is organized around the actual workflow:

1. Inspect / Explain Folder State
2. Prepare / Backup Sources
3. Subtitle and Filename Repair
4. Create Intro / Outro Templates by SmartCut
5. Detect Intro / Outro by IntroFind
6. Run SMARTGAP by Smart Media Cutter
7. Run BARFIX (player defaults and title bar)
8. Cleanup / Finalize Folder
9. Utility / Advanced Tools

Most work is interactive. **Function names shown in the Bash source are implementation details, not standalone terminal commands.** Choose the corresponding menu operation instead.

### Optional TOOLBOX

A portable `TOOLBOX` can provide a shared resource library, template repository, and supporting data for multiple seasons. A typical arrangement is:

```text
TOOLBOX/
├── factory.sh
├── smc.app                 # optional local AppImage
├── factory.conf            # optional shared configuration
└── intro_template/         # reusable media templates
```

TOOLBOX is not required for ordinary standalone operations. Factory can also work with a local `intro_template/` folder and can resolve which template repository to use when both contain media.

## The standard episode workflow

```text
Inspect source material
        ↓
Prepare / repair only when necessary
        ↓
Create or verify intro/outro templates
        ↓
Run IntroFind / OutroFind → CSV maps
        ↓
Pilot: inspect proposed cuts and output
        ↓
SmartCut batch → SMC_* files
        ↓
Barfix / optional CSV naming authority
        ↓
Review and finalize
```

There is **no routine REKEY step** in this path. Smart Media Cutter can use stream copying for unmodified portions and local encoding around cut boundaries as needed. Source properties and cut locations can affect its exact processing behavior.

### Practical sequence

1. **Inspect** codecs, streams, durations, subtitle tracks, and working-directory state.
2. **Prepare** source files or package external subtitles only when needed.
3. **Build or verify templates** for the current season; do not assume the prior season's opening and closing sequences are identical.
4. **Detect** candidate intro and outro locations and review the generated maps.
5. **Pilot** one or a few episodes, correcting timing offsets if necessary.
6. **Batch cut** the selected episodes with the accepted settings.
7. **Finalize** only after checking playback, cut boundaries, subtitles, and naming.

## IntroFind and OutroFind

### Templates

IntroFind compares episodes with intro clips, usually stored under `intro_template/`. The intro clip is used for matching and duration calculations. Multiple candidate templates can be maintained when a season has differing openings; the matching workflow can select the best candidate.

OutroFind uses short closing-sequence templates, commonly **10–30 seconds**, to identify where credits begin. Unlike the intro workflow, the full outro template duration is **not** the amount automatically removed. Short, recognizable samples are useful when credits contain repeated cards, black frames, or changing sequences.

**Templates are operator-created.** Factory does not independently know that a new season's opening or credits have changed. Verify the template before processing a new collection.

### Detection and maps

IntroFind includes adjustable scan depth, step sizes, hash thresholds, anchors, and multiple fingerprint methods; OutroFind has its own tail-scan and matching controls.

A representative `intro_map.csv` has these columns:

```csv
filename,start,end,start_hms,end_hms,template_used,diff
Some_Show_S03E01_Episode.mkv,128,234,00:02:08,00:03:54,intro_template.mkv,10
```

The first three fields identify the file and intro interval:

```csv
filename,start,end
```

`outro_map.csv` supplies detected closing cut positions. Factory can combine the intro and outro plans for its SmartCut workflow. Review detection reports and candidate matches before a large batch, especially when templates are similar or credits vary between episodes.

### Trimming controls

Factory can combine four kinds of operations:

| Control | Purpose | Example interval |
| --- | --- | --- |
| **Tip Snip** | Remove unwanted material at the start (logos, recap, sponsor cards). | `0,10` |
| **Intro Cut** | Remove an IntroFind-matched opening. | `128,234` |
| **Outro Cut** | Remove the detected ending segment after a credited transition. | `1450,end` |
| **Tail Tuck** | Trim a fixed amount from the end if no reliable outro match is available. | `-72,end` |

Smart Media Cutter's cut syntax expresses ranges to **remove**, for example:

```text
--cut 128,234
--cut 128,234,-72,end
--cut 0,10,128,234,-72,end
```

These are examples of the cutter's underlying cut-plan format; Factory supplies and adjusts the arguments interactively.

### Session defaults

The SmartCut-related menus retain working values for tip/tail lengths, offsets, padding, detection tuning, and applicable Barfix preferences. Repeating a similar batch does not require typing every setting again. Check the displayed values when starting a different series or season.

## SmartCut and pilot review

A pilot is a small validation run before committing to the full batch. It helps verify:

- Intro and outro boundaries, offsets, and padding.
- Resulting audio, subtitle, and video playback.
- Title-bar text, preferred audio track, and subtitle defaults.
- Unexpected matches or source-specific editing problems.

Pilot results can be accepted, rejected, or retained for additional review, depending on the workflow. Factory checks subtitle retention on SmartCut-produced files and can apply **Barfix Lite** as part of normal processing.

The conventional production output name is:

```text
SMC_<original filename>
```

For example: `SMC_Some_Show_S03E01_Episode.mkv`.

Factory also recognizes established working-file prefixes and template files so routine scans do not blindly treat their own outputs as untouched source episodes.

## COMPAT, REKEY, and throughput processing

Full-file normalization is **separate from normal SmartCut episode trimming**. Factory retains it for compatibility, source repair, and specialized workflows.

### COMPAT — HEVC to H.264

COMPAT accepts HEVC source videos, including ordinary SDR, 10-bit SDR, HDR10/PQ, and HLG inputs. It creates separate MKV files using:

- H.264 (`libx264`), **8-bit `yuv420p`**.
- FFmpeg's `slow` preset and a selectable **CRF of 18–28** (default **19** in the verified script).
- Normal encoder keyframes, **not** REKEY's forced one-second GOP.
- Copies of non-video streams, including audio and subtitle tracks, rather than re-encoding them.
- Separate `COMPAT_*.mkv` output names; the originals remain in place.

**HDR limitation:** COMPAT does **not** perform HDR-to-SDR tone mapping. For HDR10/PQ or HLG sources, the resulting 8-bit H.264 remains **HDR-signaled** where the source has corresponding metadata; it is *not* color-corrected SDR. Verify actual playback and display compatibility before treating an output as universally compatible.

A lower CRF generally means less compression and a larger file; CRF is a quality control, **not** a target file size. Check representative scenes and playback before processing a full season.

### REKEY

REKEY is the short-GOP normalization tool, intended for source recovery or tasks requiring controlled keyframe structure. It is independent of COMPAT. It can use adaptive quality and throughput processing; its outputs are identified separately as `REKEY_*.mkv`.

### Concurrency and reporting

The normalization throughput menu supports:

| Mode | Jobs |
| --- | ---: |
| **Light** | 1 |
| **Medium** | 3 |
| **THRASH** | Operator-selected maximum; default offered from host CPU thread count |

For concurrent batches, the parent process shows a heartbeat and worker counts. Completed processing reports **per-file elapsed times** and **total batch wall-clock time**. Because multiple files run simultaneously, wall time is **not** the sum of the individual file times.

A live elapsed-time clock for the THRASH heartbeat is a **planned refinement**, not a feature of the verified Stage 7 script.

## Repair and utility tools

Factory's advanced menus retain specialized operations beyond automated episode cutting:

| Tool | Use |
| --- | --- |
| **Video Truth Probe** | Inspect container, duration, codec, stream, subtitle, metadata, and decoding characteristics. |
| **Dirty / AVI Video Rescue** | Work with legacy or damaged containers, timestamps, indexing, and playback problems. |
| **Audio Sync Rescue** | Correct early, late, or drifting audio with reviewable output. |
| **Audio Level** | Inspect and adjust loudness in video or standalone audio workflows. |
| **TimePress** | Time-compress media, with selectable audio handling and pilot review. |
| **Subtitle and filename tools** | Package, repair, rename, and organize external subtitle and title information. |
| **Barfix / Barfix Lite** | Repair title-bar display and audio/subtitle playback preferences. |
| **Clip and Join Workshop** | Create custom trims, joins, highlights, and one-off edits. |
| **Twisted Color Menu** | Configure terminal themes, presentation, and visual experiments. |

Not every tool is intended for routine batch use. Some operate on a single chosen file and may offer archival or replacement actions after an output is validated.

## Collection Detox and playlist repair

**Collection Detox** is a plan-first maintenance system for large media collections. It provides:

- Recursive scanning and human-readable review reports.
- Deterministic, sorted processing order.
- Filename normalization, Title Case cleanup, and `SxxExx` episode formatting.
- Optional `episodes.csv` naming authority with season-aware handling.
- Collision checks and workload-aware execution options.
- Execution logs and rename undo mappings.
- Identification of playlists affected by successful renames.

The operating model is:

```text
Scan → Plan → Review → Execute → Undo (when needed)
```

### Playlist repair

Playlist repair is **implemented**, not merely proposed. Factory can fix filenames in so many ways your playlist would never survive,

So, Factory can discover local `.m3u` and `.m3u8` files, build a repair plan, and present a report for review. The execution path preserves touched originals under an `OLD_PLAYLISTS/` backup tree and records an undo map. A dedicated undo path can restore the backed-up playlists.

Playlist repair respects review and safety checks. Ambiguous or changed references may need operator intervention; do not assume every playlist entry can be corrected automatically.



## Archival Array

The **Archival Array** provides four tiers of compression. It is distinct from SmartCut editing and from COMPAT's playback-oriented H.264 conversion.

| Tier | General intent |
| --- | --- |
| **L1 — Fast Archive** | Light archival compression; quality prioritized. |
| **L2 — Balanced Archive** | General-purpose balance between size and processing time. |
| **L3 — Deep Archive** | Greater storage reduction with additional processing. |
| **L4 — Maximum Compression** | Aggressive size reduction; longest processing. |

Audio policy is chosen **separately from the tier** for the batch:

1. Copy all audio streams (**recommended**).
2. Encode AAC at 192 kb/s.
3. Encode AAC at 128 kb/s.
4. Encode AAC at 96 kb/s.
5. Strip audio entirely.

Factory also presents a separate metadata policy. Archive filenames use `ARCHIVE_L1_` through `ARCHIVE_L4_` prefixes with collision handling. Consider both audio and metadata choices before committing an archival batch.

## File safety and output naming

Factory's normal practices include **pilot validation**, **pre-run confirmation**, **existing-output checks**, **separate output naming**, and **archive/undo facilities** where the operation supports them.

Common naming patterns include:

```text
SMC_*.mkv         SmartCut output
COMPAT_*.mkv      HEVC → H.264 compatibility conversion
REKEY_*.mkv       Short-GOP normalization
ARCHIVE_L1_*.mkv  Archival output (L1–L4)
```

These prefixes identify different products. A COMPAT file is **not** a REKEY file, and an archive is not automatically a preferred editing source.

**Always review prompts that authorize moving, archiving, renaming, or replacing files.** Not every advanced operation is read-only, and the existence of an undo facility does not replace maintaining independent backups of valuable originals.

## Troubleshooting and notes

**Smart Media Cutter is not detected.** Check the local `smc.app` or use the startup registration option for an executable AppImage. Registration uses a symlink; the older pipx SmartCut executable is not a supported replacement.

**Factory refuses to start because fingerprint dependencies are missing.** Check the script version without launching it, using the [startup dependency correction](#important-update--startup-dependency-correction) instructions above. Replace an affected copy with V245.23 or a later supported version. On corrected versions, missing fingerprint dependencies should restrict only the affected operations. To restore full fingerprinting support, verify `scenedetect` is on `PATH` and that the ordinary `python3` process can import `imagehash`, `cv2`, `PIL`, `scipy`, and `pywt`. See [Installation Notes](install_notes.md).

**Intro or outro matches are unreliable.** Recheck the actual season's template, scan ranges, anchor and threshold choices, and whether there are multiple opening or closing variations.

**COMPAT output looks wrong on an SDR display.** HDR10/PQ and HLG sources are not tone-mapped to SDR by COMPAT. Test display handling and use a dedicated tone-mapping workflow if SDR conversion is required.

**THRASH has no percentage bar.** Concurrent normalization uses a heartbeat and job counts; final reports include individual and total elapsed times. The heartbeat's elapsed-clock extension is not present in the verified Stage 7 baseline.

**An output already exists.** Factory may skip or reject a collision rather than overwrite the destination. Review the source and intended output; do not delete files merely to force a batch to proceed.

## Credits

THE_FACTORY integrates and orchestrates work built on independent open-source and third-party tools, including:

- **[Smart Media Cutter / SmartCut](https://github.com/skeskinen/smartcut)** — primary precision-cutting engine. [Project and support website](https://smartmediacutter.com/).
- **[LosslessCut](https://github.com/mifi/lossless-cut)** — an inspiration for lossless and minimally destructive media-editing workflows.
- **[FFmpeg](https://ffmpeg.org/)** — media analysis, decoding, encoding, remuxing, and repair.
- **[MKVToolNix](https://mkvtoolnix.download/)** — Matroska metadata and container utilities.
- **[PySceneDetect](https://www.scenedetect.com/)** and Python imaging/fingerprint libraries — supporting scene analysis and detection.

THE_FACTORY is an orchestration script; linked software retains its own license and distribution terms. Smart Media Cutter is separately installed and manages its own licensing.

---

*General workflow documentation reflects the V245.05 Stage 7 baseline. Startup dependency policy and replacement instructions updated for the V245.23 hotfix. Comprehensive workflow documentation revision remains pending. A whole-number V246 release is planned but has not been declared released here.*
