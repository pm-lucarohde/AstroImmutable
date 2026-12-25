# CLAUDE.md

## What this is

AstroImmutable is a custom Fedora **bootc/OSTree** KDE Plasma 6 image built from `quay.io/fedora-ostree-desktops/kinoite:45`
and published to `ghcr.io/pm-lucarohde/astroimmutable`. There is no application code — the repo *is* the OS definition.
Signed with cosign (`cosign.pub`); the key lives in the `SIGNING_SECRET` secret.

## Layout

| Path | Role |
| --- | --- |
| `Containerfile` | Three stages: `builder` compiles the NVIDIA, Xbox controller and VirtualBox akmods against the CachyOS kernel, `ghostty-builder` builds Ghostty from tip, then the target image installs the results and runs `build.sh`. |
| `build_files/build.sh` | Build time, as root: repos, package add/remove, themes, systemd units, kargs, Brave policies, sysctl/zram, PipeWire, EasyEffects. |
| `build_files/firstlogin-setup.sh` | Once per user at first graphical login: KDE config, Flatpaks, locale, Brave profile, distrobox, SDKMAN. |
| `build_files/config/` | KDE dotfiles baked into `/usr/share/astroimmutable/config`, copied to `~/.config` at first login. |
| `build_files/{wallpaper,avatar,bin}/`, `outputs.ron` | Assets embedded into the image. |
| `Justfile`, `disk_config/*.toml` | Local build / VM / lint helpers (upstream ublue template) and bootc-image-builder configs for qcow2/raw/ISO. |
| `.github/workflows/build.yml` | Build + push + sign on push to `main`, on PRs, and at 19:57 UTC every 3rd day of the month. `build-disk.yml` then builds an Anaconda ISO, `retry.yml` re-runs a failed build after 15 min, up to three attempts. |

## The build-time vs. first-login split

The single most important distinction when adding something.

- **Build time (`build.sh`)** — root, no session, no user home, no D-Bus. System-wide packages, files under `/usr`,
  systemd units, policy.
- **First login (`firstlogin-setup.sh`)** — runs as the logged-in user via the user unit
  `astroimmutable-firstlogin.service` (symlinked into `/etc/systemd/user/default.target.wants`). Anything needing
  `$HOME`, a Plasma session, D-Bus or per-user Flatpaks goes here.

It guards itself twice: exit for UID < 1000 (else it also runs in the `cosmic-greeter` session) and exit if
`~/.local/state/astroimmutable/setup_done` exists. **The stamp is only touched at the very end**, so any failure re-runs
the whole script next login — every step must be idempotent. Fragile network steps (distrobox, SDKMAN) come last,
wrapped in `set +e`.

## Conventions

- Comments are **English** everywhere, kept to at most five lines per block; the long version of a
  measurement belongs in this file, not next to the code.
- Use the retry wrappers (`_retry`, `_dnf5_install`, `_flatpak_install`; 3 × 30 s) for new network calls, plus
  `--speed-limit 10000 --speed-time 30` on `curl`.
- Sections are separated by the `# ----` banner style. Keep it.
- Non-critical fetches (JetBrains Toolbox, GE-Proton) print `WARNING: ... skipping` instead of failing the build.
- `build.sh` runs under `set -ouex pipefail`, `firstlogin-setup.sh` under `set -euo pipefail`.

## Gotchas that have already cost time

- **`ConditionFirstBoot=` never fires on bootc/ostree**, because Anaconda/ostree populate `/etc` and `machine-id`
  differently. Run an idempotent command every boot (see `astroimmutable-grub-hide.service`) or use your own stamp file.
- **The wallpaper cannot ship via `plasma-org.kde.plasma.desktop-appletsrc`** — its containments are keyed to a
  per-install `activityId`, so plasmashell discards them. Use `plasma-apply-wallpaperimage` at first login and wait
  until `evaluateScript 'print(desktops().length)'` reports ≥ 1; a `Peer.Ping` is *not* enough, plasmashell registers on
  the bus before its containments exist.
- **`xwaylandvideobridge` parks an invisible window in the middle of a screen**, and KWin refuses to centre a new
  window that would cover an existing one completely: `cascadeIfCovering` offsets it by +53,+29 instead. Windows
  therefore opened below right of centre on that monitor only, and only at sizes that fully covered the bridge — a
  window 10 px narrower, or too large to be offset without leaving the screen, still landed centred. `build.sh`
  removes the package; it is only needed to screencast *from* an X11 application.
