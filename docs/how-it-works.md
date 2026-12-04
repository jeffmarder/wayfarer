# How Wayfarer works

Wayfarer keeps your computing environment separate from the computers that run it. You
shape the environment by using any of your computers and adopting the changes you want to
keep. This page follows one change from the machine where you made it to a release, and from
there onto every machine in its right form for that hardware. What has been demonstrated, and
by which test, is in [What Wayfarer does](capabilities.md).

## The environment comes first

A **Nexus** is your configured computing environment. It's what your machines run, not the
machines themselves. Its declarations describe the shared system software, services,
applications, and the settings and tools Wayfarer knows how to carry. Each computer runs that
environment on its own hardware, and also has its own local state and any experiments you
haven't adopted.

In principle the Nexus doesn't depend on any one computer. In the current prototype it still
does: the first computer hosts the repository, the registry and the builder. Moving that role
around, and surviving the loss of the first computer, are on the [roadmap](roadmap.md).

You don't keep a list of hosts or write hardware configuration. Machines report their devices,
and Wayfarer creates hardware profiles when you adopt something that needs one. Settings that
really belong to one machine, like display scaling, can still be kept per machine. Your
documents and other personal files are not part of the Nexus.

## The parts

```mermaid
flowchart LR
    subgraph laptop["laptop (hosts the Nexus)"]
        L[Fedora KDE image<br/>+ your local changes]
        R[(Nexus repo<br/>Git)]
        B[builder]
        G[(registry)]
        R -- push --> B -- images --> G
    end
    subgraph desktop
        D[Fedora KDE image<br/>+ your local changes]
    end
    L -- wayfarer adopt --> R
    D -- wayfarer adopt --> R
    G -- update --> L
    G -- update --> D
```

Each machine runs Fedora KDE as a bootc image. The operating system is a container image that
gets installed and updated as a whole, and the previous version stays available as a boot
entry. Wayfarer adds the `wayfarer` command and a few background services to Fedora's image
and leaves the rest of Fedora alone.

The Nexus itself is a Git repository of declarations. A builder turns those declarations into
releases and pushes them to a container registry. Today all three live on one machine, which
gets its releases from the registry like every other member.

On top of its image, every machine can be changed the normal way, and Wayfarer keeps track of
what you changed until you adopt it or throw it away.

A handful of small services apply what a release declares. Flatpak apps are installed at
boot, KDE settings and `~/.local/bin` are written at login before Plasma starts, and uv tools
are installed after login. An update agent checks for new releases.

## 1. Install, then start or join a Nexus

You install from the Wayfarer ISO with Fedora's usual installer. The installed system doesn't
belong to any Nexus yet; it's plain Fedora KDE with Wayfarer included.

On first boot, Plasma's setup wizard has a Nexus page with two options.

**Start a new Nexus on this computer** is for your first Wayfarer machine. It creates the
repository, starts a Git server and a registry, copies its own system image to use as the base
for future builds, builds the first release and joins its own Nexus. That takes a few minutes
in the background, and you can finish the wizard and start using the machine in the meantime.

**Join a Nexus** asks for the address of the computer that hosts it, for example
`git://192.168.1.20/nexus.git`. The machine clones the repository, finds the release meant for
its hardware and stages it, and it boots into your environment on the next restart.

Hosting shouldn't look like something you changed on the hosting machine, so it's set up to
stay out of the way. Its services are already in the image and only start once the repository
exists, and its firewall ports are opened at each boot instead of being saved in the
configuration. `wayfarer diff` on that machine never offers "started hosting a Nexus" as a
change to adopt.

You can also join from the command line with `wayfarer join <address>`, from a boot option in
the installer, or with a systemd credential, which is what the test VMs use.

## 2. Use the computer like you normally would

A bootc system normally has a read-only `/usr`. Wayfarer makes it writable in the way Fedora
users expect.

Once a new system image has passed the health checks on its first boot, Wayfarer unlocks it:
a persistent writable layer goes on top of `/usr`, and the untouched image stays as a fallback
boot entry. After that, `dnf install`, `dnf remove`, COPR, RPM Fusion, `systemctl enable` and
drop-ins in `/etc` all work, and keep working after a reboot.

