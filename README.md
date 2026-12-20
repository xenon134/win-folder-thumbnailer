# win-folder-thumbnailer

Windows-Explorer-style folder previews for Thunar (and any other
Thumbnailer1 client): an open folder, tinted to match your icon theme, with
up to 3 of its children sticking out of it — photos, PDF pages, or file
icons, whichever Thunar itself would show for those children. **Any**
folder with at least one file or subfolder gets a preview.

![Previews rendered by win-folder-thumbnailer](screenshots/grid.png)

![PDF, icon, nested-folder and photo previews](screenshots/grid-2.png)

Individual renders: [1 image](screenshots/preview-1-image.png) ·
[2 images](screenshots/preview-2-images.png) ·
[3 images](screenshots/preview-3-images.png) ·
[PDF](screenshots/preview-pdf.png) ·
[file icons](screenshots/preview-icons.png) ·
[nested folders](screenshots/preview-nested-folders.png)

## Features

- Windows Explorer-style composition: procedurally drawn open folder
  (back panel with tab + front flap), up to 3 child representations
  perspective-warped between them at increasing tilt, with soft shadows
  and rounded corners.
- Folder tint sampled automatically from the current GTK icon theme's
  folder icon (median opaque colour), so it follows theme changes.
- **Any folder with ≥1 direct child previews.** Selection:
  1. Manual override image: `.folder_thumb.png/.jpg`, `folder.jpg/png`,
     `.folder.jpg/png`, `cover.jpg/png`, `.cover.jpg/png` (single tile)
  2. Otherwise a seeded shuffle of the direct children (seed = hash of the
     folder *name*), files shuffled separately from subfolders.
     Tiles are filled from shuffled **files first** (de-duplicated by
     representation), then from **subfolders as folder icons only** —
     subfolder contents are never traversed — then back-filled with
     duplicates, so the tile count is always
     `min(max_images, direct children)` (barring failures/manual override).
- Each tile mirrors Thunar's own icon for that child:
  1. fresh thumbnail from `~/.cache/thumbnails` (any file type), else
  2. thumbnail requested from the system thumbnail service over D-Bus
     (`org.freedesktop.thumbnails.Thumbnailer1`, background scheduler;
     MIME types from Gio, only types the service claims to support;
     first `request_limit` shuffled files, configurable timeout), else
  3. the child's themed file icon (Gio `standard::icon` resolved in the
     current icon theme; trimmed, transparent, letterboxed into the tile).
  This script never decodes original files itself — all file→thumbnail
  conversion is delegated to the system thumbnailers, exactly as Thunar
  does, so every format your system thumbnailers support works, including
  PDFs, documents, audio covers, RAW, etc.
- Hidden entries are skipped; folders inside the thumbnail cache itself
  are refused; directory scans are capped (4000 entries) so huge/slow
  folders fail fast.
- Size handling: accepts the thumbnailer-spec pixel size (`%s`) or flavour
  names (`normal`/`large`/`x-large`/`xx-large`), clamped to 16–2048 px.
- User-local install: no root needed for the thumbnailer itself.
- Optional config file `~/.config/win-folder-thumbnailer/config.json`:
  `max_images`, `request_child_thumbs`, `request_timeout`,
  `request_limit` (see `config.example.json`).

## Requirements

- Thunar + Tumbler (tested), or another Thumbnailer1 client
- Python 3 with Pillow and NumPy (`python3`, `python3-pil`, `python3-numpy`
  on Debian/Ubuntu); PyGObject (`python3-gi`) for D-Bus child-thumbnail
  requests, Gio content-types/icons and theme lookup — without it the
  script falls back to already-cached thumbnails only, then gives up
  (icons and requests both need Gio)
- ImageMagick (`imagemagick`) only to rasterise SVG theme icons when needed

Full step-by-step installation, verification and troubleshooting:
**[INSTALL.md](INSTALL.md)**.

## How it works

