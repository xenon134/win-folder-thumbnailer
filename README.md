# win-folder-thumbnailer

Windows-Explorer-style folder previews for Thunar (and any other
Thumbnailer1 client): an open folder, tinted to match your icon theme, with
1–3 of the folder's own photos sticking out of it.

![Previews rendered by win-folder-thumbnailer](screenshots/grid.png)

Individual renders: [1 image](screenshots/preview-1-image.png) ·
[2 images](screenshots/preview-2-images.png) ·
[3 images](screenshots/preview-3-images.png)

## Features

- Windows Explorer-style composition: procedurally drawn open folder
  (back panel with tab + front flap), 1–3 child thumbnails perspective-warped
  between them at increasing tilt, with soft shadows and rounded corners.
- Folder tint sampled automatically from the current GTK icon theme's
  folder icon (median opaque colour), so it follows theme changes.
- Child selection, in order:
  1. Manual override image: `.folder_thumb.png/.jpg`, `folder.jpg/png`,
     `.folder.jpg/png`, `cover.jpg/png`, `.cover.jpg/png`
  2. Direct child media files, sorted case-insensitively by name
     (images and videos interleaved)
  3. Recursive fallback: first subfolder (BFS, depth ≤ 2) containing media
- Reuses existing thumbnails from `~/.cache/thumbnails` when they are fresh
  (cache mtime ≥ source mtime); otherwise requests them from the thumbnail
  service over D-Bus (`org.freedesktop.thumbnails.Thumbnailer1`, background
  scheduler) and waits up to a configurable timeout.
- Decode fallback if no cached/requested thumbnail exists: Pillow
  (EXIF-transposed) for images, ImageMagick for formats Pillow can't open,
  FFmpeg first/second frame for videos.
- Hidden files are skipped; folders inside the thumbnail cache itself are
  refused; directory scans are capped so huge/slow folders fail fast.
- Size handling: accepts the thumbnailer-spec pixel size (`%s`) or flavour
  names (`normal`/`large`/`x-large`/`xx-large`), clamped to 16–2048 px.
- User-local install: no root needed for the thumbnailer itself.
- Optional config file `~/.config/win-folder-thumbnailer/config.json`:
  `max_images`, `request_child_thumbs`, `request_timeout`, `recursive`
  (see `config.example.json`).

Supported child types by extension: jpg/jpeg/jfif, png, webp, gif, bmp,
tif/tiff, ico, tga, heic/heif, avif, jxl, svg, and
mp4/mkv/webm/avi/mov/m4v/mpg/mpeg/wmv/flv/ts/ogv (subject to a thumbnailer
existing for the type — see Issues).

## Requirements

- Thunar + Tumbler (tested), or another Thumbnailer1 client
- Python 3 with Pillow and NumPy (`python3`, `python3-pil`, `python3-numpy`
  on Debian/Ubuntu); PyGObject (`python3-gi`) for D-Bus child-thumbnail
  requests and theme lookup — without it the script still works via direct
  decoding, just slower on first view
- ImageMagick and FFmpeg as decode fallbacks (`imagemagick`, `ffmpeg`)

Full step-by-step installation, verification and troubleshooting:
**[INSTALL.md](INSTALL.md)**.

## How it works

1. Tumbler (Thumbnailer1) asks the script for a thumbnail of a directory
   (`inode/directory`) whenever Thunar shows large icons with thumbnails on.
2. The script picks candidate child files (see Features), reuses or requests
   their thumbnails, and decodes directly only if that fails.
3. It crops each child thumbnail to the portrait tile aspect, perspective-
   warps it into a tilted quad, and composites: folder back → shadows →
   photos (back-most first) → flap shadow → front flap.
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

## Known issues & limitations

- **Stale previews.** Thumbnails are keyed by folder URI + mtime. Replacing
  an image's contents in place, or changing only deep subfolder contents
  (recursive fallback), may not update the preview. Delete the folder's
  cache file (see INSTALL.md) or change the folder's entries to force it.
- **Selection is alphabetical** (case-insensitive filename), not
  Explorer's internal ordering and not an "interestingness" heuristic.
  Rename files or drop a `folder.jpg` in to control the preview.
- **Recursion is shallow**: first subfolder containing media, BFS depth ≤ 2,
  and at most 50 subfolders examined per level; at most 4000 entries scanned
  per directory.
- **Parallelism is bounded by Tumbler.** Thunar aggregates visible files
  into one Thumbnailer1 job; within a job, folders are processed largely
  sequentially. Child-thumbnail requests use the background scheduler, and
  each folder can block up to `request_timeout` (default 8 s) waiting, which
  is the main cost on slow network shares.
- **Format coverage depends on your installed thumbnailers.** Unusual
  formats with no cached thumbnail and no ImageMagick delegate are skipped.
  GIF/animated images show a single frame. Videos use the thumbnailer's
  frame (FFmpeg fallback seeks to 1 s, then tries the first frame).
  MIME hints for the D-Bus request come from `mimetypes.guess_type`, so
  exotic extensions (e.g. `.jfif`) may be sent as `application/octet-stream`.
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