- **Brave ships two desktop files.** `com.brave.Browser.desktop` is only an app-id anchor for the XDG portal
  (`NoDisplay=true`; `build.sh` strips its `MimeType=` so it stops appearing twice under Default Applications); the real
  entry is `brave-browser.desktop`, `Exec` being `/usr/bin/brave-browser-stable`.
- **`GTK_THEME` colours the chrome, not the page.** Brave's GTK mode reads `gtk-theme-name`, which Plasma never writes
  into `~/.config/gtk-3.0/settings.ini` — force it per-app in an overriding desktop file, never by editing
  `settings.ini` (kde-gtk-config rewrites it on every colour-scheme change). Web content additionally needs
  `--force-dark-mode`, because `prefers-color-scheme` comes from Chromium's DarkModeManager: measured live, default,
  `system_theme=1` and `system_theme=1` + `GTK_THEME=Breeze-Dark` all stay light. Under a bare Xvfb the GTK route *does*
  go dark (no portal → toolkit theme), so neither a headless nor a session-less test proves anything here.
- **Twitch 1440p is HEVC, and Chromium has no software HEVC decoder.** On NVIDIA, VA-API is blocked by default
  (`VaapiOnNvidiaGPUs`), so `MediaSource.isTypeSupported('hvc1…')` is `false` and the player greys 1440p out with
  "Device or settings issue". Measured 2026-09-19 one flag at a time in fresh profiles with the same policies:
  `--enable-features=VaapiOnNvidiaGPUs` alone makes an HEVC file play in a real window (182 frames/6 s, 0 dropped,
  `NotSupportedError` without it); `--use-gl=angle --use-angle=gl` is only needed *headless* and proves nothing
  about the session, `LIBVA_DRIVER_NAME=nvidia`, `--ignore-gpu-blocklist` and `AcceleratedVideoDecodeLinuxGL` change
  nothing. Media in a background tab stalls at `readyState 0` — activate the tab before measuring playback. The flag
  rides on the same overriding desktop file as `--force-dark-mode`, so an existing install needs its
  `~/.local/share/applications/brave-browser.desktop` patched by hand — `firstlogin-setup.sh` does not run again.
  Twitch's own verdict is in the master playlist's `com.amazon.ivs.unavailable-media` session data (base64 JSON with
  `FILTER_REASONS`/`AUTHORIZATION_REASONS`); the player fetches it from a worker, invisible to the page's Network
  panel and `performance` entries.
- **`nvidia-vaapi-driver` 0.0.18 aborted Chromium's GPU process on video surfaces of ≤ 171 rows; 0.0.19 fixes it.**
  Luma and chroma got different DRM modifiers there, and Chromium's `CHECK_EQ` — *"The modifier should not change for
  different planes."* — turned that into SIGTRAP / `exit_code=133`; Twitch then showed "Error #3000", on any page,
  because hover previews (284×160), ads and thumbnails are that small. Fixed upstream by PR #481 (issue #474, released
  2026-12-10), so the workaround `NVD_SINGLE_BUFFER=1` left the Brave desktop file. Measured 2026-12-23 with a
  284×160 HEVC file in real Brave windows: 0.0.18 without the variable dies with 133, 0.0.18 with it and 0.0.19 without
  it both play with 0 dropped frames. Should it return, set the variable on the Brave desktop file *only* — globally it
  corrupts chroma in per-plane importers such as `mpv --hwdec=vaapi`. To repeat the test without windows popping up,
  run Brave with `--ozone-platform=wayland` inside `kwin_wayland --virtual` and use HEVC, which has no software
  fallback; `LIBVA_DRIVERS_PATH` selects an unpacked older driver. `--headless=new` is useless here: at 720p its GPU
  process dies with `exit_code=8704` on either driver, with or without the variable.
- **`brave://welcome` is gated on the `First Run` sentinel**, not on `brave.has_seen_brave_welcome_page`. The headless
  run that seeds the profile never writes that empty file (with *or* without `--no-first-run`), so the first GUI start
  still shows the onboarding even with the pref `true`. `firstlogin-setup.sh` creates it itself.
