Leviathan

**A macOS browser built by students, for students.**

Made by LeviateApps · Pre-alpha · Apple Silicon

Our first public alpha is scheduled for **1 January 2027 at 10 pm AEST** (UTC+10). Check the **Releases** section of this repository for availability and build notes.

## About

A research assignment can turn into twenty tabs, three half-read articles and a source you remember seeing somewhere. Leviathan gives each subject its own workspace so you can keep the assignment open in one tab row, work through sources in another and come back to both tomorrow.

We're building Leviathan in Electron for high school and university students. Our goals include fast browsing and lower memory use. We’re still measuring performance across real study sessions.

## What you can try

| For your study session | In Leviathan |
| --- | --- |
| Keep classes separate | Create subject workspaces, organise two independent tab rows, pin pages and reopen closed tabs. |
| Research an assignment | Save sources, collect excerpts, write notes, compare two sources and export references as RIS. Check citation details against the original. |
| Make time to focus | Add tasks and a study timer to the start page. Use the included Alleviate companion for focus sessions. |
| Take a break from a page | Right-click an inactive tab and choose **Sleep tab**. Selecting it reloads the page. Save your work first. |
| Control distractions | Turn on ad and tracker blocking separately under **Settings → Ads and trackers**. Reload open pages. Allow individual sites when needed. |
| Make it yours | Choose an accent colour, background, search engine and quick tools. Control playback from the media menu. |

## System requirements

- An Apple Silicon Mac (M1 or later) running macOS 13 or later. This is the build minimum. Testing across macOS versions is still in progress.
- The experimental on-device summariser requires macOS 26 or later and available Apple Intelligence models.
- Optional device-wide focus sessions require [SelfControl 4](https://selfcontrolapp.com/). Browser-only sessions work without it.

## Getting started

1. When a test build is available, download the Apple Silicon ZIP from **Releases**. Read the release notes for that build.
2. Unzip it and keep **Leviathan.app** and **Alleviate.app** beside each other in the same folder. Alleviate handles focus sessions.
3. Open Leviathan and try a non-sensitive site. Create a workspace for a subject and add a tab in each row.

**Early build warning** — The current development build is ad hoc signed and has not been notarised by Apple. If macOS blocks it, keep your security settings enabled and wait for a signed build. Use a maintained browser for passwords, school accounts and other sensitive information. Updates are manual.

## Testing focus features

Open **Leviathan menu → Alleviate**. Choose **Leviathan** to try a short, flexible browser-only session. Use a disposable test domain such as `example.org`. Leave strict locking off if you want to stop early.

For **All apps**, choose **Check SelfControl setup**. If needed, download SelfControl 4 from its official site, move it into Applications, open it once and check again. The setup check does not start a block.

**A confirmed device-wide block cannot be stopped early, even by restarting the Mac.** Shared servers can affect additional websites. Only use it on a Mac you have permission to manage. Avoid school, sign-in and essential services when testing.

## Extensions and privacy

- In 0.4.7, open a public article and choose **Extensions → Try Study Highlighter → Load for this session**. Reload the tab. Select a sentence and press **Control + Shift + H**. Press the same keys without a selection to clear marks. Highlights disappear on reload.
- Chrome Web Store listings can help locate matching Manifest V3 extensions installed in the default Chrome or Vivaldi profile. Direct Web Store installation is unavailable. Only load trusted folders. Extensions may read page content across workspaces.
- Proton Pass sign-in remains unreliable. BetterSEQTA+ has only been tested offline. Touch ID passkeys are unavailable in this build. Some ads and trackers still get through.
- Workspaces share website sessions. Optional Google suggestions send eligible typed queries to Google. Keep them off if you prefer local suggestions.

## Feedback

Found a bug? Open **Issues → New issue** in this repository. Include the Leviathan version, macOS version, steps, expected result and what happened. Remove names, school details, account information and private URLs from screenshots.

Have an idea? Tell us what you were studying, what slowed you down and how you'd like Leviathan to help.

## Future updates

We're exploring a research assistant, improved summaries and rewriting tools. We want students to be able to check sources, question suggestions and keep ownership of their work. These features are still in development.

## Acknowledgements

Thanks to the students testing early builds and to the teams behind [Electron](https://www.electronjs.org/), [Chromium](https://www.chromium.org/), [React](https://react.dev/), [SelfControl](https://selfcontrolapp.com/), [EasyList and EasyPrivacy](https://easylist.to/), [Ghostery's ad blocker](https://github.com/ghostery/adblocker), [electron-browser-shell](https://github.com/samuelmaddock/electron-browser-shell) and [Inter](https://rsms.me/inter/). Third-party projects retain their respective licences.
