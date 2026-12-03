+++
date = "2026-11-10 11:11:11 +0530"
title = "FOSS Activities in October 2026"
slug = "foss-in-oct-26"
images = [
    "/images/debian-logo-small.png",
    "/images/ubuntu-logo-small.png",
    "/images/debian-lts-small.png",
]
tags = [
    "debian",
    "ubuntu",
    "monthly",
]
categories = [
    "debian",
    "ubuntu",
    "open-source",
]
+++

Here's my monthly but brief update about the activities I've done in the FOSS world.

## Debian
{{< figure src="/images/debian-logo-small.png" >}}

Whilst I didn't have much time, here are still a few things that I worked on:

- Sponsored [ubuntu-dev-tools/0.215](https://tracker.debian.org/news/1807768/accepted-ubuntu-dev-tools-0215-source-into-unstable/) for Florent 'Skia' Jacquet, so that `seeded-in-ubuntu` no longer crashes when distro-info-data is outdated.
- Assisted a few folks in getting their patches submitted via Salsa.
- Mentoring for newcomers.
- Moderation of -project mailing list.

---

## Ubuntu
{{< figure src="/images/ubuntu-logo-small.png" >}}

I joined [Canonical to work on Ubuntu full-time](https://utkarsh2102.org/posts/hello-canonical/) back in February 2021.

- Released Ubuntu 26.10 (Stonking Stingray)! With my Release team hat on, I:
  - Set the 26.10 images back to Daily and re-enabled the cronjobs after the Beta.
  - Announced the [Final Freeze](https://lists.ubuntu.com/archives/ubuntu-devel-announce/2026-October/001402.html) for Stonking Stingray.
  - Disabled the 26.10 dailies and marked the ISOs as Official.
  - Unblocked cloud-init during Final Freeze, and applied the `block-all` hint on the release day.
  - Added the [26.10 release YAML](https://github.com/ubuntu/ubuntu-release/pull/19) to ubuntu-release, which generates all the publishing commands for the release day.
  - Put out the [call for testing](https://lists.ubuntu.com/archives/ubuntu-devel/2026-October/043665.html) once the RC images were ready on Test Observer.
  - Released 26.10 and [announced it on Discourse](https://discourse.ubuntu.com/t/ubuntu-26-10-stonking-stingray-released/89539).
  - Marked Stonking as fully released in ubuntu-cdimage.
- Approved the FFe for [adsys 0.17.0](https://bugs.launchpad.net/bugs/2169827), as it isn't seeded.
- Sponsored [libp11/0.4.12-1.1ubuntu2](https://launchpad.net/ubuntu/+source/libp11/0.4.12-1.1ubuntu2) for Guruprasad, an SRU to Noble which drops the workaround from the previous SRU that broke EAP-TLS Wi-Fi with TPM-backed PKCS#11 keys ([LP: #2163152](https://bugs.launchpad.net/bugs/2163152)).
- Proposed a fix for net-tools' FTBFS in stonking - Linux 7.1 removed the amateur radio subsystem along with `<linux/rose.h>`, so ROSE support has to go ([MP](https://code.launchpad.net/~utkarsh/ubuntu/+source/net-tools/+git/net-tools/+merge/512910)).
- Fixed torrent publishing in ubuntu-cdimage - the simple tree drops every arch's links when publishing, so its torrents now go with them, and a directory in the torrent dir no longer trips it up ([commit](https://git.launchpad.net/ubuntu-cdimage/commit/?id=7e33e6c7f2444cf272ebf6ba91e18971505a919d)).
- Reviewed quite a lot of MPs and PRs - britney hints, ubuntu-cdimage, livecd-rootfs, ubuntu-seeds, ubuntu-dev-tools, ubuntu-project-docs, a bunch of 26.10 release notes, and so on.
- Did Archive Admin, DMB, and Release team duties as usual.

---

## Debian (E)LTS
{{< figure src="/images/debian-lts-small.png" >}}

This month I have worked 3.50 hours
on [Debian Long Term Support (LTS)](https://www.freexian.com/lts/debian/)
and on its sister [Extended LTS](https://www.freexian.com/lts/extended/)
project and did the following things:

### Work in Progress

- **libpng1.6**: Use-after-free of zlib input in `png_read_end()` after incomplete zTXt, iTXt, or iCCP decompression ([CVE-2026-46675](https://security-tracker.debian.org/tracker/CVE-2026-46675)).
  - **[ELTS]**: The patch is ready but couldn't finish testing this month. The upstream fix that went into bookworm via [**DLA 4824-1**](https://www.debian.org/lts/security/2026/DLA-4824-1) applies to all three ELTS suites as-is. Will roll out the fix in November.

### Other Activities

- **[E/LTS]** Monitored discussions on mailing lists, IRC, and all the documentation updates.  
- **[E/LTS]** Couldn't make it to the monthly LTS meeting live, but left my thoughts in the [meeting notes](https://lists.debian.org/debian-lts/2026/10/msg00102.html) on Beuc's proposal of offering help to the Release team with reviewing security SPUs - +1 for trying, as long as the Release team is on board with it and we don't end up doing the same work twice.

---

Until next time.  
`:wq` for today.
