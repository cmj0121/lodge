# Lodge

> Your browser, your workspace

English | [繁體中文](README.zh-TW.md)

A self-use, workspace-first browser for macOS, iOS and iPadOS: every workspace is a browser of its own, and only the
one you are in uses resources.

## Concept

```text
┌────────────────────────┐   ┌────────────────────────┐   ┌────────────────────────┐
│   Default workspace    │   │      Workspace A       │   │      Workspace B       │
│    built-in browser    │   │    its own browser     │   │    its own browser     │
└───────────┬────────────┘   └───────────┬────────────┘   └───────────┬────────────┘
            │                            │                            │
            ▼                            ▼                            ▼
┌────────────────────────┐   ┌────────────────────────┐   ┌────────────────────────┐
│     Default store      │   │        Store A         │   │        Store B         │
│ pinned tabs live here  │   │  sign-ins · site data  │   │  sign-ins · site data  │
└────────────────────────┘   └────────────────────────┘   └────────────────────────┘
```

| Concept               | Behavior                                                                                 |
| --------------------- | ---------------------------------------------------------------------------------------- |
| Default workspace     | The built-in shared browser, always there; pinned tabs belong to it, at hand everywhere  |
| Custom workspace      | A new browser: every site gets its own site data and sign-ins                            |
| Anonymous workspace   | Always last; each tab is its own browser, gone with the tab; only bookmarks are kept     |
| Anonymous look        | An unknown-person icon; its windows are always deep charcoal; the address shows a badge  |
| Workspace color       | Pick one of eight colors or none in the workspace sheet; it tints the sidebar and focus  |
| Workspace look        | System, Light or Dark from its menu in the workspace bar; Anonymous's windows stay dark  |
| Sidebar header        | Default and Anonymous show a one-line tagline under their name; custom ones show none    |
| Own identity          | Sign-ins, cookies and site data stay in the workspace they were made in                  |
| Own fingerprint       | Per workspace and site, stable: canvas, WebGL and audio; each Anonymous tab its own      |
| Fingerprint button    | Shows at the end of the address field when a site reads one; orange where it's off       |
| Per-site switch       | `lodge://protection` turns it off or on per site in this workspace; Anonymous: this tab  |
| Own history           | Each browser keeps its visits; Show All History lists them in a tab; Anonymous none      |
| One page, one browser | A page stays in its browser; opening it in another workspace carries the address there   |
| Clear ownership       | Every page shows which browser it belongs to                                             |
| Resources for now     | Unseen tabs and workspaces you left give their pages back; only the page on screen wakes |
| Resting tabs          | Dimmed in the sidebar, noted resting; selecting it brings back its page, history, scroll |
| Rest tabs after       | Settings › General: 5, 15, 30, 60 minutes or Never; 5 minutes by default, all workspaces |
| Places on disk        | Back after relaunch with history and scroll; a tab that sent a form gets address, scroll |
| Link icons            | Pins and bookmarks keep the icon their own address shows, beside the workspace's files   |
| Sidebar drag          | Drag pins, bookmarks, folders, tabs, sidebar open or collapsed; a drag moves, not copies |
| Shared pins           | Default's pins dragged away move; a bookmark or tab dropped on them pins it in Default   |
| Move without a mouse  | Pins: Move to Bookmarks; bookmarks: Move to Pins; tabs: Move Up/Down; Anonymous alike    |
| Low memory            | When macOS runs low, unseen tabs rest at once, oldest first; you stay signed in to sites |
| Work in progress      | Unsent text, form uploads, playback, camera or mic, fullscreen, popups keep a page awake |
| Asks before leaving   | A page that would ask before you leave is kept too, best effort; downloads always finish |
| Nothing leaves        | Telling a page has unsent work reads no field contents and sends nothing out of the page |
| Light to use          | Idle workspaces stay quiet, switching is quick, and you pick up where you left off       |
| Several windows       | ⌘N opens a window on the same workspaces; each shows its own tab and returns on relaunch |
| Workspace keys        | ⌃1 is Default, ⌃2–⌃9 the next; macOS wins if Mission Control's Switch to Desktop has it  |
| Pin keys              | ⌘1–⌘9 open the sidebar's first nine pins as a click would; the Bookmarks menu lists them |
| Mini player           | Leaving its tab floats only a video playing with sound, whole; muted or paused ones stay |
| Using it              | Drag the video to move it, an edge to resize, click to pause; hover for × and its site   |
| Player controls       | Hover for −5s, play/pause, +5s and Next video (YouTube, top page only)                   |
| Seek and mute         | Elapsed time, a bar to click or drag to seek, total time, mute                           |
| Live video            | Live or unseekable video hides ±5s, the bar and the times                                |
| Narrow panel          | A narrow mini player hides the times first; drag, edge resize and click to pause stay    |
| Back to its tab       | Showing the tab again brings the video back into its page, still playing                 |
| Closing it            | Its × pauses the video; closing its tab or last window, or quitting, closes it too       |
| Mini player switch    | Settings › General turns it off or on, on by default; a video already out stays out      |
| Not system PiP        | macOS WebKit gives other browsers Picture in Picture only via a private switch; unused   |
| Lodge pages           | `lodge://settings`, `history`, `protection` open as tabs, one per workspace; sites can't |
| Settings tab          | ⌘, or the gear: General, Search, Fingerprint, Downloads, About (version, macOS, folder)  |
| Search engine         | Each workspace searches with its own; pick it under Search Engine… in the workspace menu |
| Default's engine      | Settings › Search picks it; custom ones follow it until they pick; Anonymous: DuckDuckGo |
| Added engines         | Add Engine… in Settings › Search or the Search Engine… sheet: name, address `…?q=%s`     |
| Edit and remove       | Each added engine has Edit and Remove there; built-in engines stay as they are           |
| Shared engines        | Engines added in Settings › Search can be picked in every workspace, Anonymous included  |
| Removed engine        | Workspaces on it fall back: custom to Default's, Default and Anonymous to DuckDuckGo     |
| Search words          | Results pages show the words beside the engine's icon and name; Return searches again    |
| Copy address          | Copy and Copy Address still give the page's full URL while the words are unedited        |
| Suggestions           | Typing in the address bar or Open Location lists a search, tabs, bookmarks and history   |
| Local only            | Only this workspace's tabs, bookmarks and history; suggestions never touch the network   |
| Pick a suggestion     | ↑/↓ moves through the list, Return opens the selection, Esc closes the list              |
| Inline completion     | The field completes to the top suggestion; → accepts it, deleting drops it               |
| Default browser       | Its General section makes Lodge the default; links from other apps open in a Default tab |
| Credentials           | A site that asks for a name and password gets a sheet; nothing is saved or filled yet    |
| English and 繁體中文  | Follows macOS or Language & Region › Applications; workspace names stay English          |
| Three platforms       | Mac, iPhone and iPad share one set of rules, each with the controls that suit it         |
| iPhone controls       | Back, forward, new tab, tabs, workspace float in a glass capsule; the count hides at 0   |
| iPhone address        | The address field is glass too; the page scrolls under the capsule, footers stay above   |
| iPad sidebar          | Always beside the page; the sidebar.left button or ⌃⌘S folds it to a rail of letters     |
| iPad rail             | Pins, then tabs; kept across launches; below 700pt wide the rail shows on its own        |
| Clear promise         | Each workspace keeps its own site data and sign-ins, and Lodge says exactly that         |

