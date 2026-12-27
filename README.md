![THE_FACTORY logo](TheFactory.png)

# THE_FACTORY

**A Linux terminal workshop for preparing, repairing, trimming, and organizing media collections.**

THE_FACTORY is a menu-driven Bash script built for the person who has a folder full of media and would rather not perform the same operation on every file by hand. Whether you have a season of television episodes with unwanted intros and credits, a collection of inconsistently named files, subtitles that need attention, or old videos that refuse to play properly, Factory brings the tools to work on them together in one place.

**Featuring Smart Media Cutter as the primary precision-cutting engine, with FFmpeg for fallback where supported, compatibility, conversion, repair, and other media operations.**

The goal is to automate the repetitive work without taking important decisions away from the operator. Inspect first, review proposed changes, test representative files, then process the collection.

**Project:** [THE_FACTORY on GitHub](https://github.com/secarider/The_Factory)  
**Installation:** [Installation Notes](install_notes.md)  
**Emergency help:** [Terminal Recovery Procedure](terminal_recovery.md)

## Contents

- [What Factory can do](#what-factory-can-do)
- [Installing and getting started](#installing-and-getting-started)
- [Smart Media Cutter](#smart-media-cutter)
- [A typical episode-cleanup workflow](#a-typical-episode-cleanup-workflow)
- [Intro and outro detection](#intro-and-outro-detection)
- [Precision cutting and pilot review](#precision-cutting-and-pilot-review)
- [Filename repair, DETOX and CSV authority](#filename-repair-detox-and-csv-authority)
- [Subtitlez Operations](#subtitlez-operations)
- [Inspection, diagnostics and media rescue](#inspection-diagnostics-and-media-rescue)
- [Compatibility, audio and archival tools](#compatibility-audio-and-archival-tools)
- [Original file protection](#original-file-protection)
- [Troubleshooting](#troubleshooting)
- [Beta testing and credits](#beta-testing-and-credits)

## What Factory can do

| Workshop | What it does for you |
| --- | --- |
| **IntroFind / OutroFind** | Find recurring opening sequences and closing credits throughout a season using reusable templates and visual fingerprints. |
| **SmartCut / SMARTGAP** | Remove intros, outros and unwanted sections with precise cuts, ordinarily without re-encoding the entire video. |
| **Rename / DETOX** | Clean up filenames, standardize episode identifiers and repair inconsistent names locally or throughout a collection. |
| **CSV / Naming Authority** | Use episode lists to restore or assign correct titles, inspect and correct CSV data, and recover damaged filename information. |
| **Subtitlez Operations** | Package external subtitles, extract embedded tracks, convert text subtitles, or selectively keep and remove tracks. |
| **BARFIX** | Set player defaults, title-bar display and audio/subtitle preferences in supported media containers. |
| **Inspection and rescue** | Examine media streams and timing, diagnose troublesome files, recover difficult video sources and correct audio synchronization. |
| **Compatibility and audio** | Convert HEVC video to H.264, normalize difficult sources, adjust audio, and convert standalone audio files between common formats. |
| **Collection and archival tools** | Inventory files, detect symbolic links before copying, repair playlists and prepare compressed archives for long-term storage. |

You can use any appropriate workshop independently. You do **not** have to remove intros, encode a video, or work through the entire main menu just to rename some files or extract subtitles.

## Installing and getting started

Factory is designed for **Linux**, with a modern Bash shell and the usual Linux command-line utilities. It is portable: the script can live in a media folder, a shared TOOLBOX, or another location of your choosing.

### Install the supporting tools

The following is the recommended full setup for Debian, Ubuntu and Linux Mint. Other distributions use equivalent packages. The [Installation Notes](install_notes.md) explain the dependencies and installation in more detail.

```bash
sudo apt update && sudo apt install -y \
  ffmpeg bc gawk sed grep coreutils python3 python3-pip pipx \
  mkvtoolnix util-linux less \
  python3-opencv python3-pil python3-scipy python3-pywt

pipx install 'scenedetect[opencv]'
python3 -m pip install --user --no-deps --break-system-packages 'ImageHash==4.3.2'
```

SceneDetect is installed as a command through pipx. Factory also uses Python libraries from the ordinary Python environment, which is why the ImageHash installation is separate. The last command follows Factory's documented setup for these distributions and bypasses an externally managed Python environment safeguard; review the installation notes and your distribution's package-management policy before using it.

To check the fingerprinting dependencies:

```bash
command -v scenedetect
python3 -c 'import imagehash, cv2, PIL, scipy, pywt'
```

**Not every dependency is needed for every operation.** Factory reports unavailable capabilities and checks the requirements of individual workflows. A missing fingerprinting package, Smart Media Cutter installation, or other specialized tool should not prevent you from using unrelated functions whose requirements are satisfied.

Smart Media Cutter is installed separately; see the next section.

### Start Factory in a working folder

Obtain the current `factory.sh` from the project repository and place a copy in the folder you want to work on.

Make it executable the first time:

```bash
chmod +x factory.sh
```

Many will find it convenient to right-click within the displayed working folder and choose **Open Terminal From Here**. Then, simply enter:

```bash
./factory.sh
```

The command stays in your terminal history. This makes it easy to manage several separate working folders and terminals without filling your scrollback with different absolute paths.

Alternatively, keep the script elsewhere and launch it from your media directory:

```bash
cd '/path/to/Show/Season 01'
bash '/path/to/factory.sh'
```

The **current directory is your working folder**. Start with a small test folder containing copies of media you are comfortable experimenting with.

### The main menu

| | Menu |
| ---: | --- |
| 1 | Inspect / Explain Folder State |
| 2 | Prepare / Backup Sources |
| 3 | Filename Repair / Subtitlez Tools |
| 4 | Create Intro / Outro Templates by SmartCut |
| 5 | Detect Intro / Outro by IntroFind-v3.0 |
| 6 | Run SMARTGAP by Smart Media Cutter |
| 7 | Run BARFIX — player defaults and title-bar display |
| 8 | Cleanup / Finalize Folder |
| 9 | Utility / Advanced Tools |

Select the numbered operation that suits your job. Use `0.` or `q` where offered to return or exit. The function names inside the Bash script are not commands you need to memorize.

### Optional TOOLBOX

A shared TOOLBOX makes reusable templates, configuration and supporting resources convenient when working with multiple seasons or collections.

```text
TOOLBOX/
├── factory.sh
├── smc.app              # optional local AppImage
├── factory.conf         # optional shared configuration
└── intro_template/      # reusable template repository
```

A TOOLBOX is not required for ordinary standalone use. Factory also supports a local template folder and can resolve which repository to use when both contain template media.

## Smart Media Cutter

![Smart Media Cutter logo](logo_head.png)

**THE_FACTORY runs on Smart Media Cutter for its primary precision-cutting operations.**

[Smart Media Cutter](https://smartmediacutter.com/) and its underlying [SmartCut project](https://github.com/skeskinen/smartcut) are independent of Factory. Smart cutting can copy the parts of a video that do not need to change and re-encode only around cut boundaries where necessary. This is why Factory no longer requires routine whole-file REKEY normalization before cutting an intro.

### AppImage setup

1. Obtain the Linux AppImage from the [Smart Media Cutter website](https://smartmediacutter.com/).
2. Ensure the AppImage is executable.
3. Use Factory's startup registration option to locate and register it if no usable cutting engine is found.

Registration lets multiple portable Factory copies use one installed AppImage. It creates a symbolic link at:

```text
~/.local/share/the_factory/smc.app
```

You do not need to rename the original AppImage when registering it. Factory also supports a local executable named `smc.app` in appropriate working-folder or TOOLBOX locations. The older pipx-installed SmartCut executable is no longer the supported Factory cutting-engine setup.

FFmpeg provides fallback in applicable workflows and is extensively used throughout Factory. It is **not** an automatic, equivalent replacement for every Smart Media Cutter precision-cutting operation. Some operations specifically require the AppImage.

### Standard and premium capabilities

Factory is designed to accomplish as much of its ordinary work as practical using the standard, unlicensed capabilities of Smart Media Cutter. Most Factory workflows do not require purchasing a Smart Media Cutter license; some engine-dependent capabilities may be subject to the separate application's licensing requirements. Actual availability depends on the installed version, the source material and the operation.

Factory does not provide or bypass a Smart Media Cutter license. If you find this software useful, please consider supporting the developer by purchasing a license. Smart Media Cutter is a major part of what makes Factory possible.

- [Smart Media Cutter — official website and support](https://smartmediacutter.com/)
- [Smart Media Cutter — Licensing and Support](LICENSE.SMC.md)

## A typical episode-cleanup workflow

Imagine a folder containing an entire season of episodes. Each episode has the same opening sequence, but that sequence begins at a different point in the video. The closing credits might also start at different times.

Rather than finding and cutting every interval by hand, Factory can use templates to recognize those sequences, prepare a cutting plan and process the episodes as a batch.

```text
Inspect / prepare sources
          ↓
Create or verify templates
          ↓
Detect intros and/or outros
          ↓
Review the CSV cutting maps
          ↓
Pilot one or a few episodes
          ↓
SmartCut batch
          ↓
BARFIX / optional CSV naming
          ↓
Review and finalize
```

There is **no routine REKEY or full-file conversion step** in this workflow. Prepare or normalize sources only when necessary. Inspect the pilot's actual playback, cut boundaries, sound and subtitles before processing the remainder of the season.

## Intro and outro detection

### Templates and fingerprints

IntroFind compares visual fingerprints of your episodes against an opening-sequence template, normally maintained in `intro_template/`. An intro template represents the opening you want to remove. OutroFind ordinarily uses a shorter recognizable sample of the closing sequence (often 10–30 seconds) to locate where the ending begins, rather than assuming the template's duration is the full amount to remove.

Factory supports multiple templates when openings or closings vary within the same series or season. You can create a template from a selected source interval or import an existing intro clip using **Import Existing Intro Clip — Optimize + Fingerprint**. The intro-template workflow includes a fingerprint optimizer and review of the candidate before approval.

Templates are operator-maintained. Factory cannot know that a studio logo, opening sequence or credit pattern has changed in a new season. Verify existing templates before reusing them.

The detection workshop offers adjustable search ranges, step sizes, thresholds, anchors and fingerprint methods, including cascade detection and a Blackdetect fallback where appropriate. Uncertain detections need review; a failed match should not be treated as a confirmed cut.

### CSV cutting maps

Detection writes timing information into `intro_map.csv` and/or `outro_map.csv`. A typical intro-map entry looks like this:

```csv
filename,start,end,start_hms,end_hms,template_used,diff
Some_Show_S01E01_Episode.mkv,128,234,00:02:08,00:03:54,intro_template.mkv,10
```

The start and end values identify the interval in seconds. Factory can use the intro map, an outro map alone, or both maps together. When both exist, the intro map leads the batch and matching outro rows can contribute ending cuts. Review the files named in your maps before processing.

## Precision cutting and pilot review

SmartCut operations are available from the SMARTGAP workshop. Run a CSV-driven batch, create a manual cut plan, or use tip and tail trimming when a detection map is not needed.

| Control | Purpose |
| --- | --- |
| **Tip Snip** | Remove a fixed amount from the beginning, such as a network logo. |
| **Intro Cut** | Remove the detected opening sequence. |
| **Outro Cut** | Remove the detected closing sequence through the end of the video. Check for post-credit material before accepting. |
| **Tail Tuck** | Remove a fixed amount from the end when no reliable outro match is available. |

The cutting maps and selected trim controls can be combined as appropriate. An outro-only mapped batch uses the outro timing without applying the saved tip and tail trims.

**Pilot mode** allows you to process the first eligible file or a small group before committing to the full batch. Review the result and adjust offsets or padding if the detection consistently lands a little early or late. Factory remembers commonly used settings during the session, so check those values when switching to another series.

Normal SmartCut products are identified by the `SMC_` prefix. Optional **BARFIX LITE** can apply playback preferences and title-bar metadata as part of processing. Factory includes output and subtitle-retention checks; those checks complement, but do not replace, reviewing the finished media.

## Filename repair, DETOX and CSV authority

Names tend to accumulate odd punctuation, inconsistent capitalization, extra information, missing episode identifiers and incorrect titles. Factory provides independent tools to clean them up without re-encoding the media.

- **Rename / DETOX:** normalize filenames, preview changes, select files to apply, and protect a prefix by cleaning only the chosen suffix or episode title.
- **Preen / SxxExx Injector:** make more targeted filename adjustments and insert episode identifiers.
- **CSV / Naming Authority:** read episode lists in common layouts, interpret episode identifiers and title fields, review or correct the data, and preview renames against the accepted authority. Specialized tools can help recover titles from surviving filename tails or front-number tags, rebuild a CSV from known-good names, export normalized authority, or repair filenames in existing timing maps.
- **Recursive Collection DETOX:** scan an entire collection, review a plan, apply approved changes and retain undo mappings. Whole-name, numbered-segment and title-only scopes allow different levels of cleanup.

For example, the title-only scope can clean the name following an episode identifier while leaving the series prefix intact:

```text
My_Show_S01E03_a_difficult_day.mkv
My_Show_S01E03_A_Difficult_Day.mkv
```

Recognized combined-episode names can be standardized in the recursive title-only workflow; ambiguous episode ranges or filenames are reported for review rather than guessed.

### Playlist repair

A playlist may stop working after a large filename cleanup. Factory can discover local `.m3u` and `.m3u8` playlists, identify affected entries, prepare a repair plan and execute it after your review. Original modified playlists are backed up under `OLD_PLAYLISTS/`, with a separate restoration path. Ambiguous references may still need manual attention.

## Subtitlez Operations

Factory includes tools for working with both external subtitle files and embedded tracks without unnecessarily re-encoding the video.

| Operation | What it does |
| --- | --- |
| **Pack External Subtitles** | Add external subtitle tracks to the media container. |
| **Extract Internal Subtitles (Codec-Aware)** | Save copies in appropriate formats, with the option to remove the extracted tracks from the resulting media. |
| **Extract and Convert Text Subtitles to SRT** | Convert supported text-based subtitle tracks to SRT. Bitmap subtitles are not automatically converted to text. |
| **Remove / Selectively Retain Embedded Subtitles** | Remove all tracks, retain selected languages, remove selected languages, or manually select tracks, optionally saving copies of removed subtitles. |

Selective removal supports individual files or batches. Factory previews the proposed tracks, checks requested extractions, stream-copies the retained media into a new `SUBCLEAN_` MKV, and verifies the intended stream changes before moving a successfully processed original into its OEM archive.

Extracted tracks can be kept in episode folders under `subs_extracted/`, packed into season-level TAR archives, or archived with verified cleanup of the loose copies. For example, `My_Show_S01_Subtitles.tar` can retain the episode folder structure for the season.

Whenever possible, deal with external subtitles **before** cutting the video: external subtitles timed against the original episode may no longer match a shortened version.

## Inspection, diagnostics and media rescue

Factory can tell you a great deal about your media without altering it. The **Inspect** workshop includes a folder snapshot, file grouping, template and map status, probes, diagnostics, and dependency information.

- **Media Truth Probe / Video Truth Probe:** examine container and stream properties, timestamps, decoding evidence, duration, codecs, metadata and subtitle information. Packet-level or decode checks are available where appropriate; a metadata inspection alone does not prove playback quality.
- **Directory file lists:** export the working folder or a recursive inventory to TXT or timestamped CSV. CSV reports include relative paths, filenames, sizes and modification times.
- **Symbolic-link scan:** find links and their targets before a large copy to another drive or filesystem. This can help identify copy problems in advance; the scanner does not automatically copy or delete the links.
- **Dirty / AVI Video Rescue:** work on problematic containers, indexing, timestamps and playback issues.
- **Audio Sync Rescue:** investigate and address early, late or drifting sound.
- **Clip and Join Workshop:** make individual clips, joins and custom edits. Available methods and compatibility requirements depend on the source and selected operation.

The Testing Grounds and Twisted Color Menu provide additional utilities for testing Factory behavior and customizing its terminal presentation.

## Compatibility, audio and archival tools

### COMPAT and REKEY

**COMPAT** produces separate H.264 MKV files from HEVC sources, useful when compatibility with older equipment or software is important. Audio and subtitles are copied rather than routinely re-encoded.

COMPAT uses 8-bit H.264 output. Its HDR10/PQ and HLG handling is **not HDR-to-SDR tone mapping**; verify display behavior before treating an HDR-derived file as ordinary SDR or universally compatible.

**REKEY** produces a short-GOP normalized video for specialized editing, compatibility or recovery tasks that benefit from controlled keyframe placement. It remains available, but is no longer required for ordinary SmartCut intro removal.

Where supported, throughput processing offers selectable concurrency, progress information and per-file and batch timing. Consider storage speed, processor capacity and free disk space when selecting large workloads.

### Audio tools

The audio workshop includes synchronization rescue, time compression, volume adjustment, audio-track operations, playback auditing and the **Batch Audio Converter**.

The converter supports MP3, Ogg Vorbis, Opus, FLAC, WAV and AAC with format-appropriate quality settings. It converts the first audio stream of selected files in the working folder to separate products under `AUDIO_CONVERTED/`, validates outputs and keeps the originals in place. Converting lossy audio to FLAC or WAV does not restore information already lost.

### Archival Array

The Archival Array is intended for reducing storage requirements, rather than preparing media for editing. Choose from four compression tiers:

| Tier | Intent |
| --- | --- |
| **L1 — Fast Archive** | Light compression, prioritizing speed and quality. |
| **L2 — Balanced Archive** | General-purpose balance between size and processing time. |
| **L3 — Deep Archive** | Greater storage reduction at greater processing cost. |
| **L4 — Maximum Compression** | Aggressive compression for storage-sensitive collections. |

Audio and metadata policies are chosen independently of the compression tier. Audio options include copying all tracks (recommended for preservation), AAC at 192, 128 or 96 kb/s, or explicitly stripping audio. Compression results depend on the source; more aggressive re-encoding can reduce quality.

## Original file protection

Factory follows an **OEM-first philosophy**: protect original source material and verify the product before replacing or retiring an input.

Depending on the operation, Factory uses separate output names, pilot validation, confirmation prompts, collision checks, OEM archival and undo records. Its recognizable output prefixes distinguish different stages of work:

```text
SMC_         SmartCut output
SUBCLEAN_    Embedded-subtitle cleanup
COMPAT_      HEVC-to-H.264 conversion
REKEY_       Keyframe normalization
ARCHIVE_L1_  Archival output (L1 through L4)
```

Some explicitly selected operations move, rename, archive or otherwise modify files. The cleanup/finalize workshop is where completed products can be organized and production prefixes removed as appropriate.

**Read the previews and confirmations.** A successful automatic check cannot guarantee that a cut is where you intended or that a video looks and sounds correct. Keep an independent backup of valuable originals. Do not use your only copy of irreplaceable media for beta testing.

## Troubleshooting

- **Factory reports missing dependencies:** use Dependency Status under Inspect / Probes and Diagnostics. Install the tools required for the affected operation, following the [Installation Notes](install_notes.md). Current Factory versions are designed to degrade gracefully. If an old build refuses to start solely because fingerprinting packages are missing, update the complete script.
- **Smart Media Cutter is unavailable:** verify that the AppImage is executable and registered or present as a supported local `smc.app`. See [Smart Media Cutter setup](#appimage-setup).
- **Intro or outro detection is unreliable:** check the correct template, season variations, scan range, anchors and threshold. A reviewable pilot is far more useful than blindly processing an entire season.
- **A cut or conversion fails:** keep the original and review the reported reason. Inspect the media and decide whether an applicable rescue or compatibility workflow is required.
- **Factory appears frozen after processing:** consult the [Terminal Recovery Procedure](terminal_recovery.md) before assuming the entire terminal session is lost.

## Beta testing and credits

THE_FACTORY is under active development and is intended to be used, explored and tested. If you encounter an unexpected result, a confusing prompt, or an operation that could be improved, feedback is welcome through the [GitHub project](https://github.com/secarider/The_Factory). Include your Factory version, Linux distribution, the operation involved, and relevant diagnostic output where possible.

It's a Bash script. Play with it.

Factory is inspired and powered by tools developed by others:

- **[Smart Media Cutter / SmartCut](https://github.com/skeskinen/smartcut)** — the primary precision-cutting engine. [Support the developer here.](https://smartmediacutter.com/)
- **[LosslessCut](https://github.com/mifi/lossless-cut)** — inspiration for lossless and minimally destructive media editing.
- **[FFmpeg](https://ffmpeg.org/)** — media analysis, stream copying, encoding, conversion and repair.
- **[MKVToolNix](https://mkvtoolnix.download/)** — Matroska container and metadata utilities.
- **[PySceneDetect](https://www.scenedetect.com/)** and the Python imaging and fingerprinting libraries — support for visual recognition and analysis.

THE_FACTORY orchestrates these independent projects. Each retains its own licensing and distribution terms.

---

*Documentation reflects the V245.47 development baseline. Individual installations may differ; additional operations in development are not represented here as available features.*
