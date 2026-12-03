+++
date = "2026-11-30 11:11:11 +0530"
title = "FOSS Activities in November 2026"
slug = "foss-in-nov-26"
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

- Assisted a few folks in getting their patches submitted via Salsa.
- Mentoring for newcomers.
- Moderation of -project mailing list.

---

## Ubuntu
{{< figure src="/images/ubuntu-logo-small.png" >}}

I joined [Canonical to work on Ubuntu full-time](https://utkarsh2102.org/posts/hello-canonical/) back in February 2021.

- Attended the Product Roadmap and Engineering Sprints in Cancun, Mexico.
  - Funny story, I ended up getting stuck there for a while and finally made it home after a 64-hour ordeal from Cancun airport to my home airport. Thanks, American Airlines, British Airways, and Air India. :|
- Released Tenacious Snapshot 1, the first monthly snapshot of Ubuntu 27.04 (Tenacious T-Rex)! With my Release team hat on, I:
  - Added the [Snapshot 1 YAML](https://github.com/ubuntu/ubuntu-release/pull/20) to ubuntu-release, which generates the publishing commands for all the images.
  - Published the images and announced them on [Discourse](https://discourse.ubuntu.com/t/tenacious-snapshot-1-released/92461) and [ubuntu-devel](https://lists.ubuntu.com/archives/ubuntu-devel/2026-November/043682.html).
  - 4 of the usual images didn't make it, as they haven't built for tenacious yet - Ubuntu Desktop on riscv64 and the three Raspberry Pi images. The next snapshot is on 17th December.
- Sponsored [openssl/3.0.13-0ubuntu3.17](https://launchpad.net/ubuntu/+source/openssl/3.0.13-0ubuntu3.17) for Guruprasad, an SRU to Noble fixing a use-after-free in OpenSSL's engine key loading that made sbsign, osslsigncode, and Apache's mod_ssl crash when signing with a PKCS#11 token ([LP: #2158304](https://bugs.launchpad.net/bugs/2158304)). It backports upstream's revert from 3.0.14 - the proper fix in OpenSSL itself for the bug that the earlier libp11 workaround (dropped in October's SRU) tried to address.
- Did Archive Admin, DMB, and Release team duties as usual.

---

## Debian (E)LTS
{{< figure src="/images/debian-lts-small.png" >}}

This month I have worked 2 hours
on [Debian Long Term Support (LTS)](https://www.freexian.com/lts/debian/)
and on its sister [Extended LTS](https://www.freexian.com/lts/extended/)
project and did the following things:

- **[E/LTS]** Attended the monthly LTS meeting on IRC. The meeting notes are [here](https://lists.debian.org/debian-lts/2026/11/msg00148.html).
- **[E/LTS]** Caught up on discussions on mailing lists, IRC, and some documentation updates, ahead of my Front Desk duty week.  
- **[LTS]** Handed over the apache2 entry I'd added to `dla-needed.txt` at front desk in October to Xavier, who was already preparing the trixie update for the mod_http2 RCE ([CVE-2026-119618](https://security-tracker.debian.org/tracker/CVE-2026-119618)) and offered to do bookworm too. It went out as [**DLA 4902-1**](https://www.debian.org/lts/security/2026/DLA-4902-1).

---

Until next time.  
`:wq` for today.
