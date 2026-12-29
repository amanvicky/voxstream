# Contributing to VoxStream

Thanks for helping make eye contact on audio calls feel natural - without
a GPU and without sending your face to a server.

## Ground rules

- Privacy first: processing stays local by default. Any network use must
  be explicit, opt-in, and documented.
- Never commit microphone recordings, face images, calibration data, or
  secrets. Test fixtures must be synthetic or clearly consented.
- Keep the GPU-free promise: changes must run acceptably on ordinary
  laptop CPUs.
- Keep changes scoped to one concern and update documentation where
  behaviour changes.

## Workflow

1. Open an issue first for anything larger than a small fix.
2. Fork, branch, and make your change.
3. Verify the app still starts and the calibration wizard completes.
4. Open a pull request using the template, describing how you tested on
   real hardware (OS, camera, CPU).
