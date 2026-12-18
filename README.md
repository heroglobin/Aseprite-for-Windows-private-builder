# Aseprite for Windows private builder
Build and release Aseprite for Windows for personal use only.

## Disclaimer
While many similar solutions exist for building and releasing Aseprite via GitHub, this project is specifically designed to prevent the public availability and redistribution of compiled builds in accordance with [Aseprite's licensing terms](https://github.com/aseprite/aseprite/blob/main/EULA.txt).

To preserve these safeguards and their intended purpose, modifications, adaptations and redistribution of modified versions of this project's code are prohibited.

In practice, you are permitted to fork this repository to your own private GitHub repository and use it to build Aseprite for personal use, following the instructions below. This is also how I use the project myself. Compiled builds must remain private at all times and must never be made publicly available or redistributed, not even temporarily as suggested by many other solutions.

If these conditions do not meet your needs, you are welcome to explore alternative solutions or [purchase an official copy of Aseprite](https://aseprite.org/buy/) to support its continued development.

## Features
- Automatically builds and releases the latest version of Aseprite for Windows. Linux and macOS are not supported, and support for these platforms is not planned.
- Checks daily for new Aseprite releases and automatically triggers the build and release process when a new version becomes available.
- Includes the official Aseprite changelog in each release.
- Notifies you via GitHub's automatic email notifications when a new release is available for download.
- Provides both a portable Windows ZIP package and an MSI installer. The MSI installer supports upgrading existing installations.

## License
This project is licensed under the Unmodified Software License (USL) v1.0.

Use and redistribution in its original, unmodified form are permitted.

Modifications, adaptations and redistribution of modified versions are prohibited.

See [LICENSE](https://github.com/heroglobin/Aseprite-for-Windows-private-builder/tree/main?tab=License-1-ov-file) for the full license terms.

This project is independent of and is not affiliated with or endorsed by Aseprite or Igara Studio S.A.
