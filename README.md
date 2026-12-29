# STRUNOVA · The Guitar Harmony Engine

Find a guitar chord, see how to play it and hear it in a progression. STRUNOVA is an offline desktop app for guitarists, available in English and Romanian.

**Alpha for Debian 13 (64-bit x86)** · [Download and install](https://strunova.github.io/#download) · [Release notes](https://strunova.github.io/releases.html) · [Roadmap](https://strunova.github.io/roadmap.html)

[![STRUNOVA chord library showing C major, its notes and a fingering diagram](images/chords.png)](https://strunova.github.io/)

## Explore the app

- Search by name or place notes on the fretboard to identify a chord.
- Switch between fingerings and see the notes, intervals and bass of each chord.
- Hear a position strummed or one string at a time. Practice progressions at your own tempo.
- Explore standard tuning on six, seven or eight strings.
- Study the guitar and its sound in a lesson with illustrations, audio examples and a quiz.

The alpha is free for personal, non-commercial use under the [Terms of Use](https://strunova.github.io/terms.html). Most positions have been checked from diagrams and still need testing on a guitar. The app works without an account.

## Downloads and updates

Use the [official download page](https://strunova.github.io/#download) for the current package, its SHA-256 checksum and installation instructions. Installing the package adds the STRUNOVA software source so that future updates arrive through Debian’s normal update tools.

## About this repository

This public repository hosts the website and the files Debian uses to install and update STRUNOVA. The desktop application's source code is private.

| Location | Contents |
| --- | --- |
| [Website](https://strunova.github.io/) | Static HTML, CSS, JavaScript, local fonts and screenshots published from the `main` branch |
| [`download/`](download/) | Compiled Debian package with the release chord library |
| [`dists/stable/`](dists/stable/) | Package indexes and signed release metadata for APT |
| [Public key](strunova-archive-keyring.gpg) | Verification key installed with the package |

Copyright © 2026 themasterofbuttons. All rights reserved. See the [website notice](LICENSE) and [font licenses](fonts/).
