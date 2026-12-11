# floorp-css

Floorp / Firefox chrome styling: flat, compact, one line of tabs and address bar.

- `userChrome.css`: the styling. In the singularity shell it is read by the shell, which appends
  the look's colours and writes the profile's `chrome/userChrome.css`.
- `user.js`: prefs (some are Linux-only: Wayland scaling, PipeWire).
- `windows.css`: the same colours, hardcoded. The shell doesn't use it.

## Install on its own

Without the shell nothing appends the colours, so both platforms import `windows.css` after
`userChrome.css`.

1. Clone it (run `gh auth login` first; the repo is private):
   `git clone https://github.com/unihermes/floorp-css.git`
2. In `about:config` set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
3. Open `about:support` and note the "Profile Folder"; create a `chrome` folder in it if missing.
4. Create `chrome/userChrome.css` in the profile, then restart Floorp.

### Linux

```css
@import url("file:///home/you/floorp-css/userChrome.css");
@import url("file:///home/you/floorp-css/windows.css");
```

Optionally copy `user.js` into the profile folder (not into `chrome/`) for the prefs.

### Windows

```css
@import url("file:///C:/Users/you/floorp-css/userChrome.css");
@import url("file:///C:/Users/you/floorp-css/windows.css");
```

Optionally copy `user.js` into the profile folder (not into `chrome\`) for the prefs.

Use your own clone path in both. Update with `git pull`, then restart Floorp (re-copy `user.js`
if it changed).

The tab strip is one line only if `userChrome.tabbar.one_liner` is on (Floorp's Lepton setting).
