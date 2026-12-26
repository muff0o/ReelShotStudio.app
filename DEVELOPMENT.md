# ReelShot Studio — development overview

Updated 26 December 2026

ReelShot Studio is an offline-first video editor for Windows. I'm building a workspace that is easy to understand without taking away the precision an experienced editor needs.

This branch is a public development notebook, not the editor's source code or a download. It shows what works in internal builds, what still needs work, and what comes later.

| Area | Work in progress |
| --- | --- |
| Editing and timeline | Multi-track editing, drag-and-drop, trimming, splitting, transitions and direct preview editing already work in internal builds. More precise editing tools, independent track controls and robust linked editing are priorities. |
| Reliability | Strengthening project save and recovery, protection for original media, undo/redo and error handling. Changes need independent testing before they're considered finished. |
| Workspace | A cleaner, more modular interface with advanced controls on demand. The goal is to make common tasks obvious without removing precision. |
| Playback and media | Improving preview responsiveness, seeking, proxy handling, media imports and compatibility with different Windows hardware. |
| Audio | Building out independent mixer controls, metering, fades and dependable audio/video synchronisation. |
| Text and captions | Local Whisper recognition in Polish and English, custom vocabulary, word timing and caption styling. The transcription quality is still being evaluated. |
| Creative tools | Refining effects, transitions, filters, fonts, masks and keyframes. More advanced motion and title tools are for later. |
| Export | Local Full HD MP4 export works in internal builds. More output options and consistency between preview and export are being tested. |
| Quality and distribution | Individual function tests, real editing workflows, performance and clean Windows installation. The existing installer is for an earlier internal build. |
| Research | Smart Reframe is an experimental tracking prototype, separate from the production editor. It is not a finished editor feature. |

## Development priorities

First, complete the core editing workflow and protect users' original files and projects. Then verify each feature in combination with the others, on real footage and different computers. Advanced creative features can grow on that foundation.

There is no public alpha download yet and no promised release date. I want to get the editor right rather than rush out something unfinished.

[Official website](https://reelshotstudio.pages.dev/) · [Follow on X](https://x.com/reelshotstudio) · [Public project page](https://github.com/muff0o/ReelShotStudio.app)
