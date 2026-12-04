# Wayfarer Blue

**Configure by using. Reproduce everywhere.**

*Manage environments, not machines.*

If you have a laptop and a desktop, you probably set most things up twice and the two drift
apart anyway. Wayfarer Blue treats them as one environment that you shape by simply using
either of them.

Wayfarer calls that environment a **Nexus**. Your applications, services, tools and
preferences belong to the Nexus rather than to a particular computer, and each computer runs
the Nexus in the form its hardware needs.

You don't write configuration files, list your hosts or maintain a separate setup for each
machine. You install packages with `dnf`, apps from Flathub, a driver from RPM Fusion; you
change your KDE settings or enable a service. When you like the result, `wayfarer adopt`
adds it to your Nexus. Wayfarer records it as a declaration in a Git repository, builds new
system images from those declarations and delivers them to every computer, including the
one you made the change on. Anything you haven't adopted stays on that machine as an
experiment you can keep or throw away.

There's no server to rent, no cloud account and no new configuration language. The first
computer you install hosts the Nexus and builds its releases, and the others join it by its
address. Your personal files are never part of the Nexus.

The operating system is still Fedora KDE, with Fedora's name and logos. Wayfarer is the
layer that makes the environment follow you, shipped as a [bootc](https://bootc-dev.github.io/)
image of Fedora KDE.

> **Status: research prototype.** Everything listed below works in automated tests on virtual
> machines. It hasn't run on real hardware yet, and there's no authentication on the network
> yet: anyone who can reach the hosting computer can push to it. Only use it on a network you
> trust. See [Status](#status).

## In a nutshell

```text
 laptop                                           desktop
 ──────                                           ───────
 install Wayfarer, "Start a new Nexus"
 dnf install fastfetch
 flatpak install kcalc
 dark theme in System Settings
 wayfarer adopt --all  ──▶  the laptop builds a
                            new system image
                                                  install Wayfarer, join the laptop's Nexus
                                                  ◀── boots your environment: fastfetch,
                                                      KCalc, the dark theme, all there
                                                  dnf install figlet
                                                  wayfarer adopt --all
 next update: figlet  ◀───────────────────────────
```

Every adoption is a Git commit, and every release is built from those commits instead of
from whatever piled up on one machine over the years. A new computer joins the Nexus and has
your environment after its next restart.

## One environment, different hardware

Say your laptop has integrated AMD graphics and your desktop has an NVIDIA card. On the
desktop you install the NVIDIA driver the usual Fedora way, from RPM Fusion with `dnf`, and
adopt it.

Wayfarer sees that the driver belongs to a device, creates an NVIDIA hardware profile, and
builds a thin NVIDIA variant of the system image with its kernel modules compiled and signed
for Secure Boot. Both computers get the same environment. Only the desktop gets the NVIDIA
driver.

```text
                Nexus
                  │
           release builder
             ┌────┴────┐
          base       base + NVIDIA
             │         │
          laptop     desktop
```

You never said which machine is which or which image it should run. Each computer picks the
right variant itself, an NVIDIA machine that joins later gets the NVIDIA variant, and if you
take the card out, the desktop goes back to the base image with its next update. A variant
is only built when some machine in the Nexus needs it.

Settings work the same way. Your theme follows you everywhere, while display scaling can stay
specific to each screen.

The build, signing and variant selection are tested in VMs with a simulated NVIDIA card.
Driving a real NVIDIA display still has to be tested on hardware.

## Compared with Kinoite, Universal Blue and NixOS

Wayfarer owes a lot to these projects: atomic images with rollback from Kinoite, images built
in CI from Universal Blue and BlueBuild, and one definition for many machines from NixOS. The
difference is the order. With those, you write down what the system should be and then build
it. With Wayfarer you use the system first, keep what works, and the definition is written for
you. That includes your KDE settings, kept key by key, so a laptop and a desktop can share a
theme but not a scaling factor without any templates. We call all this retrospective
configuration management. More in
[How Wayfarer compares](docs/comparison.md).

## What works today

Using your computer:
- Plain `dnf` works on the running system, including COPR, third-party repositories, kernels
  and drivers. There's no unlock step or special tool.
- Nothing you change leaves the machine until you adopt it. `wayfarer diff` lists your
  changes grouped the way you made them, so `dnf install akmod-nvidia` shows up as one change
  and not forty packages.
- `wayfarer discard` throws away what you haven't adopted, cleaning up the same way
  `dnf remove` would.

What you can adopt:
- System packages and removals, repositories, kernel arguments, services and `/etc` drop-ins
- System Flatpak apps and remotes
- Per user: KDE settings (theme, shortcuts, fonts, Konsole and more, key by key), scripts and
  programs in `~/.local/bin`, and `uv` tools
- Each for all machines, for one hardware profile, or for one machine only

Releases and updates:
- Each release is a set of bootable images built from the Nexus. Machines download only the
  layers that changed.
- Each machine picks the variant for its hardware, and switches if the hardware changes.
- Updates are staged and wait for your next restart. Changes you haven't adopted yet are
  carried onto each new release, so you never have to choose between them and an update.
- A release or local change that fails to boot falls back to the previous one by itself.
- Kernel modules the Nexus builds (NVIDIA) are signed with its own key for Secure Boot.

Setting up:
- An installer ISO whose setup wizard either starts a new Nexus or joins an existing one by
  address.
- The first computer hosts the Nexus: its Git repository, a container registry and the
  builder all run there, and none of it shows up as changes of yours.

**[Watch the demo](media/wayfarer-demo.mp4)** (8 minutes): two computers installed from the ISO,
recorded unattended in virtual machines, with captions.

## Status

The first phase, proving the underlying mechanism works at all, is done. We're now building
the product.

For now, the computers in a Nexus have to share one local network you trust, and the computer
that created the Nexus builds every release. Coming next, in more detail on the
[roadmap](docs/roadmap.md):

- Real hardware: an NVIDIA card driving a display, laptops that suspend and dock, Secure Boot
  key enrollment on real firmware.
- A private, encrypted network between your machines, based on WireGuard, so they can work
  together from anywhere and not only at home.
- Trust based on the machines themselves: device keys, pairing a new machine with a code,
  signed releases, and removing a lost one.
- No special first machine: any member can build, and hosting can move.
- More to adopt: Cargo, Homebrew, npm and pipx tools, Flatpak permissions, panels and widgets,
  and settings applied without logging out.

Everything shown so far, with the test behind each item, is in
[docs/capabilities.md](docs/capabilities.md).

## Documentation

- [How it works](docs/how-it-works.md): the moving parts, from install to update
- [Roadmap](docs/roadmap.md): where this is going
- [How it compares](docs/comparison.md): Kinoite, Universal Blue, BlueBuild and NixOS
- [What Wayfarer does](docs/capabilities.md): everything demonstrated so far, and the test behind each item

## Source code

Not published yet. It will be published in this repository, with the tests behind every
capability listed above.

## Wayfarer in action

An unattended, recorded demo with captions, about eight minutes. Two fresh computers are installed from the Wayfarer ISO side by side. The laptop starts a Nexus, and the user uses it the ordinary way: a dark theme, fastfetch with dnf, KCalc from Flathub, uv and a uv tool. Then he adopts it all. The desktop joins by the laptop's address and boots into the same environment without being set up. Changes then go both ways: sl adopted on the laptop reaches the desktop, figlet adopted on the desktop reaches the laptop, and both machines end side by side with identical results. No server or cloud is involved; the laptop hosts everything.

https://github.com/user-attachments/assets/c71c3db8-d746-4319-9e0e-4eda0266adcf



## License

The documentation and the demo video are licensed under
[CC BY-SA 4.0](LICENSE). The code will be released under GPL-3.0-or-later.
