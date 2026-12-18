# Aseprite for Windows private builder
Build and release Aseprite for Windows for personal use only.

## Disclaimer
While many similar solutions exist for building and releasing Aseprite via GitHub, this project is specifically designed to prevent the public availability and redistribution of compiled builds in accordance with [Aseprite's licensing terms](https://github.com/aseprite/aseprite/blob/main/EULA.txt).

To preserve these safeguards and their intended purpose, modifications, adaptations and redistribution of modified versions of this project's code are prohibited.

In practice, you are permitted to create your own private GitHub repository from this official repository template and use it to build Aseprite for personal use, following the instructions below. This is also how I use the project myself. Compiled builds must remain private at all times and must never be made publicly available or redistributed, not even temporarily as suggested by many other solutions.

If these conditions do not meet your needs, you are welcome to explore alternative solutions or [purchase an official copy of Aseprite](https://aseprite.org/buy/) to support its continued development.

## Features
- Automatically builds and releases the latest stable version of Aseprite for Windows (x64). Linux and macOS are not supported, and support for these platforms is not planned.
- Checks daily for new stable Aseprite releases. Builds can also be triggered manually.
- Automatically detects and repairs missing or incomplete releases and release tags.
- Includes the official Aseprite changelog in each release.
- Supports GitHub email notifications when a new release becomes available for download.
- Provides both a portable Windows ZIP package and an MSI installer. The MSI installer supports upgrades of previous personal builds.
- Validates both packages before publishing a release, including automated MSI installation and uninstallation tests.
- Enforces strict repository privacy and ownership requirements.
- Uses a centrally maintained build workflow, allowing improvements and fixes to be applied automatically without modifying your private repository.
- Requires no personal access tokens, custom secrets or local build environment.

## License
This project is licensed under the Unmodified Software License (USL) v1.0.

Use and redistribution in its original, unmodified form are permitted.

Modifications, adaptations and redistribution of modified versions are prohibited.

See [LICENSE](https://github.com/heroglobin/Aseprite-for-Windows-private-builder/blob/main/LICENSE) for the full license terms.

This project is independent of and is not affiliated with or endorsed by Aseprite or Igara Studio S.A.
