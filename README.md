<h1 align="center">stitch</h1>
<p align="center">Scrolling screenshots for macOS.</p>

Capture a conversation, document, or page as one image. Press **⌘⇧2**, drag a rectangle, scroll, and press **Return**. Click the thumbnail to open your stitch, or drag it into another app.

**Requirements:** macOS 13 or later, an Apple silicon Mac (M1 or newer), Screen Recording and Accessibility permissions. The app includes its dependencies; no Xcode, Swift, or Python installation is needed.

[Website](https://usestitch.me) · [Releases](https://github.com/basticks02/stitch/releases) · [Report a bug](https://github.com/basticks02/stitch/issues/new?template=bug_report.yml)

This repository is the public home for downloads, release notes, and bug reports. The application source is currently private. A signed public beta download is being prepared.

### Beta feedback

Include your app version/build from **Settings → About Stitch**, macOS version, the app you were capturing, and what went wrong. Vertical scrolling is supported; horizontal stitching is not yet supported. Changing videos, wallpapers, and content that loads while scrolling can still cause incomplete or failed stitches.

If a stitch fails, **Save Debug Capture…** exports the recording and diagnostic files to a folder you choose. Nothing is uploaded automatically. Review the folder before sharing it: it includes everything visible inside the selected rectangle. Finder's **Compress** command can make a ZIP for attachment to a GitHub issue. ZIP attachments have a 25 MB limit. Issues and attachments here are public; do not attach private messages, account details, or other sensitive content. A reproduction made with non-sensitive content is best. Private large-file reporting is not available yet.

The current beta processes captures locally. Automatic telemetry uploads and automatic GitHub issue creation are not implemented. Downloading a new version is separate from source-code merges; releases will identify their version and build.
