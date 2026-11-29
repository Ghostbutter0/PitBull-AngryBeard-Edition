# PitBull-AngryBeard Edition

This repository documents AngryBeard's in-progress compatibility patch work
on **PitBull4** (PitBull Unit Frames 4.0), a World of Warcraft unit-frame
addon originally authored by **ckknight** and distributed via CurseForge
(`http://wow.curseforge.com/projects/pitbull4/`). No official PitBull4
release exists for the *World of Warcraft: Midnight* expansion; this project
patches a local copy to restore and extend compatibility.

## Why there's no source code here

PitBull4's own `.toc` file and source repository carry no `X-License` field
and no `LICENSE` file of any kind — confirmed directly against the add-on's
own shipped files and its upstream source. Under default copyright law, work
with no stated license is **all rights reserved** by its author: nobody but
ckknight has the right to redistribute it, modified or not, without
explicit permission.

AngryBeard has not sought or received that permission. Until that changes,
this repository contains **no PitBull4 source code, original or modified**
— only this project's own patch notes, documenting what was changed and why,
for personal reference and for anyone doing similar compatibility work who
wants to compare notes.

## Letter to the original author

Since PitBull4 carries no stated license (see above), a letter was sent to
ckknight — PitBull4's original author — asking for explicit permission to
publish the patched/modified source. It's published here openly, not kept
private, so the request and the reasoning behind it are visible to anyone
following this project. See [LETTER-TO-CKKNIGHT.md](LETTER-TO-CKKNIGHT.md).

## What's actually here

- `pitbull4-patches.md` — the full internal changelog: every bug found,
  root-caused, and fixed across this patch effort (secret-value crash
  guards for Midnight's new secret-value system, indicator and bar-module
  fixes, and the new Resource Bar module), written as the work happened.

## License

See [LICENSE](LICENSE). This project's own original content (the patch
notes) is released into the public domain under the Unlicense. That does
**not** extend to PitBull4 itself, which remains the property of its
original author under default copyright, as explained above.

## AI disclosure

This project was created with AI assistance.
