# Video Quality Metrics for HLS Transcoding

## Purpose

Use objective metrics, playback validation, and visual review to tune an HLS bitrate ladder. The goal is to achieve acceptable perceptual quality at the lowest practical average bitrate, balancing storage and delivery cost against viewer experience.

## Core metrics

- **VMAF (Video Multi-Method Assessment Fusion):** Primary perceptual-quality metric. It compares the encoded output with a reference source and is generally more aligned with human perception than pixel-error metrics alone.
- **SSIM / MS-SSIM:** Measures structural similarity between reference and encoded frames. Useful as a secondary signal.
- **PSNR:** Measures pixel-level error. Useful as a baseline, but it does not always reflect perceived quality.

These are full-reference metrics: compare each encoded rendition with a correctly scaled, frame-aligned version of the source.

## Operational checks

In addition to visual-quality scores, validate:

- Average bitrate, maximum bitrate, and output size
- HLS segment duration and playlist correctness
- Keyframe/GOP alignment across adaptive-bitrate renditions
- Encode duration, throughput, CPU/GPU utilization, and cost
- Playback startup time, buffering, adaptation behavior, and audio-video sync
- Compatibility across target devices and players

## Review process

1. Encode representative clips at each candidate bitrate and resolution.
2. Run VMAF, SSIM, and PSNR against the source.
3. Check bitrate and output-size targets.
4. Test HLS playback end to end.
5. Visually review difficult content: fast motion, low light, gradients, animation, text, and high-detail scenes.
6. Select the lowest bitrate profile that meets the quality and playback requirements.

## Tooling

- [Netflix VMAF](https://github.com/Netflix/vmaf) provides VMAF and implementations of PSNR, SSIM, and MS-SSIM.
- [FFmpeg filters documentation](https://ffmpeg.org/ffmpeg-filters.html) documents `libvmaf`, `ssim`, and `psnr` filters.

FFmpeg can run VMAF when built with `libvmaf`; it can also run its PSNR and SSIM filters. A typical production workflow records scores per rendition and uses thresholds or trend changes to flag encodes for review.

## Interview-ready summary

"I tuned the HLS encoding ladder by balancing perceptual quality with storage and delivery cost. We used automated VMAF, SSIM, and PSNR checks against the source, verified bitrate and segment compliance, and then performed playback and visual tests on challenging scenes before accepting an encoding profile."
