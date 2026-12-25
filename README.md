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
- Provides both a portable Windows ZIP package and an MSI installer. The MSI installer supports upgrades of previous personal builds, creates a Windows Start menu shortcut and uses the original Aseprite application icon.
- Validates both packages before publishing a release, including automated MSI installation and uninstallation tests.
- Enforces strict repository privacy and ownership requirements.
- Uses a centrally maintained build workflow, allowing improvements and fixes to be applied automatically without modifying your private repository.
- Requires no personal access tokens, custom secrets or local build environment.

## Instructions

No programming knowledge, command-line tools or local build environment is required. The entire setup can be completed using your web browser.

### 1. Create a GitHub account

If you already have a personal GitHub account, you can skip this step.

1. Go to [GitHub](https://github.com/signup).
2. Follow the instructions to create a free personal account.
3. Verify your email address.
4. Sign in to your account.

### 2. Create your private repository

1. Open the [official repository](https://github.com/heroglobin/Aseprite-for-Windows-private-builder).
2. Click **Use this template**.
3. Select **Create a new repository**.
4. Under **Owner**, select your personal GitHub account.
5. Enter a repository name of your choice, for example `My-Aseprite-Builds`.
6. Select **Private** as the repository visibility.
7. Leave **Include all branches** unchecked.
8. Click **Create repository from template**.

> [!IMPORTANT]
> Your repository must remain private at all times. Do not fork this repository or copy its files manually. Do not invite collaborators or modify the workflow files.

### 3. Check your repository settings

In your newly created private repository:

1. Click **Settings**.
2. Under **General**, locate the **Releases** section.
3. Make sure that **Enable release immutability** is unchecked, allowing the workflow to repair incomplete releases when necessary.
4. Under **Actions > General**, make sure GitHub Actions is enabled and that the official reusable workflow is permitted.

No additional secrets, access tokens or credentials are required.

### 4. Enable email notifications (optional)

To receive an email when a new release becomes available:

1. Open your private repository.
2. Click **Watch** in the upper-right corner.
3. Select **Custom**.
4. Select **Releases**.
5. Click **Apply**.
6. Open your [GitHub notification settings](https://github.com/settings/notifications).
7. Make sure email notifications for watched repositories are enabled.

### 5. Start your first build

1. Open your private repository.
2. Click the **Actions** tab.
3. If prompted, enable GitHub Actions for your repository.
4. Select **Build and release Aseprite** (`run.yaml`) in the left-hand menu.
5. Click **Run workflow**.
6. Make sure the `main` branch is selected.
7. Click **Run workflow** again to start the build.

GitHub will now compile Aseprite on its own servers. This may take several minutes or longer, depending on server availability and compilation time.

You can safely close your browser while the build is running.

### 6. Download Aseprite

Once the build has completed successfully:

1. Open your private repository.
2. Click **Releases**.
3. Open the latest release.
4. Under **Assets**, download your preferred version:

   - **Portable ZIP** — Extract the archive to a folder of your choice and launch `aseprite.exe`. No installation is required.
   - **MSI installer** — Run the downloaded installer and follow the installation wizard.

The MSI installer supports upgrades of previous personal builds.

Both packages are unsigned and may trigger Windows SmartScreen warnings.

### 7. Future updates

No further manual intervention is normally required.

Your private repository automatically checks for new stable
Aseprite versions every day and builds a new release whenever
an update becomes available.

Improvements and fixes to the centrally maintained build
workflow are automatically included in subsequent builds,
without requiring you to update your private repository.

You can manually check for updates at any time by repeating
step 5.

### Troubleshooting

If a build fails, open the **Actions** tab and select the failed workflow run to view the error details.

Make sure that:

- Your repository is private.
- Your repository was created using the official template.
- You are the sole owner and no other contributors or collaborators have access.
- The workflow files have not been modified.
- GitHub Actions is enabled.
- Your GitHub Actions usage allowance has not been exhausted.

GitHub Free includes a monthly GitHub Actions usage allowance for private repositories. Additional usage may be subject to charges, depending on your account and billing settings.

> [!CAUTION]
> Compiled Aseprite builds are strictly for personal use. Never make your repository public, share the compiled packages or redistribute them in any way.

#### Rebuilding an existing release

If you want to rebuild an already published Aseprite version,
for example to benefit from improvements or fixes to the
build workflow:

1. Open your private repository.
2. Click **Releases**.
3. Delete the release you want to rebuild.
4. Open **Tags** and delete the corresponding version tag.
5. Start the workflow manually by repeating step 5,
   or wait for the next scheduled daily check.

The latest stable Aseprite version will be rebuilt using
the current centrally maintained build workflow.

Do not modify any workflow files in your private repository.

## License
This project is licensed under the Unmodified Software License (USL) v1.0.

Use and redistribution in its original, unmodified form are permitted.

Modifications, adaptations and redistribution of modified versions are prohibited.

See [LICENSE](https://github.com/heroglobin/Aseprite-for-Windows-private-builder/blob/main/LICENSE) for the full license terms.

This project is independent of and is not affiliated with or endorsed by Aseprite or Igara Studio S.A.