A few changes can't take effect from that writable layer, because the bootloader reads the
kernel and initramfs from `/boot`: a new kernel, a rebuilt initramfs, a kernel argument. After
each dnf transaction that touches one of those, Wayfarer builds a **checkpoint**, a local
bootable image made of the release plus exactly your changes, and stages it for the next
restart.

Flatpak apps, KDE settings, `~/.local/bin` and uv tools live outside `/usr` and change as they
always do.

Whatever you've changed and haven't adopted is your **experiment**. You don't start one; it's
just the difference between this machine and its release.

## 3. See what changed: `wayfarer diff`

`wayfarer diff` compares the machine with what its release declares, and lists the changes
that matter, grouped the way you made them:

```text
$ sudo wayfarer diff
tx3        +fastfetch
           suggested scope: all  (ordinary software: everywhere)

Changed in /etc, not adoptable yet (kept on this host): 1
  A /etc/sysconfig/anaconda
```

Without `sudo` it shows your own side: KDE settings, `~/.local/bin` and uv tools.

Each kind of change is read by a provider:

| Provider | Picks up | Leaves out |
|---|---|---|
| Packages | what you installed or removed with dnf, per transaction; repositories you added; package URLs (RPM Fusion's release RPMs) | dependencies; repositories a package owns |
| Kernel arguments | arguments you set with `grubby` | arguments set by a package's install script (they come back with the package) |
| Services and `/etc` | `systemctl enable/disable/mask`; drop-ins in `sysctl.d`, `modprobe.d`, udev rules and similar directories | files owned by packages, machine identity, secrets, generated state |
| Flatpak | system apps and remotes | runtimes, which are dependencies |
| KDE settings | individual keys from a curated list of KDE's configuration files | what Plasma writes on its own |
| `~/.local/bin` | your scripts and links; programs only when you name them | links other tools manage; anything that looks like it holds a secret |
| uv tools | what you asked for (`uv tool install 'ruff>=0.5' --with …`) | the installed files |

Each change comes with a suggested scope. Most changes go to all machines. A change that's
about a device, like the NVIDIA driver, goes to a hardware profile, which Wayfarer creates the
first time from the device it matched. A few settings belong to one machine only, such as
display scaling.

### Example: the NVIDIA driver

Installing the NVIDIA driver from RPM Fusion is ordinary Fedora use. Wayfarer recognizes it
from the device information the driver package publishes (its AppStream modaliases), suggests
a hardware scope, and creates the profile when you adopt. The RPM Fusion repositories are
offered for all machines, while the driver itself stays with the matching hardware. The
driver's dependencies, the kernel module built from it, and the kernel arguments its install
script sets aren't offered as separate changes.

The builder then makes a base image plus a thin NVIDIA variant, as soon as some machine in the
Nexus reports matching hardware, and it builds and signs the kernel module itself. Each
machine picks its own variant, and a machine whose NVIDIA card is removed goes back to the base
image at its next update. You never maintain separate declarations for the laptop and the
desktop; both releases come from the same Nexus.

This works end to end in VMs that simulate the NVIDIA card's device ID. Running a real display
on an NVIDIA card still needs testing on hardware.

## 4. Keep it: `wayfarer adopt`

`wayfarer adopt <id>`, or `--all` to take every suggestion, writes the change into the Nexus
repository as a declaration and pushes it. You adopt your own settings and tools without root;
system changes need `sudo`. Each adoption is one Git commit, so the history of your environment
is a log you can read, and anything can be reverted with Git.

The declarations are plain files, keyed so that changes adopted on different machines merge
cleanly. Wayfarer writes them; you don't have to. If two machines adopt different values for
the same key, Wayfarer doesn't resolve that yet.

```text
nexus.toml                                  the Nexus: id, base image, how to join
system/universal/packages.toml              [packages.fastfetch] state = "present"
system/universal/flatpaks.toml              [apps."org.kde.kcalc"] remote = "flathub"
system/universal/etc/…                      drop-ins and service states
system/hardware/nvidia/profile.toml         which devices make a machine "nvidia"
system/hardware/nvidia/packages.toml        akmod-nvidia, CUDA, …
users/johnny/universal/home/.config/…       KDE settings, only the adopted keys
users/johnny/universal/uv-tools.toml
users/johnny/hosts/<id>/…                   settings for one machine only
hosts/<id>/host.toml                        what each machine reported about its hardware
```

## 5. Build a release

Every push to the Nexus starts the builder on the hosting machine. It goes through four steps.

1. It checks the declarations. An unknown setting, an undeclared Flatpak remote or an app that
   doesn't exist fails the build, and the current release stays in place.
2. It builds the base image: the Fedora KDE base plus every package, repository, kernel
   argument, service and `/etc` file adopted for all machines, along with the users' settings
   and tools for the services that apply them.
3. It builds a thin variant for each hardware profile that at least one machine actually needs,
   and signs any kernel modules built there (NVIDIA) with the Nexus's own key.
4. It pushes the images to the registry and publishes a release manifest: the release id, the
   declaration commit it came from, and each variant with its hardware rules.

So a release is one complete, bootable image per variant, built from a single commit. No
machine has to build anything itself to get it.

The images are what the Nexus produces; the Nexus is the declarations. The machine where a
change was made gets the built release too, instead of keeping its pile of local changes as
the real system.

## 6. Deliver it

The update agent on each machine reads the latest manifest, checks each variant's rules
against the machine's own devices, picks the closest match and stages that image. Only the
container layers that changed get downloaded. The agent never reboots the machine: the new
release starts at your next normal restart, and the one you're running now stays as the
fallback.

Different parts of the release land at different times:

| When | What |
|---|---|
| boot | the new system image: packages, kernel arguments, services, `/etc` files |
| boot | `wayfarer-flatpak.service` installs and removes the declared Flatpak apps and remotes |
| login, before Plasma starts | `wayfarer-session` writes the adopted KDE settings and `~/.local/bin` entries |
| after login | `wayfarer-tools` installs the declared uv tools |

Settings are merged key by key. If you changed a key on this machine and haven't adopted it,
your value is kept and reported, not overwritten.

## 7. Changes you haven't adopted

An update never makes you give up your local changes.

If the new release already contains everything in your experiment, because you adopted it,
maybe from another machine, the experiment is done and the machine switches to the release.

If it doesn't, the agent carries your experiment onto the new release: it rebuilds your exact
changes on top of the new image and stages that. You get the update and keep your changes, and
they're still there to adopt or discard.

`wayfarer discard` drops everything you haven't adopted. It moves forward to a fresh copy of
the release and cleans up exactly what `dnf remove` would, without touching unrelated state
in `/etc`.

## 8. When something goes wrong

A release or checkpoint that doesn't boot gets caught. Health checks run on every boot, and a
boot counter in the bootloader falls back to the previous entry if they fail or the system
never gets that far. The agent remembers the bad image and won't stage it again. This needs a
`/boot` that isn't Btrfs, which is how the installer sets up the disk.

A build that fails leaves the current release in place, and every machine keeps running it.

Checkpoints are never out of date. One is rebuilt after every dnf transaction, an interrupted
build is redone after the next boot, and a checkpoint that no longer matches the machine's
changes is never booted.

Your data stays separate. `/home` is its own Btrfs subvolume with Snapper snapshots, and
Wayfarer doesn't touch anything in it beyond the settings, scripts and tools you adopted.

## Current limits

There's one builder. The machine that created the Nexus builds every release; when it's off,
adoptions wait, and if it's lost, the Nexus has to be restored from a copy of its Git
repository. The plan is for any member to be able to build.

The machines must share a local network you trust, because anyone who can reach the hosting
machine can fetch and push. A private, encrypted network between your machines, and device
keys, are next.

Nothing has run on real hardware yet. GPUs, laptops (suspend, docking) and enrolling the Nexus
key for Secure Boot on real firmware come next.

Some things can't be adopted yet: edits inside a package's own configuration files, Flatpak
user installs and permissions, Homebrew and Cargo, and Plasma panels and widgets. Settings
take effect at the next login, not immediately.

The [roadmap](roadmap.md) has what comes next.
