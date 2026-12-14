# Orbit for Linux

[Download TAR.GZ](https://github.com/omkarvdeshpande017-design/orbit-browser-linux/releases/download/v1.0.0/Orbit-1.0.0-linux-x64.tar.gz) · [Website](https://omkarvdeshpande017-design.github.io/orbit-browser-linux/) · [SHA-256](https://github.com/omkarvdeshpande017-design/orbit-browser-linux/releases/download/v1.0.0/SHA256SUMS.txt) · [Test runs](https://github.com/omkarvdeshpande017-design/orbit-browser-linux/actions)

Orbit 1.0.0 is a small experimental browser built with Electron and Chromium. It offers tabs, bookmarks, history, find in page, editable shortcuts and three themes. Search with Google, DuckDuckGo or Bing.

<img src="docs/preview.png" alt="Orbit new tab page on Linux" width="860">

## Install and use

Use an x86-64 Linux desktop with GTK 3 and Chromium sandbox support. Extract the archive and launch Orbit as a regular user.

    tar -xzf Orbit-1.0.0-linux-x64.tar.gz
    ./Orbit-linux-x64/Orbit

If your distribution blocks the Chromium sandbox, keep it enabled and use a supported configuration.

Verify the download against [SHA256SUMS.txt](https://github.com/omkarvdeshpande017-design/orbit-browser-linux/releases/download/v1.0.0/SHA256SUMS.txt). The expected SHA-256 for Orbit-1.0.0-linux-x64.tar.gz is `6fb085ebfe578491dc1f87e6af4bdd9b03c2710f61edfc032941d2a24d0a3548`.

Press Ctrl+L to enter a site or search, Ctrl+T for a tab, Ctrl+W to close it and Ctrl+Shift+T to reopen. Ctrl+D saves a bookmark, Ctrl+H opens history and Ctrl+F finds text. Choose Customize on a new tab for themes, shortcuts and search preferences.

## Build from source

1. Install Node.js 24 with npm and Git on a Linux x64 desktop.
2. Clone this repository and move into its folder.

       git clone https://github.com/omkarvdeshpande017-design/orbit-browser-linux.git
       cd orbit-browser-linux
       npm ci

3. Run `npm run lesson` for a one-page example. Close it and run `npm start` to try the complete browser.
4. Change the theme colors in `ui/style.css` or the initial shortcuts in `lib/profile.js`. Existing profiles keep their saved choices. Relaunch the app to try changes.
5. Run `npm test` for navigation and profile tests. Run `npm run smoke` on your desktop for a real Chromium window and temporary local test site. It verifies tab restoration, bookmarks, navigation, page isolation, search within a page and more.
6. Run `npm run pack` on Linux to create `release/Orbit-linux-x64`. Keep all files together. Rebuilding replaces this output folder. The manual GitHub Actions workflow also tests and packages the program. Leave Publish off for a test run.

## Source map

- `main.js` launches the app. `lib/browser.js` owns commands and menus.
- `ui/` holds the toolbar, sidebar and home page. `preload.js` exposes the toolbar commands.
- `lib/tabs.js` attaches one site view at a time. Sites run in sandboxed views with Node integration disabled.
- `lib/navigation.js` handles HTTPS, loopback development addresses and search phrases.
- `lib/profile.js` stores up to 500 bookmarks, 300 recent pages, seven shortcuts and preferences.

## Limits and privacy

Orbit is a learning project without automatic updates or an independent security review. Use public, non-sensitive pages. Site permission requests, downloads and remote HTTP are disabled. Some sites may fail. Full URLs and settings are stored locally in `orbit-profile.json` in the application's user data directory. Cookies and site data use a separate persistent session. Search terms go to the selected provider. Clear history or site data through the app.
