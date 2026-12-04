# What Wayfarer does

Wayfarer keeps your computers on one environment, a Nexus. You change a machine the ordinary
way (dnf, Flatpak, System Settings, `systemctl`, your own scripts); `wayfarer diff` shows what
changed; `wayfarer adopt` keeps what you want; the Nexus builds a release from it, and every
machine receives it.

This page lists every capability shown so far and the test behind it. All evidence comes from
QEMU/KVM VMs on Fedora 45 (bootc 1.17.1, ostree 2026.4 with composefs, Plasma 6.8.4, Btrfs
unless noted). The VMs have no GPU, so hardware claims stop at "installed, built, signed and
configured correctly", not "the driver drives a display".

Status key: **✓** demonstrated · **◐** partly demonstrated (see notes) · **✗** not yet

## At a glance

### What can be adopted

| What you change | How you change it | Declared in the Nexus as | Reaches other machines | Held back |
|---|---|---|---|---|
| Packages, removals | `dnf install/remove`, Discover | `system/<layer>/packages.toml` per package | in the release image | dependencies; kmods akmods builds (CI builds them) |
| Repositories | `dnf copr enable`, `.repo` files, release RPMs from URLs | repo files next to the packages they serve; URLs with `{fedora}` | in the release image | repos owned by a package |
| Kernel arguments | `grubby` | `system/<layer>/kargs.toml` | in the release image (`kargs.d`) | arguments a package scriptlet set (they come back with the package) |
| Services and `/etc` drop-ins | `systemctl enable/disable/mask`, files in `sysctl.d`, `modprobe.d`, udev, `tmpfiles.d`, `profile.d`, `limits.d`, daemon `.conf.d` | `system/<layer>/etc/`, `etc-removed.toml` | in the release image; ostree keeps a machine's own edit | package files, identity, secrets, generated state; other `/etc` edits are listed as not adoptable |
| System Flatpak apps and remotes | `flatpak install`, Discover, `flatpak remote-add` | `system/<layer>/flatpaks.toml`, `.flatpakrepo` files | installed at boot by `wayfarer-flatpak.service` | runtimes (dependencies) |
| KDE settings | System Settings and KDE's own tools | `users/<user>/<layer>/home/...` sparse KConfig fragments | written at login, before Plasma starts | keys outside the catalog; Plasma's own first-start writes |
| Commands in `~/.local/bin` | your scripts, downloaded programs, links | `users/<user>/<layer>/local-bin.toml` + contents | written at login | programs and secret-looking scripts unless named; tool-managed links |
| uv tools | `uv tool install` | `users/<user>/<layer>/uv-tools.toml` (the request, PEP 508) | installed after login by `wayfarer-tools.service` | tools from local or editable paths |

Scopes: **all** machines, a **hardware** profile (created automatically from a device, e.g. NVIDIA),
or one **host** (user settings, e.g. display scaling). `wayfarer adopt --all` uses the suggested scope.

### Capabilities by area

**Install and platform**