## Fingerprint limits

Each workspace gives every site its own fingerprint, the same on every visit; each Anonymous tab gets its own, gone with
the tab. The protection is on everywhere until you switch it off for a site on `lodge://protection`.

| Fingerprint | What it means                                                                                         |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| Covered     | Images drawn on a canvas (2D, and OffscreenCanvas on the main thread), WebGL and audio                |
| In detail   | WebGL `readPixels` and canvas encoding; rendered and decoded audio, `copyFromChannel`, `AnalyserNode` |
| Not covered | Your IP address: Lodge does not change the network path, so a site can still link workspaces by it    |
| Not covered | Code a site runs in web or service workers, which reads the real values                               |
| Not covered | The TLS handshake and HTTP header order, which are WebKit's and the same in every workspace           |
| Not covered | `createImageBitmap` read back through WebGL, `getBufferSubData` and `captureStream`                   |
| Not covered | Methods a page took from a frame before Lodge reached it                                              |
| Not yet     | Navigator, screen and font fingerprints, for a later milestone                                        |
| Not covered | The User-Agent, which names your installed Safari and is the same in every workspace                  |
| Not covered | A workspace's look: its pages' `prefers-color-scheme` is its own, so a site can tell workspaces apart |
| Not done    | A User-Agent, proxy or VPN per workspace, blocking trackers                                           |
| Not done    | Picking or resetting a workspace's fingerprint by hand                                                |

## Credential limits

