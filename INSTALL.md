# Installation

User-local installation — only the dependency packages need root; the
thumbnailer itself goes into your home directory and overrides the distro's
stock `folder.thumbnailer` for your user only.

## 1. Requirements

- Thunar + Tumbler (any Thumbnailer1 client should work; Thunar is the
  tested one)
- Python 3 with Pillow + NumPy
- PyGObject (`python3-gi`) — used for D-Bus child-thumbnail requests, Gio
  content-types/icons and reading the GTK icon theme. Without it only
  already-cached thumbnails can be used (no requests, no icon fallback)
- ImageMagick (`imagemagick`) — only to rasterise SVG theme icons when needed

Debian / Ubuntu:

```sh
sudo apt update
sudo apt install thunar tumbler python3 python3-pil python3-numpy \
                 python3-gi imagemagick
```

Fedora: `sudo dnf install thunar tumbler python3 python3-pillow python3-numpy \
python3-gobject ImageMagick`
Arch: `sudo pacman -S thunar tumbler python python-pillow python-numpy \
python-gobject imagemagick`
(other distros: the equivalents of Pillow, NumPy, PyGObject, ImageMagick,
Tumbler)

You do **not** need: pip, a venv, libvips, or root for the install below.

## 2. Clone and install the script

```sh
git clone https://github.com/xenon134/win-folder-thumbnailer.git
cd win-folder-thumbnailer

install -Dm755 win-folder-thumbnailer ~/.local/bin/win-folder-thumbnailer
```

## 3. Register the thumbnailer

The user-local `folder.thumbnailer` shadows the distro one of the same
name (usually `/usr/share/thumbnailers/folder.thumbnailer`). The template
in this repo contains the placeholder `/home/you` — substitute your home:

```sh
mkdir -p ~/.local/share/thumbnailers
sed "s|/home/you|$HOME|" folder.thumbnailer \
    > ~/.local/share/thumbnailers/folder.thumbnailer
cat ~/.local/share/thumbnailers/folder.thumbnailer
```

Expected content (with your home directory):

```ini
[Thumbnailer Entry]
Version=1.0
Encoding=UTF-8
Type=X-Thumbnailer
Name=Windows Folder Preview Thumbnailer
MimeType=inode/directory;
Exec=/home/you/.local/bin/win-folder-thumbnailer %s %i %o %u
```

## 4. Restart Tumbler (important)

Tumbler loads `.thumbnailer` files when it starts; a running Tumbler will
not notice the new file until restarted:

```sh
systemctl --user restart tumblerd.service
# or, equivalently: pkill tumblerd   (it reactivates on demand via D-Bus)
```

## 5. (Optional) Configuration

Copy `config.example.json` to `~/.config/win-folder-thumbnailer/config.json`
and edit:

```json
{
  "max_images": 3,
  "request_child_thumbs": true,
  "request_timeout": 8,
  "request_limit": 12
}
```

| Key | Meaning |
|---|---|
| `max_images` | Tiles drawn per folder. The tile count is always `min(max_images, direct children)` (folders with any child preview; duplicates are used to fill distinct representations). Layouts exist for 1–3 tiles; >3 reuses the 3-tile layout |
| `request_child_thumbs` | Ask Tumbler to generate missing child thumbnails first (recommended). Set `false` to only reuse already-cached thumbnails, falling back to file icons |
| `request_timeout` | Seconds to wait for child thumbnails per folder (slow network shares: raise it; impatient browsing: lower it) |
| `request_limit` | How many shuffled files (max) to request missing thumbnails for in one batch |

(The pre-0.2 `recursive` key is ignored if present: subfolders are shown
as folder icons and never traversed.)

## 6. Verify

Direct test on any folder (writes a PNG you can open):

```sh
~/.local/bin/win-folder-thumbnailer 256 ~/Pictures /tmp/preview.png
xdg-open /tmp/preview.png
```

Exit code 1 = no children (empty folder) or every representation failed
(Thunar will show the plain folder icon). Any folder with at least one
file or subfolder should succeed via thumbnails or icons. Debug output:

```sh
WIN_PREVIEW_DEBUG=1 ~/.local/bin/win-folder-thumbnailer 256 ~/Pictures /tmp/preview.png
```

End-to-end test through Tumbler (regenerates the cached large thumbnail):

```sh
gdbus call --session --dest org.freedesktop.thumbnails.Thumbnailer1 \
  --object-path /org/freedesktop/thumbnails/Thumbnailer1 \
  --method org.freedesktop.thumbnails.Thumbnailer1.Queue \
  "['file://$HOME/Pictures']" "['inode/directory']" "large" "foreground" "uint32 0"
ls ~/.cache/thumbnails/large/
```

Then open the parent folder in Thunar in **icon view** with thumbnails
enabled (Preferences → Display → Show thumbnails; set it to *Always* if
your previews live on `gvfs://` network locations — kernel mounts such as
CIFS/NFS/NTFS count as local). Per-folder, remembered zoom levels also
apply: zoom in if a remembered small icon size makes previews hard to see.

## 7. Force-refresh a stale preview

Thumbnails are cached by folder URI + mtime. To force regeneration:

```sh
rm -f ~/.cache/thumbnails/*/"$(printf %s "file://$HOME/Pictures" | md5sum | cut -d' ' -f1)".png
```

(Adjust the path; the URI must be the absolute `file://` URI of the folder,
with any spaces/specials as-is.)

## Troubleshooting

- **Previews never appear, plain folders everywhere**
  - Did you restart `tumblerd` after installing (step 4)?
  - Is Thunar in icon view with thumbnails on (step 6)?
  - Does the direct test (step 6) succeed? If it exits 1, the folder is
    empty or every child's thumbnail/icon resolution failed — run it with
    `WIN_PREVIEW_DEBUG=1` to see which.
  - Check what Tumbler thinks it supports:
    `gdbus call ... GetSupported` and look for `inode/directory`.
- **Old `folder.jpg` behaviour instead**
  A `folder.jpg`/`cover.jpg` in the folder is honoured first by design.
  Rename/remove it to get the auto-composite. If the distro thumbnailer
  seems to win instead, confirm
  `~/.local/share/thumbnailers/folder.thumbnailer` exists and restart
  `tumblerd` again.
- **Slow on network shares**
  Lower `request_timeout` and/or `request_limit`, or set
  `request_child_thumbs: false` to skip waiting (tiles then use cached
  thumbnails or file icons).
- **Want logs**
  `WIN_PREVIEW_DEBUG=1` on a direct run prints selection and D-Bus request
  results to stderr; Tumbler's own messages go to the user journal
  (`journalctl --user -t tumbler` is not used — use
  `journalctl --user --since today | grep -i thumb`).

## Uninstall / rollback

```sh
rm -f ~/.local/share/thumbnailers/folder.thumbnailer
rm -f ~/.local/bin/win-folder-thumbnailer
rm -rf ~/.config/win-folder-thumbnailer
systemctl --user restart tumblerd.service
```

The distro's stock thumbnailer (`/usr/share/thumbnailers/folder.thumbnailer`,
manual `folder.jpg`/`cover.jpg` only) becomes active again immediately.
Optionally clear generated previews:

```sh
rm -rf ~/.cache/thumbnails/large ~/.cache/thumbnails/normal \
       ~/.cache/thumbnails/x-large ~/.cache/thumbnails/xx-large
# (they regenerate on demand for all files)
```
