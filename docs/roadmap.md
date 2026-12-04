# Roadmap

Where Wayfarer Blue is headed, roughly in order. This page is about what we intend to do. Where
the technology isn't chosen yet, we'll pick it once a prototype has shown what works. For how
things work today, see [How it works](how-it-works.md).

## The direction

The idea is to manage environments instead of machines. A Nexus is your configured computing
environment, and your computers run it. Over time the environment should outlive any single
machine and adapt to whatever hardware it lands on, while you keep shaping it just by using
your computers, without writing host declarations.

Right now one machine still hosts everything. The steps below remove that dependency and make
membership in a Nexus secure and portable. The basic model of adopting changes and building
releases from them stays the same.

## Where we are

Wayfarer Blue is a working prototype. The whole loop runs end to end in virtual machines: you
install from the ISO, start a Nexus or join one, change things the usual way, adopt them, and
every machine gets the result. For now it has three requirements.

Your machines need to share a local network you trust. They reach the Nexus at the address of
the computer hosting it, and that connection isn't encrypted or authenticated yet, so anyone
who can reach the host can read the Nexus and push to it.

The hosting computer has to stay around. It builds every release. While it's off, adoptions
wait, and the other machines keep running what they already have.

It has only run in virtual machines so far.

## Next: real hardware

The next step is installing on physical machines and getting the everyday cases right: an
NVIDIA card driving a display, Secure Boot key enrollment on real firmware, laptops that
suspend, dock and switch monitors, and a machine that was offline for several releases catching
up cleanly.

## A private network between your machines

It shouldn't matter where your computers are. A laptop on a train should be able to adopt a
change and get updates the same way it does at home.

We plan to connect the machines in a Nexus over their own private, encrypted network, built on
WireGuard. Every machine will be able to reach the others from any network, behind NAT,
without opening ports to the internet. Nothing in the Nexus will be visible from outside it,
and joining a Nexus will put a machine on that network in the same step.

There are several mature ways to run this kind of mesh, self-hosted and otherwise. We haven't
decided which one Wayfarer will build on, or whether it'll support more than one. What we have
decided is that it won't depend on a cloud service you need to sign up for.

## Trusting machines, not the network

Today the Nexus trusts anyone who can reach it. We want it to trust its members instead.

Each machine will get its own identity, a device key created at install. A new machine will be
admitted by pairing with one you already have, using a short code or a QR code, instead of by
typing an address. Releases will be signed, and machines will only install releases signed by
a member. A lost or retired machine can be removed, after which it can no longer read or change
the Nexus.

## No special first machine

The first machine shouldn't stay special forever. Any member should be able to build a
release, preferably one that's always on, plugged in and idle, and variants for special
hardware should build on a machine that has it. The hosting role should be able to move, and
the Nexus should survive losing the machine that created it, with its declarations, releases
and signing material available to the members that remain. A new machine should be able to
install straight from another member instead of downloading the base system and then updating.

## Adopting more

More of the ordinary ways people set up a computer, adopted the same way as everything else:

- developer tools installed with Cargo, Homebrew, npm and pipx, alongside the uv tools that
  work today
- Flatpak apps installed per user, and their permission overrides
- Plasma panels and widgets
- edits to a package's own configuration files, not just drop-ins next to them
- adopted settings applied to a running session, without logging out

## Everyday use

We want a KDE tray app where you can see what changed and choose Keep, Not yet or Discard
without opening a terminal. It should tell you clearly what's being built, what an update will
bring, and why something failed, in terms you can act on. And replacing a lost or broken
machine should take one step from the Nexus.

## Not planned

Wayfarer Blue isn't a new operating system. It stays Fedora KDE, with Fedora's name, packages
and behaviour.

It won't require a cloud. Your Nexus runs on your own computers.

It doesn't sync your files. Your documents and other personal files aren't part of the Nexus;
Wayfarer reproduces your environment, not your data.
