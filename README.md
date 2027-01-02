# OpenTR Custom Package Feed

Static `opkg` package feed for **OpenTR** (hosted via GitHub Pages at `https://levi-45.github.io/opentr-feed`).

## Included Packages
- **OpenTR-AGlare** (`enigma2-plugin-skins-aglare`) — OpenTR Edition FHD skin
- **Levi45 Plugin Suite** (`enigma2-plugin-extensions-levi45*`) — all 10 pre-integrated plugins
- **OAWeather OpenTR** (`enigma2-plugin-extensions-oaweather`) — TV-safe buttons & fast native FHD backgrounds
- **OpenTR Branding & Defaults** (`opentr-bootlogo`, `opentr-spinner`, `opentr-default-settings`, `opentr-version-info`)

## Enabling on an Existing OpenTR Receiver
New OpenTR builds include `/etc/opkg/opentr-custom-feed.conf` automatically. To enable it on an already-flashed box (ARM `sf8008` / `dm920` / `vusolo4k`):

```bash
cat <<'EOF' > /etc/opkg/opentr-custom-feed.conf
src/gz opentr-custom-all https://levi-45.github.io/opentr-feed/all
src/gz opentr-custom-cortexa15hf-neon-vfpv4 https://levi-45.github.io/opentr-feed/cortexa15hf-neon-vfpv4
EOF
opkg update
```

## Publishing Updates
From `opentr-oe-core`:

```bash
make publish-feed
cd ../opentr-feed
git add . && git commit -m "Update OpenTR feed" && git push
```