- **DuckDuckGo opens results in a new tab only through the URL parameter `kn=1`** — its "New window" switch, with no
  policy equivalent. Settings handed to DDG in the URL are *not* saved, so the parameter has to sit on every entry
  point: the policy covers the start page, `NewTabPageLocation` and the omnibox via `DefaultSearchProviderSearchURL`,
  private windows only through `brave.default_private_search_provider_data` in `firstlogin-setup.sh`. Measured
  2026-10-12: `?q=…&kn=1` comes back carrying `settings_url_params={"kn":"1"}`, and DDG passes the parameter into a
  follow-up search typed into its own box (`we_feature_name=search-from-homepage…&kn=1&q=…`); paging needs nothing,
  further results arrive by XHR in the same page. Do not try to prove the effect headless — DDG serves a headless Brave
  the page shell and *zero* result articles — and `html.duckduckgo.com/html` ignores `kn` outright. The private search
  engine is stored separately from the policy; its GUID is Brave's `prepopulate_id` in
  `485bf7d3-0215-45af-87dc-538868%06d` (DuckDuckGo 515, Startpage 510), and Brave does not merge its own `t=bravened`
  back into the stored record.
- **Do not add a NetworkManager `[global-dns-domain-*]` block** in `conf.d` — it killed name resolution. DNS belongs to
  the router; the only DoH is the opportunistic `DnsOverHttpsMode: "automatic"` policy.
- **`bootc-fstab-edit.service` rewrites `/etc/fstab` on first boot**, so BTRFS mount options are applied afterwards by
  `astroimmutable-btrfs-opts.service`, which patches fstab idempotently *and* remounts live.
- **akmods cannot build in the target stage** — hence the builder stage. Without `--kmod` it builds every installed
  akmod, so a new driver just needs its `akmod-*` package on that one install line. `rpm -ivh --nodeps --noscripts` is
  **not** a workaround: skipping the scriptlets skips the akmods run, so no module is produced and the driver silently
  does nothing. Check with `ls /usr/lib/modules/$(uname -r)/extra/`.
- **xone, xpadneo and xpad-noone only install together.** Since xone 0.6.0 (2026-12-23) negativo17's
  `xpad-kmod-common` requires all three kmods at a fixed version, and `akmod-xone` pulls in the other two akmods, so the
  builder makes three kmods. Copy only xone's and dnf fetches the missing ones as akmods, whose `%post` fails in the
  target stage with *Not to be used as root* — run of 2026-12-25. Installed together, no akmod comes in (measured the
  same day against 7.4.0-3). Before that, xone 0.5.8 did not compile on kernel 7.4 at all (`snd_card_free_on_error`):
  a new kernel series can stop the build until every akmod has caught up.
- **The kernel is swapped for `kernel-cachyos`** (COPR `bieszczaders/kernel-cachyos`, needs x86-64-v3), in the
  target stage *before* the akmod RPMs are installed — those require `kernel-uname-r = <cachy-kver>`. Install first,
  remove second: `virtualbox-guest-additions` has a `Requires: kernel` that only `kernel-cachyos-core` keeps
  satisfied. Afterwards `rm -rf` the old `/usr/lib/modules/<fedora-kver>`, because its `initramfs.img` belongs to no
  package and the directory survives the `dnf remove` — `bootc container lint` fails fatally on a second kernel. The
  COPR repo file ships `skip_if_unavailable=True`, which would silently leave Fedora's kernel in place, so the build
  patches it to `False`. Only one kernel per image: the fallback is the previous deployment, not a second entry in
  GRUB. Before switching flavour, read `rpm -qp --scripts` of that flavour's `-core`: `kernel-install` runs from its
  `%posttrans`, `depmod` only from the one of `-modules`, which RPM runs *after* it. Recent builds skip
  `kernel-install` unless `/run/systemd/system` exists, which no build container has; an older build without that
  guard — `kernel-cachyos-lts` at 6.18.42 — fails the whole transaction with `modules.dep is missing`.