| # | Capability | Status | Evidence |
|---|---|---|---|
| C1 | Whole build, install and VM loop runs without root | ✓ | [T1](#t1-build-install-boot) |
| C2 | Btrfs install with `/var/home` as its own subvolume and Snapper home snapshots by default | ✓ | [T2](#t2-home-snapshots) |
| C6 | The system is always mutable: ordinary dnf works with no unlock step | ✓ | [T5](#t5-dnf-compatibility) |
| C11 | Standard dnf workflows behave as on Fedora (COPR, third-party repos, `/opt`, groups, history undo, …) | ✓ | [T5](#t5-dnf-compatibility) |
| C30 | The image ships unjoined; a machine joins a Nexus by its address from the first-run wizard, the installer, a credential or `wayfarer join`, and takes its release | ✓ | [T18](#t18-joining-a-nexus) |
| C32 | No server: the first machine hosts the Nexus (repo, registry, builder) and builds releases from its own image; others join by its address; an adoption on any machine is built there and reaches all | ✓ | [T19](#t19-a-machine-hosts-the-nexus) |
| C31 | Installer ISO built rootless (bootc-image-builder inside a bcvk VM); graphical install, first-run wizard with the Nexus page, then the release | ✓ by hand (VM) | [T18](#t18-joining-a-nexus) |

**Releases and updates**

| # | Capability | Status | Evidence |
|---|---|---|---|
| C3 | Hosts follow a release channel; upgrades fetch only changed layers; local state survives | ✓ | [T3](#t3-upgrade-and-rollback) |
| C4 | Manual rollback to the previous release | ✓ | [T3](#t3-upgrade-and-rollback) |
| C14 | Hardware variants built in CI as thin layers on the base | ✓ | [T7](#t7-automatic-variant-selection) |
| C15 | Hosts pick the right variant themselves and follow hardware changes | ✓ | [T7](#t7-automatic-variant-selection) |
| C16 | Updates never force a reboot and never silently drop an open experiment | ✓ | [T7](#t7-automatic-variant-selection), [T17](#t17-open-experiments-and-new-releases) |
| C29 | An open experiment no longer holds a machine back: each new release is taken with the experiment rebuilt on top, still open to adopt or discard | ✓ | [T17](#t17-open-experiments-and-new-releases) |

**Experiments (local changes before adopting)**

| # | Capability | Status | Evidence |
|---|---|---|---|
| C7 | Experiments survive reboots, keep the RPM database coherent, and discard cleanly | ✓ | [T4](#t4-experiments-and-checkpoints) |
| C8 | Exact capture of what an experiment changed | ✓ | [T4](#t4-experiments-and-checkpoints) |
| C9 | Boot-chain changes (kernel, initramfs, kernel arguments) take effect through automatic checkpoints | ✓ | [T4](#t4-experiments-and-checkpoints), [T5](#t5-dnf-compatibility) |
| C10 | A pristine known-good boot entry always exists | ✓ | [T4](#t4-experiments-and-checkpoints) |
| C20 | Experiments never lose data: changes after a checkpoint, interrupted builds and reboots mid-build | ✓ | [T9](#t9-experiment-safety), [T17](#t17-open-experiments-and-new-releases) |
| C21 | Discard drops exactly the unadopted changes, like `dnf remove`, and keeps unrelated `/etc` state | ✓ | [T9](#t9-experiment-safety) |

**The adoption loop**

| # | Capability | Status | Evidence |
|---|---|---|---|
| C17 | Adopt a change on one host; CI rebuilds; other hosts receive it | ✓ | [T8](#t8-adoption-loop) |
| C18 | Adopting a hardware-specific change creates the hardware variant automatically | ✓ | [T8](#t8-adoption-loop) |
| C19 | Hosts report hardware; CI builds a variant only if some host needs it | ✓ | [T8](#t8-adoption-loop) |
| C13 | Package scriptlets that edit kernel arguments (grubby) work, and their arguments are not offered as the user's | ✓ | [T6](#t6-nvidia-cuda-codecs), [T8](#t8-adoption-loop) |
| C28 | Services and `/etc` drop-ins on a short list are adopted and built into the image; other hosts get them unless they changed the path themselves; package files, identity and secrets never offered; discard without reboot | ✓ | [T16](#t16-etc-and-services) |
| C25 | Flatpak apps and remotes are adopted like packages; hosts install and remove them at boot; discard needs no reboot | ✓ | [T13](#t13-flatpak) |
| C23 | KDE settings changed with KDE's tools are adopted key by key; universal settings reach every host, display scaling stays per host | ✓ | [T12](#t12-kde-settings) |
| C24 | Adopted settings apply at login before Plasma starts, without overwriting the user's own unadopted edits | ✓ (local-edit case in unit tests) | [T12](#t12-kde-settings) |
| C26 | A user's own commands in `~/.local/bin` follow them: scripts and links by `--all`, programs by name, secrets and tool-managed links never | ✓ | [T14](#t14-local-bin) |
| C27 | A user's uv tools follow them: the request (version specifier, `--with`) is adopted, installed after login; uv itself as an adopted package | ✓ | [T15](#t15-uv-tools) |

**Hardware, Secure Boot and recovery**

| # | Capability | Status | Evidence |
|---|---|---|---|
| C12 | NVIDIA (akmods) + CUDA + RPM Fusion codecs install the Fedora way | ✓ (in VMs; driver on real hardware pending) | [T6](#t6-nvidia-cuda-codecs) |
| C22 | CI-built kernel modules are signed with the Nexus key and load under Secure Boot | ✓ | [T10](#t10-secure-boot) |
| C5 | Rollback after a failed boot: a release or experiment that panics or fails its health check | ✓ (ext4 `/boot`) | [T11](#t11-boot-recovery) |

## Tests

### T1. Build, install, boot

- **Proves:** C1.
- **How:** podman builds the image rootless, `bcvk to-disk` installs it inside a throwaway VM, and QEMU boots it with OVMF. Root SSH access comes from a systemd credential passed over SMBIOS, so images carry no test user.
- **Result:** boots to SDDM in about 10 s; `bootc status` reports an ostree/composefs deployment.

### T2. Home snapshots

- **Proves:** C2.
- **How:** fresh install, then check `stat /var/home` (inode 256), `snapper -c home list`, and that a snapshot contains a file written by a new user.
- **Result:** ✓. bootc creates no subvolumes, and tmpfiles `v` silently falls back to a plain directory, so an early-boot unit creates the subvolume and labels it `home_root_t`.

### T3. Upgrade and rollback

- **Proves:** C3, C4.
- **How:** two VMs follow `wayfarer/minimal-kde:stable`; gen2 is published ; `bootc upgrade` on both, then `bootc rollback` on one.
- **Result:** only the 2 changed layers (31 MB) are fetched; `/etc`, users and `/var/home` survive; rollback reverts `/usr` and keeps home data. An `/etc` edit made after the upgrade is gone after rollback (`/etc` belongs to each deployment).

### T4. Experiments and checkpoints

- **Proves:** C7, C8, C9, C10.
- **Result:**
  - packages, removals, service changes and `/etc` drop-ins persist across reboots in the hotfix overlay; `rpm --verifydb` and `rpm -Va` are clean;
  - discard (`bootc rollback` to the pinned clone) restores the image and keeps home data;
  - a checkpoint turns the overlay's exact files (whiteouts included) into a real local deployment with no package re-resolution;
  - verified with a kernel argument, initramfs contents and a kernel downgrade (7.3.6 → 7.3.4), all effective after reboot;
  - capture: dnf5 history (with reasons), the package diff against the image's rpmdb, the overlay contents, and `ostree admin config-diff`.

### T5. dnf compatibility

- **Proves:** C6, C9, C11.
- **Result:** see the [latest run](#latest-results). Covers install, remove, reinstall, groups, swap, downgrade, history undo, autoremove, scriptlets with `/var` data, services, local RPMs, `rpm -i`/`-e`, COPR, the Chrome repo installing into `/opt`, hand-written `.repo` files, RPM Fusion, kernel-devel, a second kernel, writes to `/opt` and `/usr/local`, and no new `rpm -Va` damage.
- A second installed kernel boots after the automatic checkpoint, with every other change kept.

### T6. NVIDIA, CUDA, codecs

- **Proves:** C12 (in VMs), C13.
- **Result:** RPM Fusion, `ffmpeg-free` → `ffmpeg` (x264/x265), `akmod-nvidia` + `xorg-x11-drv-nvidia-cuda`, the kmod **builds by itself** through the normal akmods path, and after reboot the nouveau blacklist is on the kernel command line and the kmod is present for the booted kernel.
- **Still open:** the driver actually loading, Wayland/KWin on NVIDIA need real hardware.

### T7. Automatic variant selection

- **Proves:** C14, C15, C16.
- **Result:**
  - VM A (no NVIDIA) stays on base;
  - VM B (fake RTX 4090) moves to the NVIDIA variant (kmod compiled in CI, nouveau blacklist on the command line);
  - with the device removed, B moves back to base and the NVIDIA stack is gone;
  - nobody chooses an image;
  - the agent stages but never reboots, and defers if an experiment is open.
- **Caveat:** QEMU cannot fake PCI IDs, so B's device ID comes from a test-only credential; everything downstream of the match is real.

### T8. Adoption loop

- **Proves:** C17, C18, C19.
- **Story:**
  1. A and B install from a release built from the empty Nexus and report their hardware.
  2. Ordinary use: on A, `dnf install fish`, `dnf copr enable atim/starship`, `dnf install starship`; on B, the RPM Fusion NVIDIA howto (release RPMs from URLs, then `akmod-nvidia xorg-x11-drv-nvidia-cuda`).
  3. `wayfarer diff` groups changes by dnf transaction and leaves out dependencies. The COPR repo file is attached to the package it served. RPM Fusion URLs are kept with `{fedora}` in place of the release.
  4. Scope suggestion: everything on A is "all". On B the RPM Fusion repos are "all", and the NVIDIA transaction is "hardware" because `xorg-x11-drv-nvidia`'s AppStream modaliases match B's GPU.
  5. `wayfarer adopt --all` on both: two commits on the Nexus `main`. B's adoption created `system/hardware/nvidia/` with the match rule `pci:v000010DEd*sv*sd*bc03sc*i*`. No variant was defined by hand.
  6. CI built release 2 from declaration commit `c46d179`: base for all, and nvidia because `wf-b` reported matching hardware.
  7. Delivery: each agent found its experiment fully adopted in the release, switched and rebooted.
- **Result:**
  - A is on base with fish and starship (its own) plus the RPM Fusion repos (adopted on B for every machine), and no NVIDIA;
  - B is on nvidia with fish and starship (adopted on A), the kmod built by CI for the image kernel, and the nouveau blacklist on the command line;
  - both report "nothing to adopt" and "up to date", with empty writable layers.

### T9. Experiment safety

- **Proves:** C20, C21.
- **Result:**
  - a kernel argument checkpointed, then `dnf install cowsay`: the checkpoint is rebuilt right after the transaction (dnf5 actions plugin) and both survive the reboot;
  - a second argument with the refresh disabled and another package: at shutdown the guard finds the staged checkpoint stale and locks its finalization (`ostree admin lock-finalization`); the host reboots into the same deployment with everything intact, the checkpoint is rebuilt automatically, and the next reboot applies it;
  - `wayfarer diff` shows the manual kernel argument as an adoptable change; the update agent defers instead of switching away;
  - discard after using nginx (enabled, config edited, logs written) leaves exactly what `dnf remove nginx` leaves on the same system (edited config as `.rpmsave`, runtime data directories, the system user); an unrelated `/etc` file made during the experiment survives; home untouched; afterwards nothing to adopt.

### T10. Secure Boot

- **Proves:** C22.
- **How:** CI holds a Nexus module-signing key; the akmods build gets it as a podman build secret, installed, used and deleted within one step, so it never lands in a layer. The public certificate ships at `/usr/share/wayfarer/nexus-modsign.der`. VM c has it pre-enrolled as a MOK (`virt-fw-vars --add-mok`, standing in for the one-time `mokutil --import` an installer would do); VM d does not.
- **Result:** 8/8.
  - c: Secure Boot on, kernel lockdown `integrity`, Nexus key in the kernel's keyring, `nvidia.ko` accepted (stops at `NVRM: No NVIDIA GPU found`, as expected without a GPU);
  - d: `Loading of module with unavailable key is rejected`.

### T11. Boot recovery

- **Proves:** C5.
- **How:** greenboot health checks (`required.d/10_wayfarer_desktop.sh`: display manager up, no failed Wayfarer or core units) plus GRUB boot counting. CI's test-only `--fault health|panic` produces a release that fails its health check or cannot start init.
- **Result** (17/17):
  - health: R2 boots, fails its check, greenboot reboots it until the counter runs out, GRUB falls back to R1, greenboot makes that permanent; the agent records R2 as failed and does not stage it again;
  - panic: R3 never reaches userspace; after 3 attempts GRUB boots R1 by itself; same agent behaviour;
  - experiment: `cowsay` plus `init=/bin/false panic=5` checkpointed; the checkpoint panics 4 times, GRUB falls back to the previous deployment with `cowsay` intact, and `wayfarer diff` offers the bad argument for discard.

### T12. KDE settings

- **Proves:** C23, C24.
- **Story:** VM a is the laptop, b the desktop, user alex on both (created by the test, logged in automatically; the test marks Fedora's first-run wizard done as completing it would).
  1. Laptop, with KDE's tools: `plasma-apply-lookandfeel` Breeze Dark, Maximize Window on Meta+M through KGlobalAccel (as System Settings does), `kscreen-doctor` scale 1.5, a Konsole profile at 12 pt (`kwriteconfig6`).
  2. `wayfarer diff` (as alex, no root): four candidates, one per intent (appearance 52 keys, shortcuts, display, Konsole); display suggested for this host, the rest everywhere. `wayfarer adopt --all`.
  3. CI validates and ships the declarations; both hosts update, reboot, log in. The login agent runs before KWin: the desktop writes 56 keys, the laptop none (it already has them).
  4. Checked in the running sessions: theme, KWin's live shortcut and scale, Konsole font. Desktop at scale 1, laptop at 1.5; nothing to adopt on either.
  5. Desktop switches back to Breeze (light), adopts; after the next release the laptop is on Breeze, still at 1.5.

### T13. Flatpak

- **Proves:** C25.
- **Story:**
  1. Both hosts on a release whose image ships Flathub and not Fedora's Flatpak remote. The hosts were installed from an older image that added Fedora's remote; at the first boot of the new release the agent removes it (nothing was installed from it), so they match a fresh install.
  2. Laptop: `flatpak install flathub org.kde.kcalc`, `flatpak remote-add flathub-beta …`. `sudo wayfarer diff` offers the app and the remote, not the runtimes; `wayfarer adopt --all`.
  3. CI checks the app exists on Flathub (from inside the base image; a missing app fails the build, channel unchanged) and ships the declarations. Both hosts update and reboot; the boot agent on the desktop adds flathub-beta (from the generated `.flatpakrepo`, signed metadata verified) and installs KCalc.
  4. Desktop: `flatpak uninstall org.kde.kcalc`, adopted; after the next release the laptop's agent uninstalls it.
  5. Laptop installs KClock and discards it: uninstalled at once, no reboot, nothing staged.

### T14. ~/.local/bin

- **Proves:** C26.
- **Story:**
  1. Alex logs in on both hosts. In the first minute `wayfarer diff` says the session is still settling and offers no settings; after settle, nothing to adopt.
  2. Laptop: a script `greet`, a link `hi -> greet`, a program `stamp` (a copy of `/usr/bin/true`), a uv-managed link `ruff`, and a script with an API key. `diff` offers greet, hi and stamp, says stamp needs adopting by name, flags the key script (line 2), lists ruff as left to uv. `adopt --all` takes greet and hi; `adopt bin:stamp` takes the program.
  3. CI checks every file against its sha256; both hosts update; at login the desktop gets all three, runnable, link intact, program byte-identical. The key never reached the Nexus history.
  4. Desktop edits greet and deletes hi, adopts; the laptop meanwhile edits stamp. After the next release the laptop has the new greet, no hi, and its own stamp, which `diff` offers.

### T15. uv tools

- **Proves:** C27.
- **Story:**
  1. Neither host has uv. On the laptop root runs `dnf install uv` and adopts it as a package; alex runs `uv tool install ruff==0.14.0` and `uv tool install httpie --with requests`. `wayfarer diff` offers both tools with their requests; their links in `~/.local/bin` are listed as uv's, not offered.
  2. Both hosts update: uv comes with the image. After login the desktop's tools agent installs both: ruff 0.14.0 as pinned, http runs, requests is in httpie's environment. Nothing to adopt anywhere.
  3. The desktop uninstalls httpie and adopts; after the next release the laptop's agent uninstalls it and keeps ruff.

### T16. /etc and services

- **Proves:** C28.
- **Story:**
  1. A fresh host has about forty `/etc` differences from its image (accounts, host keys, tuned, SELinux); none is offered.
  2. Laptop: a custom service enabled with `systemctl enable`, a sysctl drop-in, `systemctl disable atd`, `systemctl mask mcelog`, and an edit to `/etc/chrony.conf`. `diff` offers exactly the four, grouped per unit, and lists chrony.conf as not adoptable. The desktop meanwhile writes its own value for the same sysctl.
  3. After the release the desktop runs the service at boot, has atd disabled and mcelog masked, and its chrony.conf is untouched. It keeps its own sysctl value (42, not 13), which `diff` offers. The laptop's adoptions are not offered twice and are cleared once the image carries them.
  4. The laptop enables a timer and adds a drop-in, then discards: reverted at once, the adopted service untouched, no reboot, nothing staged.

### T17. Open experiments and new releases

- **Proves:** C29, and C16/C20 for the rebase path.
- **Story** (VM a only):
  1. On release R1: `dnf install htop`, `dnf remove mcelog`, a file in `/usr/share`, a kernel argument with `grubby`. Nothing adopted.
  2. R2 adds cowsay (standing in for another host's adoption). Instead of deferring, the update agent rebuilds the experiment on R2 (packages replayed with dnf, the file and argument copied) and stages it. After the reboot: cowsay from R2 and the whole experiment, still offered by `wayfarer diff`; the agent reports "up to date with your open experiment on top".
  3. R3: rebased and staged, then `dnf install sl` before rebooting. The shutdown guard keeps the stale build from activating: after the reboot sl is there. The next run carries everything, sl included, onto R3.
  4. The packages and the argument are adopted (the file is not adoptable); R4 declares them, so only the file is carried onto R4.
  5. `wayfarer discard`: back to the registry release R4, the file gone, the adopted packages kept.

### T18. Joining a Nexus

- **Proves:** C30; C31 by hand.
- **Story** (VM c, booted without the join credential):
  1. Unjoined: no Nexus configured; the update agent and `wayfarer adopt` say how to join; the wizard's Nexus page is installed.
  2. As the wizard's user (`plasma-setup`), exactly as the page does: a wrong address is answered with the reason; the Nexus's address joins. Polkit lets that user start `wayfarer-join.service` and nothing else.
  3. The agent stages the Nexus's release; after the reboot the machine runs it with the Nexus's declared packages.
  4. `wayfarer join` again changes nothing.

### T19. A machine hosts the Nexus

- **Proves:** C32.
- **Story** (VMs c and d, unjoined; the development host's git daemon, registry and CI take no part; QEMU only forwards ports between the VMs):
  1. c: `wayfarer nexus create`. Repo, registry and builder on c; the first release built from c's own image (about 5 min); c joins its own Nexus and boots the release from its own registry; nothing of hosting's is offered by `wayfarer diff`.
  2. d joins `git://10.0.2.103/nexus.git` and boots the release from c.
  3. d installs and adopts figlet; the push builds a release on c by itself (under 2 min); both machines get figlet.

### T20. The screencast (end to end from the ISO)

- **Proves:** C30–C32 together, from the installer ISO, unattended; plus adoption both ways between two members.
- **Story:** both install from the ISO at once; the laptop's wizard starts a Nexus; Johnny uses the laptop (dark theme, fastfetch with dnf, KCalc from Flathub, uv and a uv tool) and adopts; the desktop's wizard joins by the laptop's address and boots its release with all of it; the laptop adopts sl and the desktop updates; the desktop adopts figlet and the laptop updates; both side by side.

## Latest results

| Test | Last run | Result |
|---|---|---|
| T5 dnf-compat | 2026-12-03 | **26/26 pass** |
| T6 nvidia-codecs | 2026-12-03 | **14/14** |
| T7 variant-selection | 2026-12-03 | all pass |
| T8 adoption-demo | 2026-12-03 | all pass |
| T9 experiment-safety | 2026-12-03 | 15/15 |
| T10 secure-boot | 2026-12-03 | **8/8** |
| T11 boot-recovery | 2026-12-03 | **17/17** |
| T12 kde-settings | 2026-12-03 | **33/33** |
| T13 flatpak | 2026-12-03 | **31/31** |
| T14 local-bin | 2026-12-03 | **29/29** |
| T15 uv-tools | 2026-12-03 | **28/28** |
| T16 etc-services | 2026-12-03 | **29/29** |
| T17 rebase | 2026-12-03 | **32/32** |
| T19 nexus-host | 2026-12-04 | **22/22** |
| T20 screencast | 2026-12-04 | **complete** |
| T18 join | 2026-12-03 | **22/22** |

T1–T4 ran on an earlier base image; every later test exercises the same mechanisms again.

## Not demonstrated yet

- **Installing and joining:** the ISO install as an automated test; joining from the installer's boot option (`wayfarer.join=`); full peer-to-peer (any member builds, signed releases, pairing).
- **Real hardware:** an NVIDIA GPU driving a display, Wayland/KWin on NVIDIA, MOK enrollment through the real MokManager screen, laptops (suspend, docking, hotplug).
- **Adoption gaps:** edits to a package's own `/etc` files (drop-ins only); Flatpak user installations and permission overrides; Homebrew and Cargo; `~/bin`, `/usr/local/bin`, `/opt`; live apply of settings into a running session; per-key merge conflicts between machines.
- **Release hardening:** signed releases and Nexus authentication; a failed CI build leaving the channel untouched (relied on, not tested on its own); hosts offline for several releases; checkpoint lifecycle (old clones, images); kernel experiments carried onto new releases.
- **Recovery:** boot counting with a Btrfs `/boot` (GRUB cannot use its environment there).
