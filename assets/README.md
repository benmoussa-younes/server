# The product's visuals

Server Edition's default visual set is proprietary
(`LicenseRef-Proprietary`) and lives here in the source archive: a wallpaper,
a mark and a GRUB image. The SVG sources are next to the rendered PNGs. No file
in this directory is shipped in the collection, because `galaxy.yml` excludes
`assets/`.

The Plymouth theme is not here: it ships inside `roles/plymouth/files/theme/`
under `GPL-2.0-or-later`, with its upstream copyright. The `branding` role
installs a GRUB menu image only when a site sets `branding_grub_image_source`;
the collection ships no image. A site that wants the wallpaper, mark or GRUB
image copies it and declares its own path; the product names the machine through
`identity_name`, not through an image.

| File | Size | Use |
|---|---|---|
| `server-wallpaper.svg` / `server-wallpaper.png` | 3840×2160 | a desktop wallpaper |
| `server-logo.svg` / `server-logo-64.png` | 512×512 / 64×64 | the mark and its rendered login PNG |
| `server-grub.svg` / `server-grub.png` | 1920×1080 | the GRUB menu image; set `branding_grub_image_source` |
| `transparent.png` | 1×1 | a neutral placeholder |

The Verdant Signal palette is the product's default. A fork or a site that wants
its own marks replaces these files or points its own roles at its own paths, and
keeps its own licence for them. The names and visual marks are project brand
identifiers: see [`../TRADEMARK.md`](../TRADEMARK.md).