- **The initramfs is built by the image now**, once, after `build.sh` — CachyOS declares it only as `%ghost`.
  `dracut --kver "$KVER" --add ostree` writes it to `/usr/lib/modules/$KVER/initramfs.img`, where bootc expects it;
  `hostonly=no` already comes from `20-atomic-nohostonly.conf`. Guard on `modules.dep` first: without the depmod
  scriptlets the image builds and pushes but does not boot. `/boot` has to be emptied afterwards (keep `efi`),
  `kernel-install` fills it during the package install and `nonempty-boot` is fatal. dracut also copies the
  `/root` symlink into the initramfs, so `/var/roothome` must exist for the run (dangling link → red
  `dracut-install: ERROR: installing '/root'`, harmless but it hides real dracut errors) and be `rmdir`ed again
  in the same layer, or it joins the `var-tmpfiles` lint warning.
- **NVIDIA: the kmod alone is not enough, and nouveau must be killed via kargs.** `xorg-x11-drv-nvidia-libs` is required
  for `libEGL_nvidia`/GBM (plus `.i686` for 32-bit Steam/Proton); `-cuda` does not cover it. The base initramfs has
  `nouveau.ko` but not the blacklist, so use `rd.driver.blacklist=nouveau` / `modprobe.blacklist=nouveau` /
  `nouveau.modeset=0` — never a dracut `--add` for NVIDIA, `99-nvidia-dracut.conf` keeps those modules out on
  purpose, and that stays true for the initramfs the image now builds itself. Kargs live in
  `/usr/lib/bootc/kargs.d/*.toml`, not in GRUB config.
- **RPM Fusion and negativo17 ship the same NVIDIA package names at the same version**, and a kmod from one need not
  match the other's userspace. Both stages pin NVIDIA to RPM Fusion via `excludepkgs='*nvidia*'` on `fedora-multimedia`,
  which runs at `priority=1`.
- **Two of the enabled repos contribute nothing, and two that look empty are load-bearing.** Measured 2026-10-12:
  `fedora-cisco-openh264` carries three packages and none is installed — `noopenh264` from plain `fedora` holds the
  slot, a stub that provides only `libopenh264.so.8` so `libavcodec`, `qt6-qtwebengine`, `libheif` and
  `freerdp-libs` resolve; H.264 comes from negativo17's `ffmpeg` plus `x264-libs`, and Firefox, the usual consumer of
  Cisco's build, is not installed. `updates-archive` costs 60 MB of metadata, more than `updates` itself, and only
  holds older builds of what `updates` already has; it is enabled solely by `fedora-repos-archive` out of the base
  image, which nothing requires and which owns exactly one file. Both are switched off at the top of the target stage,
  **before the first `dnf5` call fetches metadata** — `build.sh` would be too late, it runs after every large
  install. `dnf5 remove` needs no metadata, so the order inside that layer does not matter, and
  `config-manager setopt` writes to `/etc/dnf/repos.override.d/`, not into the `fedora-repos`-owned `.repo` file.
  The trap: `rpmfusion-free` and `rpmfusion-nonfree` show **zero** installed packages at the exact installed version,
  because the current builds come from their `-updates` counterparts. By name it is 11 and 10 packages — the base
  repos are the actual source and must stay.
- **Fedora 45 moved the packaged `.repo` files to `/usr/share/dnf5/repos.d`**, and `/etc/yum.repos.d` is empty in
  the base image. Everything the build adds still lands in `/etc/yum.repos.d` — measured 2026-11-04: both
  `dnf5 copr enable` and `config-manager addrepo --from-repofile` write there, so the `sed` on the CachyOS COPR file
  and the two "is this repo already here" checks in `build.sh` keep working. `config-manager setopt` writes
  `/etc/dnf/repos.override.d/99-config_manager.repo` even for a repo whose file now sits in `/usr`.
  It does break the Anaconda ISO: bootc-image-builder (image-builder 85) runs the image as a container and
  depsolves the installer root with dnf4 against `<rootfs>/etc/yum.repos.d` alone, so with only the build's own
  extra repos in there all 22 installer packages come back "missing" — measured 2026-11-04 by feeding the same
  request to the builder's `osbuild-depsolve-dnf`: the error is identical to run #41850701535, and with
  `fedora.repo` plus `fedora-updates.repo` copied in it resolves 241 packages. Hence
  `### REPO FILES FOR THE ISO BUILD`. image-builder's main branch takes the ISO repos from its own built-in
  definitions, so the copies can go once that lands in the `:latest` builder image.
