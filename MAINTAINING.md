# Maintaining VoxStream

VoxStream is GPU-free, real-time eye-gaze correction for audio calls:
a virtual camera plus a calibration wizard, running locally on ordinary
laptop CPUs. This document describes how the project is maintained.

## Maintainer

- Primary maintainer: [@amanvicky](https://github.com/amanvicky)
- Security and privacy reports: private vulnerability reporting only -
  see [SECURITY.md](SECURITY.md).
- General help: see [SUPPORT.md](SUPPORT.md).

## Triage

Bugs and feature requests arrive through structured issue templates.
Triage is best-effort. Hardware-specific reports need OS, camera and CPU
details to be actionable; reports containing face images or recordings
will be edited or closed for privacy.

## Pull requests

- Local-only, GPU-free operation is a hard requirement.
- Describe real-hardware testing in the pull request.
- No microphone recordings, face images, or calibration data in commits.

## Dependencies

Dependabot checks Python dependencies weekly. Patch and minor updates
are merged after review; major updates (especially OpenCV and ML
runtimes) are evaluated individually for accuracy and performance impact.

## Priorities

1. Gaze-correction accuracy and stability across lighting conditions.
2. CPU performance and latency.
3. Virtual-camera compatibility across meeting apps.
4. Calibration experience and documentation.
