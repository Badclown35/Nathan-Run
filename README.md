# Nathan Run Browser Lab

A GitHub Pages portal for testing browser-based Windows emulation.

## Important compatibility note

The supplied Nathan Run build is a 64-bit Unity Windows game. The linked Boxedwine64 browser emulator is experimental and documents its best compatibility as single, portable Win32/GDI executables. It explicitly lists Direct3D/GPU games as impractical and its own-EXE upload as a single executable, not a complete game directory. Nathan Run therefore is **not confirmed playable** through this route.

The portal links to the upstream browser emulator:
https://andrewnakas.github.io/Boxedwine64/

## GitHub Pages

The workflow in `.github/workflows/deploy-pages.yml` publishes this static site on pushes to `main`.

In the repository settings, set **Pages → Build and deployment → Source → GitHub Actions** if Pages is not already configured.

This repository hosts the portal only; it does not contain the Windows game binaries or the emulator runtime.