- **The ISO build depends on the `rpm` inside bootc-image-builder, and `:latest` can break it overnight.** The builder
  of 2026-12-07 shipped `rpm` 4.19.1.1-30.el10, which refused Fedora 45 packages: the first `org.osbuild.rpm` stage
  died with `error reading from file sha256:<checksum>`, where the checksum only names whichever package comes first.
  Measured 2026-12-09 inside that builder: `rpm --root <dir> --nosignature --nodeps --test --install` failed on both
  fc45 packages tried (`less`, `adwaita-mono-fonts`), while `rpm -K` reported their digests OK and an el10 `less`
  installed. -29 (builder of 2026-11-24) and -31 (2026-12-21, measured 2026-12-23) take the same files with exit 0.
  `build-disk.yml` was pinned by digest in between and is back on `:latest`; if it recurs, run that test and pin
  `BIB_IMAGE` to the last good digest from quay.io's tag history.
- **Fedora 45 enforces package signatures (`%_pkgverify_level all`), but `dnf5` still exempts `@commandline`.**
  An unsigned local RPM and a URL RPM whose key is not in the rpmdb both install with exit 0 and only
  `Warning: skipped OpenPGP checks for N packages from repository: @commandline` — measured 2026-11-04 with a
  deliberately `rpmsign --delsign`ed package. That is what keeps the akmod RPMs, the RPM Fusion release packages,
  Discord and the Apple emoji font installable. `rpm -i` on the same file *does* fail, so do not switch to it.
- **The NVIDIA VA-API driver is called `libva-nvidia-driver` in Fedora**, not `nvidia-vaapi-driver` as upstream names
  it, so searching for the upstream name looks like "not packaged". Plain `fedora` repo, no env vars, no extra kargs;
  without it there is no hardware video decoding at all.
- **NVIDIA has no VA-API *encode* at all, so OBS's `*_vaapi` encoders cannot work here.** `vainfo` lists
  `VAEntrypointVLD` and nothing else, and `vp9_vaapi` dies with *No usable encoding entrypoint found for profile
  VAProfileVP9Profile0*; NVENC covers H.264 and HEVC only (AV1 wants Ada, the 3070 is Ampere) and VP9 never.
  VP9 recording is therefore software `libvpx-vp9`, which the OBS Flatpak does carry: measured 2026-11-11 at
  2560x1440p60 it reaches 113 fps at `deadline=realtime cpu-used=8 tile-columns=3 threads=16` and 85 fps at
  `cpu-used=5` on the 5900X, both with `row-mt=1`, which must nevertheless stay off — see below. The WebM
  container takes Opus, not AAC.
  Do not set `row-mt=1`: stopping the recording then kills OBS. Measured 2026-11-11 from two coredumps of
  consecutive sessions, both on a `vpx enc worker` thread at the exact second of `Recording Stop`, both in
  `vp9_row_mt_sync_write` under `enc_row_mt_worker_hook` — it divides by `row_mt_sync->sync_range`, which libvpx only
  ever sets to 1/2/8/16 by frame width, and the worker reads 0 (SIGFPE) or the struct is already unmapped (SIGSEGV):
  a use-after-free, the row-mt workers still encoding a row after OBS has torn the encoder down. The same parameters
  through ffmpeg exit 0, its drain does not hit the race. `row-mt=0` keeps that worker hook out of the codepath and
  costs 145 → 115 fps at 1440p60, still 1,9× realtime.
- **`tuned` overrides `/usr/lib/sysctl.d`, and Plasma's power profile decides which values win.**
  `tuned-main.conf` ships `reapply_sysctl = 1`, and `tuned-ppd` maps the "Performance" power profile to
  `throughput-performance`, whose `vm.swappiness=10` therefore beats `99-swappiness.conf` — measured 2026-11-19, the
  image shipped 26 and the running kernel reported 10, so the swappiness commit had no runtime effect at all. Masking
  `tuned` is not the cure: `tuned-ppd` is what Plasma's profile switcher talks to, and it would lose the switcher. The
  image ships `/usr/lib/tuned/profiles/astroimmutable-performance` instead, which `include=`s
  `throughput-performance` and overrides that one key, with `performance=` in `/etc/tuned/ppd.conf` pointed at it;
  upstream's `virtual-guest` profile overrides the very same key the very same way.
