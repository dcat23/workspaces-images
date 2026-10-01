# macchiato-windows-11

**A full Ubuntu Noble XFCE desktop for Kasm, styled to look like Windows 11.**

Built on the `macchiato23/kasm-core-macchiato-windows-11` core image, which provides the Windows 11
look: Fluent GTK/xfwm4 theme, Win11 icons, Bibata cursor, Inter font, and a centered taskbar
(Whisker menu + Docklike) with the tray and clock in the bottom-right corner. This image adds
applications on top and pins Firefox to the taskbar.

---

## What's Included

### Theme (from the core image)

See the core image README (`workspaces-core-images/docs/core-macchiato-windows-11/README.md`)
for the full theme stack. Theme config lives in the core repo under
`src/ubuntu/xfce-macchiato-windows-11/.config/` and `src/ubuntu/install/win11_theme/`.

### Applications

| Application | Package / Source | Notes |
|---|---|---|
| **Firefox** | Mozilla PPA | Default web browser; pinned to taskbar |

### Base Tools

| Component | Source |
|---|---|
| Alias CLI | `src/ubuntu/install/tools/install_alias_cli.sh` |
| Misc tools | `src/ubuntu/install/misc/install_tools.sh` |

---

## Build

```bash
# Docker Compose (from repo root)
docker compose build windows-11

# Direct
docker build \
  -t macchiato23/kasm-macchiato-windows-11:develop \
  -f dockerfile-macchiato-windows-11 \
  .

# Against a specific core tag
docker build \
  --build-arg BASE_TAG=1.17.0 \
  -t macchiato23/kasm-macchiato-windows-11:1.0 \
  -f dockerfile-macchiato-windows-11 \
  .
```

---

## Run

```bash
# Docker Compose
docker compose up windows-11

# Direct
docker run --rm -it \
  --shm-size=512m \
  -p 6901:6901 \
  -e VNC_PW=password \
  macchiato23/kasm-macchiato-windows-11:develop
```

Access via browser at `https://<host>:6901` — user: `kasm_user`, password: `password`.

---

## Customization

Pinned taskbar apps are desktop IDs in `$HOME/.config/xfce4/panel/docklike-7.rc`. This image
overrides the core's pin list in `dockerfile-macchiato-windows-11` to add `firefox`. Only pin apps
the image ships — a missing app renders as an empty taskbar button.

Theme changes (dark mode, panel layout, wallpaper) belong in the core image.

---

## Image Metadata

| Field | Value |
|---|---|
| **Base image** | `macchiato23/kasm-core-macchiato-windows-11:develop` |
| **Image name** | `macchiato23/kasm-macchiato-windows-11:develop` |
| **Dockerfile** | `dockerfile-macchiato-windows-11` |
| **Type** | Full desktop |
| **Install scripts** | `src/ubuntu/install/misc/` |
| | `src/ubuntu/install/tools/` |
| | `src/ubuntu/install/firefox/` |
| | `src/ubuntu/install/cleanup/` |

---

## Known Limitations

### Persistent Profiles

The theme is baked into `/home/kasm-default-profile`. A persistent profile that was created
before this image was used keeps its own XFCE config and overrides the theme. Delete the
user's saved profile to pick up changes.

### Compositing Disabled

`xfwm4` compositing is turned off for VNC performance, so window shadows and taskbar
translucency are reduced compared with real Windows 11.

### No Microsoft Assets

Windows 11 wallpapers, fonts (Segoe UI), and icons are Microsoft IP and are not included. The
image uses open-source lookalikes and a generated wallpaper. For a Segoe UI variant, see the
older `macchiato-windows` image (`dockerfile-macchiato-windows`).
