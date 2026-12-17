# Clipboard drag contribution

This fork of Vorssaint adds dragging individual entries from the clipboard panel into other apps. I built this because dragging screenshots and files from clipboard history was part of my everyday workflow.

The original application and its other features are developed by the Vorssaint project. This fork contains my clipboard contribution and is independently maintained.

[Original project](https://github.com/vorssaint/vorssaint-utils) · [Fork source](https://github.com/kapi2800/vorssaint-utils) · [Upstream pull requests from this fork](https://github.com/vorssaint/vorssaint-utils/pulls?q=is%3Apr+author%3Akapi2800)

## Clipboard changes

- Drag text into apps that accept text drops.
- Drag links into apps that accept URL drops.
- Drag stored clipboard images into Finder or compatible upload fields.
- Drag individual copied files, including images, PDFs, and videos.
- Preserve the stored image filename during dragging, including a single filename extension.

Drag one clipboard entry at a time. Entries containing multiple file paths cannot be dragged. Files are supplied through file URLs, so recipients access the existing file and may copy it when accepting the drop. A source file must still exist and be accessible. Large files may take time for the receiving app to copy or upload.

## Release status

A public binary release is being prepared. The current local build uses the original application identity. Before distributing an app, this fork needs its own app name, icon, bundle identifier, signing identity, update configuration, and branding as required by the project's trademark policy.

[Fork releases](https://github.com/kapi2800/vorssaint-utils/releases) · [Project trademark policy](https://github.com/vorssaint/vorssaint-utils/blob/main/TRADEMARKS.md)

## Build locally

The current build script targets Apple Silicon Macs running macOS 14 or newer. Install Apple's Xcode Command Line Tools, then run these commands from the source directory.

```bash
./build.sh
```

The script prints the path to the completed app. Local development builds can be created with the following command.

```bash
./build.sh --dev
```

## Validation

The contributor reported 1,699 passing clipboard checks, a passing app self-test, and a clean whitespace check during development. Manual checks covered Finder file drops and compatible browser forms, including images copied from a browser. These results apply to the tested development build. Repeat the checks for a release build.

```bash
./build.sh --test-suite=clipboard
git diff --check
```

Accessibility permission may be needed for clipboard activation to paste into another app. Dropping behavior depends on the formats accepted by the receiving app.

## Feedback

Report problems specific to this fork in its issue tracker. Include your macOS version, the source app, the destination app, the clipboard entry type, and steps to reproduce the problem. Remove private clipboard content before sharing screenshots or logs.

[Fork issue tracker](https://github.com/kapi2800/vorssaint-utils/issues)

## License and credits

Copyright in the original work belongs to its respective authors. Source code is provided under GPL-3.0-or-later. Preserve the original copyright notices, license, and applicable third-party notices when redistributing. Published binaries should be accompanied by matching source and the scripts needed to build them.

The Vorssaint name and branding are covered by the upstream trademark policy. References here identify the original project and the origin of this contribution.

[License](https://github.com/kapi2800/vorssaint-utils/blob/release/clipboard-fork/LICENSE) · [Upstream license](https://github.com/vorssaint/vorssaint-utils/blob/main/LICENSE) · [Trademark policy](https://github.com/vorssaint/vorssaint-utils/blob/main/TRADEMARKS.md)
