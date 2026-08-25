# Audio MultiOut — Downloads

Windows plays to one output device at a time, and remaps nothing. Audio MultiOut
does both: it mirrors one device's audio to as many outputs as you like,
equalises it on the way through, and remaps your keyboard.

Built by **Golden Salman** at **GS Minds**.

**[→ Download the latest release](../../releases/latest)**

## What this repository is

Builds only — installers and release notes. There is no source code here; the
source repository is private.

The app checks this repository for updates. **About → Check now** asks GitHub
for the newest release published here, compares it against the running version,
and shows you the notes and the download. It never installs anything by itself:
replacing a running program is the installer's job, and you should be able to
watch it happen. The check can be turned off on the same page, and with it off
the app makes no network requests at all.

## Installing

Download the `.msi` from the [latest release](../../releases/latest) and run it.

There is no driver and no service. If you want the equaliser to apply to
*everything* Windows plays rather than to a mirrored copy, the app can install
VB-Audio's virtual cable for you from its Audio page — that one is a driver, it
is VB-Audio's rather than ours, and it is fetched only when you ask for it.

**Requirements:** Windows 10 1803 or later, 64-bit.

## Reporting a problem

[Open an issue](../../issues). Useful things to include: what you expected, what
happened, the version from the About page, and whether audio was running at the
time. The Activity Log page keeps a rolling record that is often the fastest way
to say what went wrong.

## Releases

Every release here carries:

- the version tag, e.g. `v0.2.0`
- what changed, in the release notes
- the Windows installer, attached

Versions are ordinary dotted numbers. A tag ending in `-rc1` or similar is a
pre-release and is not offered as an upgrade to anyone already running the
version it precedes.
