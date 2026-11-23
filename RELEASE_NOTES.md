# DeskGrid release notes

## 1.3.3 (November 2026)

- **New: Line up on the right** (Home tab, and the menu by the clock). One click re-arranges every grid into neat columns against the right edge of the screen, each sized to fit what is inside it, so the desktop icons on the left are no longer covered. Use it to move grids made by an older version. No files are moved.

## 1.3.2 (November 2026)

- **New grids start on the right side of the screen.** Windows lines desktop icons up on the left, so new grids used to land on top of them. *Organize my desktop* now lays its grids out in the same order as before, pushed over to the right edge. Grids you already have stay exactly where you put them.
- **Fixed:** on a PC that was still busy starting up, DeskGrid could wrongly decide its grids were not showing and pause sorting until its next start. The check is now more patient, tells a busy or unreadable screen apart from a real problem, and tries again by itself. The warning by the clock only appears if it keeps failing.

## 1.3.1 (November 2026)

- **Fixed:** right-clicking the DeskGrid icon by the clock did nothing, because the menu closed the instant it opened.

## 1.3.0 (November 2026), important fix, please update

- **Fixed:** on Windows 11 24H2 and newer, grids could be invisible, so files moved into them by *Organize my desktop* or by rules seemed to disappear. They were never deleted; they were safe in the hidden `DeskGrid` folder on the desktop. Grids now show on these Windows versions, stay put when you press Windows key + D, and still sit behind the windows you're working in.
- **New safety check:** before DeskGrid moves any file into a grid (*Organize my desktop*, rules, *Sort desktop now*), it confirms the grid is really showing on screen. If it can't confirm that, it moves nothing and tells you why.
- **Friendlier to security software:** quick-hide no longer uses a system-wide mouse hook or reads Explorer's memory, which tools such as SentinelOne and Huntress treat as suspicious. It now uses standard Windows input.

## 1.2.1 (November 2026)

- DeskGrid now has its own page at **https://dialsoft.com/deskgrid/** with the download, video, release notes and manual. Help → User manual, Watch the video, About and the installer's Finish page now open it.

## 1.2.0 (November 2026)

- **New: an installer, `DeskGrid-Setup.exe`.** It needs no administrator password, adds DeskGrid to the Start menu, starts it with Windows, and adds an uninstaller under Settings → Apps. The single-file `DeskGrid.exe` still works for anyone who prefers not to install.
- Uninstalling never deletes your files. The folder that holds your grids' files becomes a normal, visible folder on the desktop.
- Installing over a running copy closes it cleanly first and starts the new one. Your grids are kept.
- IT staff can install silently with `DeskGrid-Setup.exe /S`.
- Help → User manual and the About links now open the DeskGrid page on GitHub.

## 1.1.0 (November 2026)

- **New name: DeskGrid.** The boxes on your desktop are now called **grids**.
- If you used the earlier version, everything carries over by itself the first time 1.1.0 starts: your grids, their files, rules, snapshots and settings.
- The "Icons in a grid" layout is now called **Large icons**, so it isn't confused with grids.

## 1.0.2 (November 2026)

- American spelling throughout (color, organize, gray, centered and so on) in the program, the manual and the video.

## 1.0.1 (November 2026)

- **New:** Help > **Watch the video**, a 2-minute narrated tour ([watch it here](deskgrid-explainer.mp4)).
- **New:** Options > **Install updates automatically**, on by default. Each update is checked against its published SHA-256 fingerprint before it is installed, and a notice by the clock tells you when it happened.
- Your grids are saved more safely. There is never a moment without a settings file, and DeskGrid falls back to the backup copy if it needs to.
- If a grid's settings are ever lost, DeskGrid rebuilds the grid from its folder automatically, so no files are left stranded.
- Removing a grid now keeps the grid if any of its files couldn't be put back on the desktop, for example a file that is open in a program.
- Items you drag or move back onto the desktop are no longer pulled straight back into a grid by a rule.
- Folders that are still being copied onto the desktop are never moved mid-copy.
- Shortcuts that belong to all users go back to the Public Desktop when you remove their grid.
- Grids show correctly when a wallpaper slideshow or wallpaper app is running.
- Every part of the source code is now commented.

## 1.0.0 (November 2026)

First release.

- **Grids:** shaded, see-through boxes for your desktop icons. You can set each grid's:
  - name and color
  - see-through level
  - icon size
  - layout (large icons or list)
  - sort order
- **Moving files:** drag files in from the desktop, Explorer or another grid, and drag them out the same way. Right-click an icon to open, rename, delete (to the Recycle Bin), cut, copy or paste it, move it to another grid, or see its Properties.
- **Roll-up:** double-click a grid's title to shrink it to just the title bar. Point at it to peek inside.
- **Lock** a grid's position and size. Grids snap neatly to screen edges and to each other.
- **Folder Portals:** show any folder on the desktop and browse into its sub-folders.
- **Rules:** new desktop files are sorted into grids automatically, by kind, file ending or name pattern. **Organize my desktop** sets everything up in one click.
- **Quick-hide:** double-click empty desktop to hide all grids and desktop icons.
- **Peek:** press Ctrl+Alt+Space to bring every grid in front of your open windows.
- **Icon looks:**
  - faded until you point at it
  - grayscale
  - tinted with the grid color

  Photos and videos can show thumbnails.
- **Snapshots** of your whole layout. Positions are remembered separately for each monitor arrangement.
- **Automatic updates:** each download is checked against its published SHA-256 fingerprint before it is installed. You can turn automatic updates off on the Options tab.
