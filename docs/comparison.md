# How Wayfarer compares

If you've used Fedora Kinoite, Universal Blue, BlueBuild or NixOS, a lot of Wayfarer will look
familiar. These are great projects, and Wayfarer borrows heavily from what they've shown is
possible: atomic updates with rollback, system images built in CI, and
one definition shared by many machines.

The difference is the order you do things in. In all four, you decide what your system should
be, write it down, and then build it. Wayfarer works the other way around. You use your
computer, and when you like what you've got, you keep it. Wayfarer writes the definition for
you, from what you actually did.

We call this **retrospective configuration management**, a term from Sameish, an earlier
project of ours that compares Linux machines and syncs the differences you choose.

- Traditional: declare, apply, use, maintain
- Retrospective: use, discover, review, keep

Sameish stops at keeping machines "same-ish". Wayfarer takes it further. What you keep becomes
declarations in Git, and every machine runs images built from them, so you end up with the
same result the declarative tools give you without declaring anything up front.

## Fedora Kinoite

Kinoite is Fedora's KDE atomic desktop, and the closest relative. Wayfarer runs the same kind
of system: Fedora KDE delivered as an image, updated as a whole, with the previous version kept
to fall back on. Its image is built on Fedora's own bootc base.

On Kinoite you keep the base system mostly as Fedora ships it. Apps come from Flatpak,
development happens in containers like Toolbx, and extra packages are layered per machine with
`rpm-ostree`. That works, but every machine is set up separately, and a layered package is
something you have to remember to layer again on the next computer.

Wayfarer keeps the atomic base and makes the system writable again in the ordinary way: `dnf
install` works on the running system. What you adopt becomes part of the image itself, built
once and delivered to all your machines.

## Universal Blue and BlueBuild

Universal Blue builds ready-made images on top of Fedora's atomic desktops, such as Bazzite,
Bluefin and Aurora, with drivers, codecs and sensible defaults already in place. If one of
them fits you, it's an excellent way to get a polished system with no work at all. BlueBuild
makes it easy to build your own image: you describe it in a YAML recipe, and CI builds and
publishes it.

Wayfarer's releases are built the same way, as container images. The difference is where the
recipe comes from. With Universal Blue you take someone else's image, or you edit a
Containerfile or recipe and wait for CI. With Wayfarer you install a package or change a
setting on a machine you're using, see that it works, and adopt it. The recipe is generated
from that, and the image is built on one of your own computers. No GitHub account or CI
pipeline is needed.

Hardware is handled differently too. Universal Blue publishes separate images for NVIDIA, and
you pick the right one when you install. Wayfarer notices when an adopted package belongs to a
device, builds the NVIDIA variant only if one of your machines needs it, and each machine
picks its variant itself.

## NixOS

NixOS takes declaring your system further than anything else. The whole system, and with Home
Manager your user environment too, is described in the Nix language and built reproducibly.
One configuration can drive every machine you own, and rolling back is routine.

To get there you learn Nix, and you change the system by editing configuration and rebuilding
it. Wayfarer aims for some of the same results without asking you to write anything: one
environment on many machines, every change in version control, and safe rollback. You use
Fedora the normal way, with dnf, Flatpak and System Settings, and the declarations follow from
that.

## Your settings and preferences

This is where NixOS really shines. With Home Manager, your shell, your editor and your
applications' settings are declared in Nix along with the system, and they're just as
reproducible. With plasma-manager, that extends to KDE. If you're willing to write it, your
whole environment, settings included, comes out the same on every machine.

The image-based projects leave your home directory alone. Kinoite and Universal Blue build
the system and stop at `/home`, so your settings are yours to set up on each machine, usually
with a dotfiles manager. BlueBuild can install one for you, but you still maintain the
dotfiles.

Dotfiles managers like chezmoi and GNU Stow are easy to start with: put your config files in
a Git repository and link or copy them into place. They get harder when your machines
differ. The laptop wants 150% scaling and a bigger font, the desktop wants 100%, and both
settings sit in the same file as your theme and shortcuts. You end up writing templates with
per-host conditions, or keeping separate copies that drift apart. KDE makes it worse, because
it writes window sizes, recent files and other state into the same files you'd want to share.

Wayfarer works on settings one key at a time, not file by file. You change things in System
Settings, and `wayfarer adopt` keeps only the keys you changed, from a list of KDE settings it
knows how to carry. Each key gets its own scope, so your theme and shortcuts go to every
machine while display scaling stays with the machine it was set on, and you can keep any other
setting, a font size for example, on one machine too. Adopted settings are written at login
before Plasma starts, and a key you've changed locally and haven't adopted is left alone.

Home Manager covers much more than this. Wayfarer handles KDE settings, `~/.local/bin` and uv
tools today, with more on the roadmap. But you never write any of it, and machines that need
different values don't need a template.

## What you give up

Wayfarer only carries what it knows how to read. Packages, repositories, kernel arguments,
services, `/etc` drop-ins, Flatpak apps, KDE settings, `~/.local/bin` and uv tools are covered
today, and more is planned, but NixOS can describe far more of a system than Wayfarer ever
will.

Builds aren't reproducible bit for bit. Each release is built from one commit of your
declarations, but on top of a Fedora that keeps moving, as on Kinoite and Universal Blue.

It's Fedora KDE only, for now at least.

And it's a prototype. Kinoite is an official Fedora desktop, Universal Blue and NixOS have large
communities and years of real use, and Wayfarer hasn't run on real hardware yet.

## At a glance

| | You change the system by | The definition is | Many machines | Hardware differences | Your settings |
|---|---|---|---|---|---|
| Kinoite | layering with `rpm-ostree`, Flatpak, Toolbx | Fedora's image, plus layers on each machine | set up one by one | handled per machine | not managed; set up on each machine |
| Universal Blue | choosing an image, or editing its Containerfile | maintained by the project, or your fork | same image everywhere | separate images you choose | not managed; set up on each machine |
| BlueBuild | editing a YAML recipe | your recipe, built in CI | same image everywhere | separate recipes or images | your own dotfiles, e.g. with chezmoi |
| NixOS | editing Nix configuration and rebuilding | your Nix configuration | shared configuration, per-host modules | configured per host | declared in Nix with Home Manager, fully reproducible |
| Wayfarer | using it: `dnf`, Flatpak, System Settings, then `wayfarer adopt` | generated from what you adopted, in Git | one Nexus, delivered to all | variants made and picked automatically | adopted key by key from KDE's own settings; any key can stay per machine |
