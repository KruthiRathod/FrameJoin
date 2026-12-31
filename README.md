# FrameJoin v0.1.0

FrameJoin joins explicitly selected compatible local clips **in the order provided**, by FFmpeg stream copy, without reencoding. It checks the actual joined video and audio against the decoded originals and will HOLD rather than silently change timing, lose frames, repair mismatched codecs, or guess a sync correction.

## Run

Python 3.10+, FFmpeg and FFprobe on PATH. No Python runtime dependencies, API keys, cloud uploads or accounts. The source package has no GUI/installer.

From the extracted source directory:

```
python -m framejoin --help
python -m framejoin "shot 01.mov" "shot 02.mov" --out "joined.mov" --report "joined_report.json"
```

Or install:

```
python -m pip install .
framejoin --version
```

The source paths are explicit local MOV, MP4 or M4V files; at least two clips are required. The output must be a **new** MOV in an existing destination directory. Optional report must be a new JSON filename. FrameJoin also prints the report to stdout.

If everything passes, result is PASS (exit 0). If source or result is incompatible, result is HOLD (exit 2) with a specific reason and no newly published MOV. If MOV passes but report publication fails, the MOV remains intact and exit is 1; stdout provides the report. Invalid command syntax also exits 2 through argparse.

## When a join can pass

- Exactly one video stream as the first stream and zero or more audio streams, identical stream layout/order. Extra/subtitle/data/timecode tracks, attached pictures and multiple video streams are refused. No guessed remapping.
- H.264, HEVC or ProRes with matching decoder configuration where applicable, codec/profile/level, dimensions/pixel format, sample aspect ratio, field/color metadata and time base.
- Native frame rate must be identical and exactly representable in the video time base; every clip begins at zero PTS on a key frame with continuous, exact CFR cadence. VFR, nonzero starts, gaps, duplicate timestamps, interlaced, rotated and HDR/Dolby Vision sources are refused in this version.
- Compatible integer PCM tracks at matching sample rates, sample widths, layouts and other stream signatures. AAC is a candidate only if exact decoded timing/content passes: common priming or padding will normally cause a HOLD. No audio repair or reencoding fallback. Each decoded audio stream must start at zero, remain continuous at sample precision, and exactly match its own clip's video duration. Different counts, rates, layouts, mismatched/short audio and unsupported audio codecs are held.
- Files with embedded timecode are held rather than silently guessing a new starting timecode. Arbitrary global metadata, edit-list intent, chapters and camera/container vendor tags are not preserved or certified. This is not a timecode conform or NLE timeline-editing tool.

## Independent verification

1. SHA-256 of every original file before joining; FFprobe decoded timing and stream signature checks. Original media is never written.
2. Create a private temporary concat list and output in the specified destination's filesystem, using explicit local file paths and restricted local media protocols/demuxers. FFmpeg uses `-c copy` with no fallback renderer. FrameJoin rejects malformed local media or reported decode errors.
3. Independently decode and inspect output. Require exact original rational cadence, ordered cumulative video PTS and decoded frame count and duration.
4. Compute SHA-256 of each decoded raw video frame from the ordered originals and compare, one-by-one, with independently decoded output frames. This detects incorrect content/order even when all timestamps match.
5. Decode each audio stream into canonical interleaved signed 32-bit PCM, stream source PCM bytes into a cumulative SHA-256 in user-selected clip order, and require the output's corresponding decoded PCM count and hash to match exactly. This is a normalized decoded PCM integrity check, not a claim that the original encoded audio bitstream or precision above 32 bits is unchanged.
6. Rehash every source and the joined output. Publish only a successful result through exclusive atomic same-filesystem hardlink. Any QC failure cleans the temporary output.
7. Report ordered source identities/checksums, native FPS, frame count, exact rational duration, exact decoded frame/PTS verification, PCM hashes and output SHA-256.

FrameJoin verifies decoded integrity, not a guarantee that compressed packet layout/container bytes are identical. Playback/NLE compatibility, color appearance, subjective quality, camera/vendor metadata and physical media were not independently validated. The selected output filesystem must support atomic hardlinks (e.g. NTFS/ext4); unsupported filesystems receive HOLD, never an overwrite. Inputs must stay stable during the run; repeated readback detects observed changes but cannot guarantee a snapshot against concurrent writers.

## Tests

```
python -m unittest discover -s tests -v
```

23 Linux synthetic tests using non-musical mathematical signals and generated color frames: H.264, HEVC, ProRes, exact PCM, no audio, multiple audio streams, native fractional FPS and fractional boundary rounding, explicit reverse order, wrong decoded video/audio detection, real AAC padding refusal, mismatched streams/timing, VFR, timecode refusal, pre-existing output/report protection, quoted paths, and temporary failure cleanup. Local FFmpeg 7.1.6/Python 3.12 verified. Windows/Linux CI configuration included, not run on hosted CI. HEVC fixture may skip if the test encoder is unavailable.

No production footage, copyrighted music download, GPU, paid service, or publishing is included.

## License

No public reuse license is included.
