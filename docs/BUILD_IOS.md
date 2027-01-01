# Build Megabonk iOS using GitHub Actions

This is a **personal builder for a compatible, legally obtained copy of Megabonk**. It reconstructs the game for iOS from your own PC files. The public project does not distribute game archives, compiled game IPAs, or credentials. The current template is based on the pipeline that successfully ran on iPhone 15; the single-ZIP input and source overlays were validated offline. A fresh end-to-end run of this exact template is still pending.

## 1. Create a repository

Create a repository in your own GitHub account and initialize it with a README. Both public and private repositories are supported. In a public repository, workflow logs and the resulting IPA artifact may be accessible to anyone who can access the repository; use a private repository if you need to keep them private.

Open [build-ios.yml](../.github/workflows/build-ios.yml), choose Raw to copy its contents, and create **`.github/workflows/build-ios.yml`** in your repository. The workflow fetches the pinned public reconstruction tools and iOS feature overlays itself; copying the entire source repository is not necessary. Copy the latest workflow, since older templates pin older features.

## 2. Prepare your own game files

This builder targets the compatible Windows Steam **Megabonk 1.0.69** input. Steam → Megabonk → Properties → Installed Files → Browse opens the game folder. The exact pinned game data is validated before an expensive build.

Create **one ZIP of the entire Megabonk folder**, without separating the data directory from the Windows root files:

```text
Megabonk.zip
└── Megabonk/
    ├── Megabonk_Data/
    ├── GameAssembly.dll
    ├── Megabonk.exe
    ├── UnityPlayer.dll
    ├── baselib.dll
    ├── UnityCrashHandler64.exe
    └── D3D12/             # if present
```

The ZIP may contain the outer `Megabonk` folder or its contents at the ZIP root. Keep the Windows binaries and `Megabonk_Data` together and from the same installation.

Keep this archive private. Do not commit the ZIP or any game files to the repository. Store your own uploaded archive in an authorized private file service accessible to your runner using short-lived, private direct-download credentials. The URL must return the ZIP bytes directly and remain valid for the entire run, including runner queue time. Do not use public game-download sites or share download credentials.

## 3. Set your repository secrets

Open the repository's **Settings → Secrets and variables → Actions → New repository secret**.

| Secret | Value |
| --- | --- |
| `GAME_ZIP_URL` | Authorized private direct-download URL for the complete game-folder ZIP |
| `UNITY_EMAIL` | Your Unity account email |
| `UNITY_PASSWORD` | Your Unity account password |
| `LAUNCHER_ART_ZIP_URL` (optional) | Authorized private ZIP with home.jpg, skins.jpg, gameplay.jpg and settings.jpg |
| `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN` (optional) | Only needed if you deploy your own dedicated leaderboard |

Use your own authorized Unity account/license. Do not paste credentials in workflow files, screenshots, logs or issues. Build availability, Unity licensing and GitHub Actions minutes depend on your account.

## 4. Run the builder

1. Open **Actions → Build Megabonk iOS → Run workflow**.
2. Select `main`, set `operation` to `build-ipa` and choose `macos-latest` (default, device-proven ARM build), or `macos-26-intel` for the Intel runner. Leave the leaderboard URL blank to disable online rankings, or supply your own dedicated HTTPS origin.
3. Wait for the Linux full-input preflight, native Unity iOS export and Xcode compilation.

The host can be Intel or ARM, but the exported app always targets **ARM64 iOS**. GitHub runner queue times are separate from actual compilation time. A failed input preflight avoids wasting a Mac build.

## 5. Download your personal IPA

When the run completes successfully, open the run summary and download the **Megabonk-iOS-unsigned** artifact. Extract the artifact ZIP to obtain `Megabonk-RouteA-unsigned.ipa`. The artifact expires after three days. Use your preferred iOS signing/sideloading method; this pipeline does not supply a signing certificate.

The workflow uploads only the IPA to GitHub Actions, not to a third-party host. For a public repository, treat both the run logs and artifact as public: anyone with repository access may be able to download the IPA. Do not publish or redistribute it, and delete the artifact once it is no longer needed. Use a private repository when the IPA or build logs must remain private.

## Optional mods and launcher artwork

Copy [skin-converter.yml](../.github/workflows/skin-converter.yml) into your personal repository. Run **Convert Mod for iOS** on main with the original authorized ZIP URL in `skin_zip_url` (visible in run metadata); only your existing Unity credentials are needed as secrets, not the game ZIP. Full content adaptation is the experimental default; check `skin_only` for visual-only packages. Download `Converted-iOS-mods` and import the individual converted ZIPs under Mods → Skins or Gameplay. Gameplay changes require a restart. See the [mod guide](../tools/ios-features/mod-expansion/README.md) for limits and tested examples.

The redesigned launcher uses its available title artwork or safe gradient by default, caches bounded artwork, and adapts its borderless layout to the device's safe area. Supply your own authorized four-image artwork ZIP through the optional secret to customize the backgrounds. Never commit third-party artwork or assets to public Git history.

## Optional community leaderboard

Use `operation: deploy-leaderboard` with your own Cloudflare account and a scoped Workers Scripts / D1 edit token. Enter your confirmed workers.dev subdomain (no account is preset). Copy the dedicated HTTPS origin from the deployment summary into `leaderboard_api_url` when building, or use the `LEADERBOARD_API_URL` repository variable. Leave it blank for offline-only behavior. See the [feature guide](../tools/ios-features/README.md) for detailed setup and the limitations of client-submitted scores.

Use `operation: test-features` for Linux source-only tests without Unity credentials or game files.

## Troubleshooting

- **Input hash mismatch:** Check that all files in the single ZIP are from the exact same compatible game version.
- **Missing Windows root files:** ZIP the entire game folder, including the matching executables and IL2CPP assembly. The Data folder alone is not enough for reliable reconstruction.
- **Missing Unity credentials or license error:** Check your repository secrets and Unity account.
- **Waiting for a runner:** Try the alternate Mac runner option. Do not cancel a healthy build merely to switch hosts.
- **Runtime issue:** Test the game on device. Report the build step, device/iOS version, reproduction and sanitized logs. Never attach private URLs, credentials, or proprietary game archives.

This workflow is a first playable preview, not a claim of full compatibility with every stage, controller, device or game version. The standalone on-device PC-file importer remains a separate experimental project.
