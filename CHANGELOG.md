# Changelog

Newest first. The latest entries are copied into the Unraid template (shown in Community Applications) each time an image is published.

### 2027-01-02
- Security: changing `UI_PASSWORD` or `UI_USERNAME` now signs out every browser that was signed in (before, they stayed signed in for up to 30 days). **After this update you need to sign in once again.** The pages also tell browsers not to let other websites show them inside a frame.

### 2027-01-01
- **Update notices and What's New:** the app checks GitHub every 12 hours for a newer build. When there is one, a button next to the build number and a notice at the top say so; **What's new** lists the changes in every build since yours. After you update, a notice offers the changes since the build you had. Settings has a new **Updates** section: Check now, What's new (works without internet) and a switch to turn the checks off. Nothing is ever installed by the app.

### 2026-12-28
- Tailscale: behind *Serve* or *Funnel* (Unraid's *Use Tailscale* on the container) each device now has its own failed-login count and shows up with its own address in the log, instead of all visitors sharing one. The README explains both ways to reach the app over Tailscale.

### 2026-12-22
- **Threads now work across folders:** up to that many folders are extracted at the same time (a sub-folder starts once the folder it is in is finished), so a folder of sub-folders with one archive each no longer goes one archive at a time. The total never goes above the Threads setting; 1 keeps the old one-at-a-time order. The Status page lists every folder being worked on. A folder that hits an unexpected error no longer stops the rest of the scan.
- Fixed: the container exited right after starting when **Use Tailscale** was turned on in Unraid. Unraid's Tailscale option re-runs the image's start command in a way that broke it; the app now starts from a small script that works with and without Tailscale.

### 2026-12-21
- Security: the image is now built on Python 3.15 (was 3.12) with the latest Debian security updates and the newest Flask/Waitress. pip is removed from the finished image (nothing installs packages at runtime), which clears the pip vulnerabilities that scanners reported.

### 2026-11-30
- **Three new looks** in the Appearance panel (new **Style** chooser at the top): **Console** (industrial control panel: hard borders, block type, segmented progress, numbered tabs, terminal log), **Cockpit** (side rail, radial progress gauge, LED status, lanes for each thread, readout counters; a bottom tab bar on phones) and **Editorial** (the morning paper: serif masthead with the date, columns instead of cards, print tables, log as a column of dispatches). The colour theme still sets the accent colour, light/dark/auto works in all of them, and **Classic** is unchanged and stays the default. Corners, spacing, font and shadows are set by the style and are greyed out while one of the new looks is on. The sign-in page now follows the saved look on a first visit too (it reads the look from the new open `GET /api/ui/look`, which holds only cosmetic fields).
- **Fixes (all looks):** the "Not running" row in Threads is now removed while archives are being extracted (it stayed above the thread rows). Long paths and error messages in **Failed archives** wrap, so the page no longer scrolls sideways on a phone.

### 2026-11-21
- **Permissions:** extracted files and folders now get your permissions (and owner) before they appear in the folder. Before, they showed up with root's defaults (folders `drwxr-xr-x`, files `-rw-r--r--` or `-rw-------`) until the whole folder was finished, and the hidden work folder was root-only - Syncthing and other apps running as 99:100 reported permission errors on them.
- **Also set the owner** (99:100, nobody:users) is now on for new installs. Existing installs keep their setting - turn it on in Settings if other apps (e.g. Syncthing) work on the extracted files.

### 2026-11-08
- **Folder per archive:** an archive that only holds pieces of other archives (for example `release1.zip` ... `release20.zip`, each holding one `release.partNN.rar`) is now extracted in place, so the pieces stay together and the set can be extracted. If some archives in the folder are still too new, the set waits until they are ready.

### 2026-11-07
- New setting **Folder per archive** (default **Smart**). An archive whose contents have no single top folder is now extracted into a folder named after the archive, so ten archives of loose files in one folder no longer end up mixed together. An archive that already holds one folder, or sits alone in a folder named like it (a release folder), is extracted as before. Choose **Always** or **Never** to force either way. Existing installs get Smart; it also applies to nested archives and **Extract folder…**.

### 2026-11-06
- **Cancel** button for each archive being extracted: stops that archive only, throws its partly extracted files away and leaves the archive as it was, while the others carry on. Scheduled scans skip a cancelled archive until it changes; Run now or Extract folder… tries it again.
- Folder pickers and **Extract folder…** only show folders mapped into the container (`/downloads`, `/trash`, `/mnt/user`, ...); container folders such as `/var` are hidden, and the app data folder too.
- Files dated in the future (for example from a clock or timezone mix-up) no longer count as "too new" forever. The time they arrived on the server is used instead, and the log shows a warning.
- With **Overwrite** off, an archive is now kept when any of its files were skipped because they already exist, so nothing is lost. The log says how many files were skipped.
- New **Keep** action for archives and junk. It is the default on a fresh install when there is no trash folder and no reachable Recycle Bin; existing settings are unchanged.
- Kept archives, and archives left in place because their files already existed, are remembered: scheduled scans and Run now no longer extract them again until the archive changes, the action is changed or Overwrite is turned on. **Extract folder…** still extracts them.
- Archives that fail even when retried on their own are remembered too: scheduled scans skip them until they change, Run now tries them again. Status and History show a "skipped" count.
- Archives skipped because they were cancelled earlier now count as done, so "remaining" reaches 0.
- An unexpected error on one archive no longer stops the whole scan.
- A dry run no longer deletes leftover work folders, and **Extract folder…** refuses `/`.
- Settings: the "Where your folders are on the server" box updates as you type, including each source's Recycle Bin. Source and move folders must be inside a mapped folder and outside the app data folder, and invalid saved folders are reset when the settings load.
- Folder picker fixes: a message when no folder is mapped, browsing from the top level works, and the move folder check refreshes after Browse.
- Security: scripts using HTTP basic auth now count toward the failed-login lockout, malformed requests get a clear error instead of a server error, and statistics can no longer be corrupted when several saves happen at once.

### 2026-11-04
- The Status page lists the folders whose archives are waiting because they changed too recently (may still be downloading), with the archive names and when they will be old enough to extract.
- Stats: one "Moved to Recycle Bin / trash" tile with the split underneath, instead of two separate tiles.

### 2026-11-03
- Processed archives and junk can go to the share's **`.Recycle.Bin`**, the folder the Unraid Recycle Bin plugin uses for files deleted over SMB. This is the default on a fresh install when the share can be reached; existing settings are unchanged. Settings shows where each source's Recycle Bin is on your server, and `.Recycle.Bin` folders are never scanned.
- New **Extract folder…** button: pick any folder and extract it now as a one-off job, with or without its sub-folders, choosing for that run what happens to the archives (including keeping them).
- New optional path **All shares** (`/mnt/user`, under advanced settings in the template): with it mapped, the folder pickers and Extract folder can reach any share, and Recycle Bins can be found for folders mapped from inside a share.
- Community Applications shows the publish date, build number and recent changes.
- Build number shown in the web UI (links to the commit); images also tagged `build-N`.
- Wider layout that uses the full screen; appearance panel with 11 themes (light and dark), corners, spacing, font, shadows and page width.
- New Stats tab: data and files extracted, space freed, success rate, speed, 30-day chart, archive types and records.
- Fixed: scans could repeat every few seconds when the folders were empty.
- Clear-log button, log stays scrolled to the newest line; Settings shows the server path behind each folder; folder picker shows hidden folders.

### 2026-11-02
- First release: scheduled scans, nested extraction, junk cleanup (delete or move), permissions, live status page, settings page, history and login.
- Container paths are now `/data` (app data), `/downloads` (folder to scan) and `/trash` (optional move folder); settings are created on first start.
- RAR support fixed (official unrar on a Debian base image); split zips (`.z01`) and `.7z.001` volumes supported.
- More reliable extraction: each archive extracts in its own work folder, 7-Zip is tried if the first extractor fails, failures are retried once, errors are explained.
- Archives found inside archives are no longer skipped as "too recent"; skipped files are listed in the log.
- One invalid setting no longer resets all settings.
