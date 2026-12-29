# Security Policy

VoxStream processes live microphone audio for real-time eye-gaze
correction. Camera and audio data are sensitive, so security and privacy
reports are taken seriously.

## Reporting a vulnerability

Please report vulnerabilities privately using GitHub's private
vulnerability reporting for this repository (Security tab -> Report a
vulnerability). Do not open a public issue for a suspected vulnerability,
and never attach microphone recordings, face images, or other personal data
to any report.

Useful reports include the version or commit tested, your operating
system and camera setup, and a description of the boundary you expected
to hold - for example local-only processing, virtual-camera output, or
calibration-data storage - and what happened instead.

## Supported versions

Security fixes are applied to the latest code on the default branch.
Older snapshots do not receive separate backports.

## Privacy expectations

VoxStream is designed to run locally. Any change that sends audio,
face landmarks, or calibration data off the device must be explicit,
opt-in, and documented - report it as a security issue if you find
otherwise.
