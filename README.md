<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/dropkeeper-readme-header-dark.png">
  <img alt="DropKeeper — Keep what matters. Let the rest disappear." src="assets/readme/dropkeeper-readme-header-light.png">
</picture>

# DropKeeper

**Website: <https://direcat.net/dropkeeper/>**

Keep what matters. Let the rest disappear. When a file lands in a watched folder, DropKeeper asks how long it should stay — half an hour, a day, ten days, or for good. Expired files go to the Trash, so you can still bring them back.

- **100 % offline** — no analytics, no tracking, no update checks, no network access at all. Enforced in CI.
- **Free and open source** (MIT).
- **A prompt under the menu bar icon** — a small floating card that works on any display setup. It hides by itself after a time you choose (30 seconds by default) and the file stays in the list.
- **History** — the last 10 decisions in the list, with Put back for files that went to the Trash.
- **Statistics** — files handled, kept or moved to the Trash, and the space reclaimed, in Settings.
- **Light, Dark or Auto** — follows the system or stays as you set it.
- **Rules** — match by file type, name pattern or folder (installers, screenshots, images, archives, invitations) and skip the prompt; first match wins.
- **Reminders** — a heads-up before a file goes (5 minutes by default): extend it, keep it or delete it now.
- **Duplicate detection** — a file that matches one in the same folder is flagged, with a one-click Delete duplicate (or deleted right away when Quiet mode applies the default action automatically).
- **Ignored files** — name patterns (like `~$*` for Office owner files) that DropKeeper never touches.
- **Several watched folders** — Downloads by default, add Desktop or any other folder.
- **Speaks your language** — English, Czech, German, Spanish and French, switchable in Settings.
- Apple Silicon, macOS 15 Sequoia or later.

![DropKeeper demo: a downloaded file appears, the prompt slides down under the menu bar icon, you pick one day, and the list shows the file with a progress ring](assets/demo/dropkeeper-demo.gif)

### Screenshots

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/demo/prompt.png" alt="The prompt for Beach day.jpg with the slider set to one day and a Delete in 1 day button" width="360"><br><sub>Pick when a new download goes.</sub></td>
    <td align="center" width="50%"><img src="assets/demo/list.png" alt="The menu bar list of tracked files with progress rings and the time each one has left" width="300"><br><sub>See what is tracked and when it leaves.</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/demo/reminder.png" alt="The reminder that Iridescence.jpg is deleting in 3 minutes, with Delete now, Keep and Extend buttons" width="360"><br><sub>A reminder before it goes, with a way out.</sub></td>
    <td align="center"><img src="assets/demo/settings.png" alt="Settings, General tab, with Light, Dark and Auto appearance and the option to hide notifications automatically" width="360"><br><sub>Light or dark, and notifications that hide on their own.</sub></td>
  </tr>
</table>

## How it works

A new file lands in a watched folder, a small prompt opens under the menu bar icon, and you pick when it should go: 30 minutes, an hour, a day, ten days — or keep it. When the time is up, DropKeeper moves the file to the Trash (the reminder warned you first, and History can put it back). Rename it or move it into a subfolder and it is still tracked; move it out of the watched folders and it is kept. Files that were there before you installed DropKeeper are never touched.

## Install

### Homebrew

    brew install --cask direcat/tap/dropkeeper

The cask needs Homebrew 7 or newer (run `brew update` first).

DropKeeper is not notarized by Apple (that needs a paid developer account). The cask therefore removes the macOS quarantine flag from the app after installing it, so it opens normally. If you prefer to keep Gatekeeper's check, install manually instead.

### Manual

1. Download `DropKeeper-<version>.dmg` (or `.zip`) from [Releases](https://github.com/direcat/dropkeeper/releases).
2. Drag DropKeeper to Applications.
3. macOS blocks unnotarized apps on first launch. Either open **System Settings → Privacy & Security** and click **Open Anyway**, or run:

       xattr -dr com.apple.quarantine /Applications/DropKeeper.app

On first launch DropKeeper asks for access to your Downloads folder.

## Privacy

DropKeeper never sends anything anywhere. There is no networking code in the app: CI fails if any networking API appears in the sources or the release binary links a networking framework. File names, contents and history stay in a local database on your Mac (`~/Library/Application Support/DropKeeper`). Expired files go to the Trash by default, so nothing is gone until you empty it.

## Build from source

Requirements: Apple Silicon Mac, macOS 15+, Xcode 26 or newer, [XcodeGen](https://github.com/yonaskolb/XcodeGen).

    brew install xcodegen
    xcodegen generate
    open DropKeeper.xcodeproj

- Core engine tests: `swift test --package-path Packages/DropKeeperCore`
- App tests: `xcodebuild test -project DropKeeper.xcodeproj -scheme DropKeeper -destination 'platform=macOS,arch=arm64'`
- Safe test runs and the manual checklist: [QA-CHECKLIST.md](QA-CHECKLIST.md)

See [CONTRIBUTING.md](CONTRIBUTING.md) for the rules (offline guard, lint, localization).

## Credits and transparency

DropKeeper started out inspired by [TempCat](https://voprexlabs.com/tempcat/) by Voprex Labs, which gave it the core idea of asking how long each new download should stay. It has since grown its own way, with rules, reminders, duplicate detection, history and statistics. In the age of AI agents, selling small (if useful) utilities for money no longer feels like a viable model, so this one is free and open.

DropKeeper is AI-coded. That is what makes it possible for it to exist at all, for free and as open source. If that is a problem for you, that is completely fine — you don't have to use it.

## License

MIT — see [LICENSE](LICENSE).