- **In a builder stage, `/opt`, `/root`, `/usr/local`, `/home`, `/srv`, `/mnt` and `/media` are dead symlinks** into the
  empty `/var` — hence `rm /opt && mkdir /opt`. `tar -C /opt` fails with *Cannot open*, `HOME=/root` breaks Zig's cache.
- **Ghostty is built from the tip tarball, not the COPR, and Zig is resolved at build time.** `build.zig.zon` names
  only a `minimum_zig_version` — a floor, not a pin (0.17.1 on 2026-11-19) — so the stage installs the newest *full
  release*, taking both the version and the tarball URL out of Zig's `download/index.json`: `master` is the only
  non-release key there and is skipped, and the file name has already changed once (`zig-linux-x86_64` →
  `zig-x86_64-linux` in 0.14.1), so assembling the URL by hand would break silently. Too old a compiler fails with
  *does not meet the required build version*; `ARG ZIG_VERSION` pins a release again, and a dev version cannot be
  pinned that way by design. Fedora's `zig` is unused: it moves on.
  Tip also grows link dependencies without notice: `unable to find dynamic system library 'egl'` (2026-09-16, three
  failed attempts from an unchanged commit) meant Ghostty had started linking EGL the day before — the cure is the
  matching `-devel` on the builder's install line (`libglvnd-devel` provides `egl.pc`), never a runtime package.