Lodge asks you when a site wants a name and password, and keeps the answer only for this run of Lodge. The self-check
confirms an answer stays in the workspace it was given in.

| Credential   | What it means                                                                                              |
| ------------ | ---------------------------------------------------------------------------------------------------------- |
| Source       | Only what you type in the sheet; Lodge reads none from the keychain, iCloud Keychain or another browser    |
| Stored       | Only in memory, held by WebKit for that workspace or Anonymous tab; never written to the keychain or disk  |
| Asked        | A site's HTTP sign-in request (Basic, Digest, NTLM) gets a sheet in the tab that asked                     |
| Asked        | Cancel shows the site's own page                                                                           |
| Warned       | Basic sign-in over plain `http`: the sheet says the answer is sent unencrypted                             |
| Warned       | A plain `http` page waits behind a warning, nothing sent; Go Back stays, Continue loads it                 |
| Kept         | Continue on `http` lasts until Lodge quits, per workspace; Anonymous: its tab and popups, until they close |
| Not warned   | Pages on this computer (`localhost`, `127.x.x.x`, `::1`), and `http` images or frames                      |
| Not done     | Trying `https` first for a plain `http` address                                                            |
| Kept         | Until Lodge quits, only in that workspace; an Anonymous tab's only in that tab and its popups              |
| Not done     | Signing out; to forget an answer, quit Lodge or close the Anonymous tab and its popups                     |
| Not shown    | A sign-in request from another site's image or frame                                                       |
| Not yet      | Passkeys, which wait for Apple's browser entitlement                                                       |
| Not yet      | Saving and filling passwords; saved ones will be Lodge's own, in the system keychain                       |
| Not possible | iCloud Keychain passwords, which Apple keeps out of reach of third-party browsers                          |

## Why not an existing browser

| Capability                      | Lodge      | Chrome / Edge | Firefox            | Safari      | Arc      |
| ------------------------------- | ---------- | ------------- | ------------------ | ----------- | -------- |
| Many browsers in one window     | ✅         | ⚠️ profiles   | ⚠️ containers only | ⚠️ profiles | ✅       |
| Default pins in every workspace | ✅         | ❌            | ❌                 | ❌          | ❌       |
| Hibernate a whole workspace     | ✅         | tab only      | tab only           | tab only    | tab only |
| Same model on iOS / iPadOS      | ✅         | ⚠️            | ❌                 | ✅          | ⚠️       |
| System-level credentials        | ⚠️ not yet | ⚠️            | ❌                 | ✅          | ❌       |

Built on WebKit, so passkeys, service workers and extensions follow what Apple opens to browsers.

## Publish

`make publish` ships Lodge with fastlane: a TestFlight build and a notarized Developer ID DMG, published on a GitHub
Release when `GITHUB_REPOSITORY` is set.

Set it up once:

1. Install fastlane: `bundle install`.
2. Copy the settings and fill them in: `cp .env.example .env`. Every key is listed in `.env.example` with a comment;
   values exported in the shell win over the file. Sign in to App Store Connect one of two ways:
   - API key, used whenever it is complete and never asks a person: `ASC_KEY_ID`, `ASC_ISSUER_ID` and the key file
     `AuthKey_<ASC_KEY_ID>.p8` in `~/.appstoreconnect/private_keys/` (`~/private_keys`, `~/.private_keys` and
     `./private_keys` are searched too), or `ASC_KEY_PATH` set to its path; a relative `ASC_KEY_PATH` is resolved from
     the repo root. `private_keys/` and `*.p8` are git-ignored. The App Manager role is enough for normal runs
     (read-only match, profiles, the TestFlight upload).
   - Apple ID, otherwise: `APPLE_ID` and `FASTLANE_APPLE_APPLICATION_SPECIFIC_PASSWORD`, an app-specific password from
     appleid.apple.com used only for notarizing and the TestFlight upload. The build-number lookup, the TestFlight
     sign-in and match creating certificates sign in with the Apple ID account password: fastlane asks for it once on
     the first run, then for the second factor, and keeps it in the login keychain (entry `deliver.<APPLE_ID>`), so a
     machine that has run fastlane before, even for another project, does not ask again. `FASTLANE_PASSWORD` can
     supply it instead, but the keychain is preferred. The second factor comes back about monthly; the session is
     cached in `~/.fastlane/spaceship`.
   - The GitHub Release is optional and switched on by setting `GITHUB_REPOSITORY` in `.env`; `GITHUB_TOKEN` is then
     required. A `GITHUB_TOKEN` exported in the shell alone does not turn it on.
