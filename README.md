# floorp-css

Floorp / Firefox chrome styling: flat, compact, one line of tabs and address bar.

- `userChrome.css`: the styling. On Linux it is read by the singularity shell, which appends
  the look's colours and writes the profile's `chrome/userChrome.css`.
- `user.js`: prefs (some are Linux-only: Wayland scaling, PipeWire).
- `windows.css`: the same colours, hardcoded. Not used on Linux.

## Windows

1. `git clone https://github.com/unihermes/floorp-css.git` (run `gh auth login` first; the repo is private).
2. In `about:config` set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
3. Put this in the profile's `chrome\userChrome.css` (`about:support` shows the profile folder),
   with your own clone path:

   ```css
   @import url("file:///C:/Users/you/floorp-css/userChrome.css");
   @import url("file:///C:/Users/you/floorp-css/windows.css");
   ```

4. Restart Floorp. Update with `git pull`, then restart.

The tab strip is one line only if `userChrome.tabbar.one_liner` is on (Floorp's Lepton setting).