- **Built by rootless `podman build --layers=true`, not `redhat-actions/buildah-build`** — that action forces
  `overlay.mount_program=fuse-overlayfs` once the binary exists (runner image ≥ 20260810): commit 1.7 → 43 min, lint
  9 s → 12 min, plus rpmdb corruption reports (hence the integrity check). Layers were slow *because of* fuse (37 min
  for a `printf`; #473/#475 timed out); on the kernel overlay they cost ~1 min (#484), so they stay on.
- **The runner's podman version is not fixed**, so never assume a flag exists. `podman push --retry/--retry-delay`
  arrived in 5.0; the runner ran podman-static 5.x until early September 2026 and then fell back to Ubuntu 24.04's
  4.9.3, which aborts the push instantly with `unknown flag: --retry` (exit 125) after a 20-minute build — #508 did it
  three times. The push retries in a shell loop instead; `--compression-format`/`--compression-level` are fine on 4.9.3.
  `Build Image` logs `podman version` for the next time.
- **Do not install the same URL RPM twice under the `/var/cache` cache mount.** The target stage already installs the
  RPM Fusion release packages, so `build.sh` guards its own call with `rpm -q`: a second `dnf5 install <same URL>`
  fails deterministically with `not a rpm` on the `@commandline` entry the first call left in the cache, and the
  in-script `_retry` cannot help because every attempt finds it again. Runs #506 and #507 died there after the
  identical URL had installed fine twice earlier in the same run.
- **Chromium never picks Fedora's COLRv1 `Noto-COLRv1.ttf`** — Vesktop and Brave show tofu, Qt/GTK colour emoji;
  `@font-face` on the same file works, fontconfig rules don't. Fix: `twitter-twemoji-fonts` (CBDT) in `build.sh`.
- **Brave reads only fontconfig cache format 11** (its own bundled fontconfig; Fedora's 2.17 wrote cache-9 only), so it
  builds its own cache under `~/.cache/fontconfig` — which goes stale unnoticed, because `FcCacheTimeValid()` accepts
  *any* cache once the font directory's mtime is 0, and on ostree everything under `/usr` is mtime 0. Seen 2026-09-06:
  Brave resolved no family by name at all, `brave://settings/fonts` showed disabled pickers reading "Custom".
  `### FONTCONFIG-CACHE` therefore rebuilds the caches every build and then insists on a cache-11. Fedora 45's
  fontconfig 2.18 writes formats 9 through 12 for both `le64` and `le32d4` in one `fc-cache` run (measured 2026-11-04),
  so the headless Brave run that used to supply cache-11 is gone; should a later fontconfig drop the format, the step
  fails instead of shipping an image whose fonts break silently.
  With mtime 0 the image's cache beats the user's. Apps carrying yet another
  fontconfig (Vesktop, Steam's runtime — seen writing cache-8) can't use it, so the same stage rewrites the xdg
  `<cachedir>` in `/etc/fonts/fonts.conf` to `fontconfig-<hash of the font packages>`: change the image's fonts and
  their private cache directory changes with them. Cure on an affected machine: `rm -rf ~/.cache/fontconfig`.
- **`runtime_blocked_hosts` in `ExtensionSettings` removes host *privileges*, not network access.** An extension
  origin still fetches any host that answers with CORS headers, so `["*://*"]` plus the one allowed site does not cut
  RYD or BetterTTV off from their APIs (measured 2026-09-19 via CDP in a headless Brave). It does stop content-script
  injection elsewhere — which only ever mattered for AdGuard Extra, the other two restrict themselves in their
  manifests. BetterTTV injects into the MAIN world, so an isolated-world listing does not show it; check
  `typeof BetterTTV` instead.
- **PipeWire's buffer size is set by `max-quantum`, not `quantum`, and `pipewire-pulse` needs its own copy.**
  `default.clock.quantum` only applies when no client asks for a buffer; every real client asks for more
  (measured 2026-09-30: `pw-play` 4800, `paplay` 8192 frames) and is then capped by
  `default.clock.max-quantum`, which is what actually sets the latency. `pipewire-pulse` is a separate
  daemon with its own context, so a drop-in under `pipewire.conf.d` leaves *its* `default.clock.*` at the
  stock values — the same block has to go into `pipewire-pulse.conf.d`. `clock.power-of-two-quantum`
  defaults to true and rounds the rate-scaled quantum *down* to a power of two, so with
  `allowed-rates = [ 44100 48000 ]` a 512-frame ceiling collapses to 256 (5,8 ms) at 44,1 kHz instead of
  470; `false` keeps the buffer time constant at ~10,7 ms on both rates. Rates switch only while the
  devices are idle, which `session.suspend-timeout-seconds = 0` still permits (the node goes `IDLE`, not
  `SUSPENDED`). Raising the rate to 44,1 kHz would not remove resampling: YouTube ships Opus, which decodes
  at 48 kHz by spec, so it only moves the conversion from Spotify to YouTube. Bit depth needs no
  configuration at all — the graph is `float32` and the sink negotiates the best format the device offers
  (M-Track `S24LE`, HDMI/S-PDIF `S32LE`).
- **EasyEffects 8 stores its config as KConfig INI, and its tray switch lives in `[Window]`.** The GTK/JSON
  presets of 7.x are gone; v8 writes `~/.config/easyeffects/db/easyeffectsrc` plus one file per plugin
  (`equalizerrc`), so an APO parametric-EQ file is imported once in the GUI and the resulting `db/` directory
  is what the image ships. Every key of the `DbMain` class — `showTrayIcon`, `enableServiceMode`,
  `autostartOnLogin`, `width`, `height` — goes into the `[Window]` group, not `[Main]`: measured 2026-09-30
  against `org.kde.StatusNotifierWatcher`'s `RegisteredStatusNotifierItems`, where `[Main]` left the item
  registered and `[Window]` removed it while the process kept running. The plugin chain only becomes active
  through `[StreamOutputs] plugins=equalizer#0`. Fedora's RPM ships no systemd unit, so `build.sh` writes its
  own user unit with `--hide-window`, ordered `After=graphical-session.target` and symlinked into
  `/etc/systemd/user/graphical-session.target.wants` — Plasma 6 runs under systemd here, and the Qt app needs
  Wayland even when it starts hidden, so `default.target` would be too early. Do not run the Flatpak alongside
  it — both would process the same sink and apply the EQ twice.
- **Brave's anti-fingerprinting font list filters only what a page asks for, not the default font prefs.** On Fedora
  (`kFedora32Prefix` is just `"Fedora"`, so 44 matches too) it uses the compiled-in Fedora 32 list, which has
  `liberation *` but of the Notos only CJK/script variants: a site requesting `font-family: "Noto Serif"` gets the
  fallback, while `webkit.webprefs.fonts.*` set to Noto is honoured — measured over http with shields up. A default
  font that "doesn't apply" is a fontconfig-cache problem, not shields.

## Local iteration

`just build` (podman → `localhost/astroimmutable:latest`), `just build-qcow2` (via bootc-image-builder, needs rootful
podman), `just run-vm-qcow2`, `just lint` (shellcheck), `just format` (shfmt). A full build compiles the NVIDIA module
and is slow. `lint`/`format` only match `*.sh`.