3. `fastlane match` uses the team's shared private repo set in `MATCH_GIT_URL` (branch `main`, set in
   `fastlane/Matchfile`); match keeps apps apart by bundle ID, so there is no new repo to create.
   - Leave `MATCH_PASSWORD` unset or empty: on a machine that has run match before, match reads the passphrase from the
     login keychain. Only a machine without that keychain entry needs it.
   - The first run needs `MATCH_READONLY=false` in `.env` so match can create what is missing; set it back to `true`
     afterwards. The shared repo likely has the App Store and Mac installer certificates already, so the first run
     mainly creates the Lodge profiles and the Developer ID certificate.
   - With an API key, creating a certificate may need an Admin key, and a Developer ID certificate may need the
     Account Holder. With an Apple ID, it follows the account's role: the Account Holder can create Developer ID
     certificates. If match cannot create one, create it in Xcode (Settings → Accounts → Manage Certificates), export a
     `.p12` and run `bundle exec fastlane match import --type <type> --platform macos`, with `<type>` one of
     `appstore`, `mac_installer_distribution` or `developer_id`.
4. Create the app record for the bundle ID (`APP_IDENTIFIER`) in App Store Connect; the upload needs it to exist first.

Then run `make publish`. Before anything uploads, it checks `.env` (naming missing keys, and what each sign-in way lacks
when neither is complete) and that the tree is clean with `HEAD` at `origin/main`, under a tag and GitHub release not yet
taken; then it runs `make test`, the iOS/iPadOS lanes and the macOS publish below.

The iOS and iPadOS lanes build the universal `LodgeiOS` target (one build for iPhone and iPad) and upload it to
TestFlight; on the first run, match needs `MATCH_READONLY=false` to create the iOS App Store profile. To try the app
locally first, `make run PLATFORM=ios` builds it and opens it in the Simulator (`IOS_SIM="iPad Air 11-inch (M4)"` picks
another device). The macOS lane (`mac publish`):

1. requires a clean tree with `HEAD` at `origin/main`: commit and push first;
2. uploads the Mac App Store pkg to TestFlight;
3. builds a notarized Developer ID DMG into `build/fastlane/` and, with `GITHUB_REPOSITORY` set, publishes it on the
   GitHub Release `v<version>`; without it the release is skipped and the DMG stays in `build/fastlane/`;
4. adds the tag `v<version>` locally; it is not pushed.

Bump `MARKETING_VERSION` before each publish: `mac publish` stops before building when the tag `v<version>` already
exists, and, with the release on, when the GitHub Release `v<version>` exists. A rerun after a failure uses a new build number.

Changing `APP_IDENTIFIER` from `dev.lodge.Lodge` gives the app a new sandbox container, so the saved session does not
carry over.

## Measure performance

`make perf` shows CPU and memory footprint for every running Lodge and the WebKit helpers it is responsible for: one
row per process with its kind, CPU % (100 = one core) and footprint, plus a total, refreshed every second. It runs
`swift run --package-path LodgeKit -c release lodge-perf`, a dev tool outside the sandbox and never linked into the app;
pass options through `ARGS`, for example `make perf ARGS="--once"` to print one table and exit, `--interval S` for
seconds between tables, or `--pid N` to watch one copy of Lodge. When macOS does not say which helpers belong to Lodge,
it lists every WebKit helper of the same user and marks the table "unattributed". Without a running Lodge it says so
and exits 1.

Debug builds add Debug → Resource Monitor: a window with Lodge's own CPU and footprint, updated each second, and live
web views, held tabs, the mini player and its site, and workspaces loaded, updated every five seconds. It samples only
while some of the window is on screen. Every five seconds it logs the same summary at debug level under subsystem
`dev.lodge`, category `perf`; follow it with
`log stream --level debug --predicate 'subsystem == "dev.lodge" && category == "perf"'`. The sandbox hides the WebKit
helpers from the app, so use `make perf` for those.

Every build signposts its hot paths under the same `dev.lodge` / `perf`: intervals `switchWorkspace`, `selectTab`,
`buildView`, `releaseView`, `releaseViews`, `miniPlayerShow`, `miniPlayerTakeBack`, `miniPlayerClose` and `pageLoad`,
and a `memoryPressure` event. Record Lodge in Instruments with the os_signpost instrument to time
them.

## DDD (Dream-Driven Development)

This project follows DDD (dream-driven development): every feature is built from what I dream of and need.
