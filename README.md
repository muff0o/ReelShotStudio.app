<p align="center">
  <img src="assets/reelshot-mark.png" width="100" alt="CutBold Studio logo">
</p>

<h1 align="center">CutBold Studio</h1>
<p align="center">Edit on your terms.</p>
<p align="center">Windows | Built with Rust | Offline-first | In development</p>
<p align="center"><a href="https://reelshotstudio.pages.dev/">Official website & interactive preview</a></p>

## Why I'm building CutBold

I'm not a programmer. I'm building my own video editor because I want to make something I'd actually enjoy using.

I'm tired of subscriptions. I want users to have an editor of their own, learn it and use it without constantly paying. It should be easy to use, but still give you plenty of room to create.

I'm making this on my own and learning as I go. CutBold is still in development, but I'm taking it seriously.

## A look at an earlier internal build

![Actual earlier internal editor build](assets/editor-alpha.png)

*Screenshot from an earlier working Windows build, before the name change. The demo artwork was AI-generated.*

The internal Windows alpha supports multi-track editing, offline captions with an installed speech model, and local Full HD MP4 export. Drag clips onto the timeline, create layers automatically, move and scale objects in the preview, and adjust transitions directly on the timeline.

### Smart Edit

![Smart Edit showing the proposed changes before applying them](assets/smart-plan.png)

*Review the plan before changing the timeline.*

![Smart Edit confirmation for five clips](assets/smart-result.png)

*Moody Noir applied to five clips. One undo restores the previous look.*

### Color and transitions

![Original racing scene beside the Mono Contrast render](assets/color-proof.png)

*The same frame before and after Mono Contrast.*

![Start, midpoint and end of a Slide Left transition](assets/transition-proof.png)

*Three frames from a one-second Slide Left export.*

The source artwork was generated with AI. The color treatment and transition were rendered in CutBold.

### Smart Reframe (prototype)

I'm experimenting with local, motion-based framing of a user-selected region for vertical videos. [Watch the prototype demonstration on X](https://x.com/i/status/2136489010168013030). This is a separate prototype using procedural test footage, not yet integrated into the editor.

### Automatic captions (in progress)

I'm testing local Whisper recognition in Polish and English, including custom vocabulary, word timing and captions that follow the edited timeline. The language model runs on the user's computer. Quality and workflow validation are still in progress.

### Current status

An earlier validated internal Windows build passed 148 UI tests and 27 browser workflow tests, followed by a real editing session. Since then I have simplified the workspace, improved safeguards for original footage and project files, and separated development workstreams. The editor is still being refined and tested; the current installer is not a public release. There is no public download or announced release date yet.

## Follow the development

Watch the [latest Short](https://www.youtube.com/shorts/zzuCyrSb1WM), the [original teaser](https://youtu.be/oCMCIaGRRNo), or follow development on [X](https://x.com/OwnCutStudio).

[Development overview](https://github.com/muff0o/CutBoldStudio.app/blob/development/DEVELOPMENT.md) | [Latest devlog](DEVLOG_2026-12-26.md) | [Development updates](CHANGELOG.md) | [Roadmap](ROADMAP.md) | [Share feedback](CONTRIBUTING.md)

There is no public download yet. This repository is for following progress and sharing ideas.

## Support the project

My current goal is **$150** for AI coding tools to help me develop and test the editor. You can [support CutBold on Ko-fi](https://ko-fi.com/reelshotstudio) or [star the project on GitHub](https://github.com/muff0o/CutBoldStudio.app).

The source code is private for now. This repository is for development updates and feedback.

## Contact

reelshotstudio.app@gmail.com

Copyright 2026 CutBold Studio. All rights reserved.