1. Tumbler (Thumbnailer1) asks the script for a thumbnail of a directory
   (`inode/directory`) whenever Thunar shows large icons with thumbnails on.
2. The script seeded-shuffles the direct children (files preferred over
   subfolders), and for each builds its Thunar-style representation:
   cached thumbnail → D-Bus-requested thumbnail → themed icon.
3. Thumbnails are crop-filled to the portrait tile aspect; icons are
   trimmed and letterboxed transparently. Each tile is perspective-warped
   into a tilted quad and composited: folder back → shadows → tiles
   (back-most first) → flap shadow → front flap.
4. The PNG is handed back to Tumbler, cached under the folder's URI hash,
   and displayed by Thunar like any other thumbnail.

## How this came to be

A short, chronological account of how this project was built (December 2026,
Debian 13 / Thunar 4.20.2):

1. **The wishlist.** Two things were wanted in Thunar: folder previews like
   Windows Explorer (photos inside folders visible on the folder icon), and
   per-folder sorting. A rebuild of Thunar from source was considered the
   last resort.
2. **Sorting turned out to be free.** Thunar already supports
   per-directory view/sort settings ("Remember view settings for each
   folder", stored as GVFS `metadata::thunar-*` on the directory). Enabling
   it solved that half with a checkbox.
3. **Folder previews: research first.** The stock MX/Debian
   `folder-thumbnailer` script only honours a manually placed
   `folder.jpg`/`cover.jpg`. Existing open-source projects were checked:
   cover-thumbnailer (auto-previews only for XDG Music/Pictures folders,
   CD-case/portfolio styling — not wanted), folderpreview by hxss
   (any folder, child-thumb cache + D-Bus requesting, but flat tiles pasted
   over a folder icon), GNOME directory-thumbnailer (single image only),
   Dolphin's native previews (flat tiles), thud and various
   `.folder.png` scripts (manual covers only). **Nothing on Linux rendered
   the Windows open-folder style.**
4. **The target look.** Reference screenshots of Windows Explorer were
   supplied: an open yellow folder with 1–3 photos tilted and sticking out,
   front flap overlapping their lower-left.
5. **First prototype (dead end).** Splitting the current theme's
   (`Windows-10-Icons`) folder PNG into back/front layers by its colour
   seam. It worked, but that artwork is tall/portrait, so previews clipped
   at the edges and the silhouette fought the landscape reference.
6. **Second prototype.** A procedurally drawn landscape folder (tabbed back
   panel, steep front flap) tinted from the theme icon, with photos warped
   between the layers. An early bug had Pillow's perspective coefficients
   solved source↔target backwards, collapsing every photo into a strip;
   fixing that and tuning flap geometry/shadows over several viewed
   iterations produced the current look.
7. **Closest base, adapted.** folderpreview was the nearest open-source
   base (child selection, thumbnail-cache reuse, background D-Bus requests,
   MIT licence). Its logic was adapted into a dependency-light standalone
   Python script (system Pillow/NumPy/FFmpeg instead of a libvips venv),
   with the new renderer replacing its tile renderer.
8. **Installed and verified user-locally**: script in `~/.local/bin`, a
   same-named `folder.thumbnailer` in `~/.local/share/thumbnailers`
   shadowing the distro one, `tumblerd` restarted to load it. Verified by
   direct runs (1/2/3 images, nested-only, video-only, empty) and
   end-to-end through Tumbler for real folders on ext4 and NTFS
   (`~/Wallpapers`, `/local/diskD/deep/Pictures`), ~0.3 s per folder.
9. **Published.** Packaged as this repository with install docs and
   screenshots.
10. **v0.2.0 redesign — every folder previews, Thunar-mirrored.** Four real
    folders (spreadsheets, PDFs, HTML/zips, audio) turned out to have no
    preview at all, because v0.1 only accepted image/video files and decoded
    some formats itself. Feedback redefined the goal: *any* folder with at
    least one file previews, using whatever Thunar shows for each child —
    its system thumbnail if there is one, otherwise its themed icon — so
    all format support is inherited from the system's thumbnailers instead
    of being re-implemented. Selection became the seeded shuffle described
    in Features (files preferred, subfolders shown as folder icons without
    being traversed, duplicates back-filled to guarantee the tile count),
    the self-decoding fallback and extension lists were deleted, and the
    script shrank accordingly. Verified on the four problem folders, a
    PDF-only folder, icon-only and nested-only synthetic folders, and
    end-to-end through Tumbler.

## Known issues & limitations

- **Stale previews.** Thumbnails are keyed by folder URI + mtime. Replacing
  a file's contents in place may not update the preview. Delete the folder's
  cache file (see INSTALL.md) or change the folder's entries to force it.
- **Selection is a seeded shuffle by folder name**, not Thunar's current
  sort order and not an "interestingness" heuristic. Two folders with the
  same name (different paths) get the same shuffle for the same entry
  names; renaming the folder reshuffles. Drop a `folder.jpg` in to control
  the preview explicitly.
- **Subfolders are never traversed.** A subfolder's tile is its folder
  icon only (no contents peeked, no nested previews generated); archive
  contents are likewise not inspected (a `.zip` shows the zip icon).
  Folders containing only subfolders therefore show fanned folder icons.
- **Duplicate tiles by design.** When distinct representations are fewer
  than the target count (e.g. 18 audio files → one audio icon), tiles are
  back-filled with duplicates so the count is
  `min(max_images, direct children)`. The manual-override case is the one
  exception: a `folder.jpg`/`cover.jpg` shows as a single tile.
- **Thumbnail requests are batched and capped.** Only the first
  `request_limit` (default 12) shuffled files have missing thumbnails
  requested per folder; later files may show their icon here even though
  Thunar would thumbnail them when opened. Each folder can block up to
  `request_timeout` (default 8 s) waiting — the main cost on slow shares.
  At most 4000 direct entries are scanned per folder.
- **Format coverage is exactly your system's.** If no installed thumbnailer
  supports a type, its tile is the themed file icon — mirroring Thunar.
  Animated images show the thumbnailer's single frame. Audio shows cover
  art only if the system thumbnailer produces one for that MIME type.
- **Parallelism is bounded by Tumbler.** Thunar aggregates visible files
  into one Thumbnailer1 job; within a job, folders are processed largely
  sequentially. Child-thumbnail requests use the background scheduler.
- **Appearance** is an approximation of the Windows composition, drawn
  flat: the folder shape is fixed (only its tint follows the theme), so
  non-Windows themes don't get their own folder artwork reproduced.
  Scalable SVG theme icons need ImageMagick to rasterise for colour
  sampling; without it a default yellow is used.
- **Icon view only.** Like all Thunar thumbnails, previews appear in icon
  view (detailed/compact views show icons, not these composites).
- **Network locations (`gvfs://`)** are governed by Thunar's thumbnail
  mode setting ("Only local files" skips remote shares); kernel mounts
  (CIFS/NFS/NTFS) count as local.
- **Tested on** Debian 13 (Thunar 4.20.2, Tumbler, Python 3.13, Pillow 11,
  xfwm-wayland) with the Windows-10-Icons theme, on ext4 and NTFS folders.
  Other distros/themes/clients are untested.

## Uninstall

Remove `~/.local/share/thumbnailers/folder.thumbnailer` (and optionally
`~/.local/bin/win-folder-thumbnailer` and its config), restart `tumblerd`,
and clear cached previews if desired. The distro's stock
`folder-thumbnailer` then becomes active again. Details in
[INSTALL.md](INSTALL.md#uninstall--rollback).

## Credits

- Child-selection/thumbnail-request logic based on
  [folderpreview](https://gitlab.com/hxss-linux/folderpreview) by
  Sergey Khobta (hxss), MIT licence — see `LICENSE`.
- Inspired by the Windows Explorer folder-thumbnail composition.
  Not affiliated with Microsoft, Xfce, or the GNOME project.
