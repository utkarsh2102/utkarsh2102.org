+++
date = "2026-12-30 11:11:11 +0530"
title = "FOSS Activities in December 2026"
slug = "foss-in-dec-26"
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

I've been on vacation from Canonical since 1st December, but here are still a few things that I worked on:

- Released Tenacious Snapshot 2, the second monthly snapshot of Ubuntu 27.04 (Tenacious T-Rex)! With my Release team hat on, I:
  - Added the [Snapshot 2 YAML](https://github.com/ubuntu/ubuntu-release/commit/cfd7b907d26dd437e065eebfa5b98e180fa8c8ec) to ubuntu-release, which generates the publishing commands for all the images.
  - Published the images and announced them on [Discourse](https://discourse.ubuntu.com/t/tenacious-snapshot-2-released/93347) and [ubuntu-devel](https://lists.ubuntu.com/archives/ubuntu-devel/2026-December/043688.html).
  - The same 4 images as last time are still missing, as they haven't built for tenacious yet - Ubuntu Desktop on riscv64 and the three Raspberry Pi images. A few of the desktop images, including Ubuntu's own for amd64, went out with builds from early December, as the newer ones have been failing snapd's seed validation. The next snapshot is on 28th January.
- Mentored Guruprasad, Gian-piero, and Zara for Ubuntu upload rights.
- Did Archive Admin, DMB, and Release team duties as usual.

---

## Debian (E)LTS
{{< figure src="/images/debian-lts-small.png" >}}

This month I have worked 78 hours
on [Debian Long Term Support (LTS)](https://www.freexian.com/lts/debian/)
and on its sister [Extended LTS](https://www.freexian.com/lts/extended/)
project and did the following things:

### Released Security Updates

- **shibboleth-sp**: SQL injection in the ODBC storage plugin, which could allow exfiltrating data from the database used by the Service Provider.
  - **[LTS]**: Fixed via [**3.4.1+dfsg-2+deb12u2**](https://tracker.debian.org/news/1832828/accepted-shibboleth-sp-341dfsg-2deb12u2-source-into-oldstable-security/) for bookworm. This has been released as [**DLA 4967-1**](https://www.debian.org/lts/security/2026/DLA-4967-1).
  - **[ELTS]**: Fixed via **3.2.2+dfsg1-1+deb11u2** for bullseye and **3.0.4+dfsg1-1+deb10u4** for buster. This has been released as [**ELA 1927-1**](https://www.freexian.com/lts/extended/updates/ela-1927-1-shibboleth-sp/).

- **ruby-graphql**: Remote code execution when loading a malicious schema definition.
  - **[LTS]**: Fixed [CVE-2025-27407](https://security-tracker.debian.org/tracker/CVE-2025-27407) via [**1.13.15-1+deb12u1**](https://tracker.debian.org/news/1839778/accepted-ruby-graphql-11315-1deb12u1-source-into-oldstable-security/) for bookworm. This has been released as [**DLA 4994-1**](https://www.debian.org/lts/security/2026/DLA-4994-1). bullseye already had this one via DLA 4263-1, so bookworm has now caught up.
  - I also added three more upstream issues that don't have a CVE yet to the security tracker - unsafe deserialization in the parser cache ([GHSA-rmxg-5p3r-j6hh](https://github.com/rmosolgo/graphql-ruby/security/advisories/GHSA-rmxg-5p3r-j6hh)), results being rendered from objects that had failed authorization ([GHSA-q3cc-p5hm-55wj](https://github.com/rmosolgo/graphql-ruby/security/advisories/GHSA-q3cc-p5hm-55wj)), and exponential backtracking in a regular expression ([GHSA-pjx7-wx97-6wf8](https://github.com/rmosolgo/graphql-ruby/security/advisories/GHSA-pjx7-wx97-6wf8)). For bookworm, the first two are minor and marked as `<postponed>` (the first one needs write access to the cache directory), and the last one doesn't affect it, as the vulnerable regex only came in with 2.0.11.

- **opensaml**: Request forgery in the ECP and SOAP message processing, which could allow an unauthenticated attacker to forge sessions. Upstream rates this one as critical.
  - **[LTS]**: I claimed the package for bookworm and started looking into it, only to find out that the maintainer had already published the update and Santiago had released the DLA - [**DLA 4981-1**](https://www.debian.org/lts/security/2026/DLA-4981-1).
  - **[ELTS]**: Fixed [CVE-2026-145755](https://security-tracker.debian.org/tracker/CVE-2026-145755) via **3.2.0-2+deb11u2** for bullseye and **3.0.1-1+deb10u2** for buster. This has been released as [**ELA 1947-1**](https://www.freexian.com/lts/extended/updates/ela-1947-1-opensaml/).
  - Along with it, I also updated xmltooling to **3.2.0-3+deb11u2** for bullseye and **3.0.4-1+deb10u3** for buster, for additional hardening.

- **wordpress**: Multiple vulnerabilities, which could result in denial of service, cross-site scripting, SQL injection, information disclosure, privilege escalation, or remote code execution.
  - **[LTS]**: Fixed [CVE-2023-5692](https://security-tracker.debian.org/tracker/CVE-2023-5692), [CVE-2026-64638](https://security-tracker.debian.org/tracker/CVE-2026-64638), [CVE-2026-65640](https://security-tracker.debian.org/tracker/CVE-2026-65640), [CVE-2026-66666](https://security-tracker.debian.org/tracker/CVE-2026-66666), [CVE-2026-87902](https://security-tracker.debian.org/tracker/CVE-2026-87902), [CVE-2026-93485](https://security-tracker.debian.org/tracker/CVE-2026-93485), and [CVE-2026-119977](https://security-tracker.debian.org/tracker/CVE-2026-119977) via [**6.1.17+dfsg1-0+deb12u1**](https://tracker.debian.org/news/1840160/accepted-wordpress-6117dfsg1-0deb12u1-source-into-oldstable-security/) for bookworm. This has been released as [**DLA 4996-1**](https://www.debian.org/lts/security/2026/DLA-4996-1).
  - This one's a new upstream release from the 6.1 branch (up from 6.1.9) rather than individual back-ports.

- **libpng1.6**: Use-after-free of zlib input in `png_read_end()` after incomplete zTXt, iTXt, or iCCP decompression, and chunk smuggling in the push-mode APNG reader.
  - **[ELTS]**: Fixed [CVE-2026-46675](https://security-tracker.debian.org/tracker/CVE-2026-46675) via **1.6.36-6+deb10u5** for buster and **1.6.28-1+deb9u6** for stretch. This has been released as [**ELA 1952-1**](https://www.freexian.com/lts/extended/updates/ela-1952-1-libpng1.6/).
  - **[ELTS]**: Fixed [CVE-2026-40930](https://security-tracker.debian.org/tracker/CVE-2026-40930) and [CVE-2026-46675](https://security-tracker.debian.org/tracker/CVE-2026-46675) via **1.6.37-3+deb11u5** for bullseye. This has been released as [**ELA 1953-1**](https://www.freexian.com/lts/extended/updates/ela-1953-1-libpng1.6/).
  - This is the ELTS follow-up to DLA 4824-1 that I'd been carrying over since September. The APNG issue was only left open in bullseye - buster got that fix back in May via ELA 1725-1, and stretch doesn't have the vulnerable code.

- **python-eventlet**: HTTP request smuggling, as the WSGI parser incorrectly handled HTTP trailer sections.
  - **[LTS]**: Fixed [CVE-2025-58068](https://security-tracker.debian.org/tracker/CVE-2025-58068) via [**0.33.1-4+deb12u1**](https://tracker.debian.org/news/1841858/accepted-python-eventlet-0331-4deb12u1-source-into-oldstable-security/) for bookworm. This has been released as [**DLA 5007-1**](https://www.debian.org/lts/security/2026/DLA-5007-1). Same story as ruby-graphql - bullseye already had this one, via DLA 4289-1.

- **samba**: Multiple vulnerabilities, which could result in denial of service, information disclosure, SMB session takeover, privilege escalation, domain takeover, or arbitrary code execution.
  - **[LTS]**: Fixed [CVE-2026-6949](https://security-tracker.debian.org/tracker/CVE-2026-6949), [CVE-2026-15779](https://security-tracker.debian.org/tracker/CVE-2026-15779), [CVE-2026-58216](https://security-tracker.debian.org/tracker/CVE-2026-58216), [CVE-2026-58218](https://security-tracker.debian.org/tracker/CVE-2026-58218), [CVE-2026-58221](https://security-tracker.debian.org/tracker/CVE-2026-58221), [CVE-2026-58222](https://security-tracker.debian.org/tracker/CVE-2026-58222), [CVE-2026-58224](https://security-tracker.debian.org/tracker/CVE-2026-58224), [CVE-2026-110538](https://security-tracker.debian.org/tracker/CVE-2026-110538), [CVE-2026-120375](https://security-tracker.debian.org/tracker/CVE-2026-120375), [CVE-2026-120972](https://security-tracker.debian.org/tracker/CVE-2026-120972), [CVE-2026-125627](https://security-tracker.debian.org/tracker/CVE-2026-125627), [CVE-2026-125628](https://security-tracker.debian.org/tracker/CVE-2026-125628), [CVE-2026-125632](https://security-tracker.debian.org/tracker/CVE-2026-125632), [CVE-2026-125635](https://security-tracker.debian.org/tracker/CVE-2026-125635), [CVE-2026-125636](https://security-tracker.debian.org/tracker/CVE-2026-125636), [CVE-2026-126983](https://security-tracker.debian.org/tracker/CVE-2026-126983), [CVE-2026-135111](https://security-tracker.debian.org/tracker/CVE-2026-135111), [CVE-2026-135112](https://security-tracker.debian.org/tracker/CVE-2026-135112), [CVE-2026-135113](https://security-tracker.debian.org/tracker/CVE-2026-135113), [CVE-2026-135115](https://security-tracker.debian.org/tracker/CVE-2026-135115), [CVE-2026-142144](https://security-tracker.debian.org/tracker/CVE-2026-142144), [CVE-2026-142145](https://security-tracker.debian.org/tracker/CVE-2026-142145), [CVE-2026-142146](https://security-tracker.debian.org/tracker/CVE-2026-142146), [CVE-2026-142147](https://security-tracker.debian.org/tracker/CVE-2026-142147), [CVE-2026-142149](https://security-tracker.debian.org/tracker/CVE-2026-142149), [CVE-2026-154252](https://security-tracker.debian.org/tracker/CVE-2026-154252), [CVE-2026-154253](https://security-tracker.debian.org/tracker/CVE-2026-154253), and [CVE-2026-154254](https://security-tracker.debian.org/tracker/CVE-2026-154254) via [**2:4.17.12+dfsg-0+deb12u5**](https://tracker.debian.org/news/1845117/accepted-samba-241712dfsg-0deb12u5-source-into-oldstable-security/) for bookworm. This has been released as [**DLA 5016-1**](https://www.debian.org/lts/security/2026/DLA-5016-1).
  - This was the big one for the month - 28 CVEs and about 100 patches. Most of them come from the Samba [4.17 LTS branch](https://gitlab.com/samba-team/lts-community/samba/-/tree/v4-17-lts); the fixes for CVE-2026-15779 and CVE-2026-135111 weren't there, so I took those directly from upstream.
  - Given the size of it, I ran upstream's selftest on both the old and the new version, and also tested AD replication between two DCs, domain joins, signed and encrypted file serving, a two-node CTDB cluster, and in-place upgrades.
  - A heads-up if you're running it: fixing CVE-2026-126983 meant removing AES-128-GMAC for SMB signing, as upstream and trixie did too. If `server smb3 signing algorithms` or `client smb3 signing algorithms` in your smb.conf lists only AES-128-GMAC, SMB2 and SMB3 connections will fail until you remove the setting or add AES-128-CMAC to it. Signed SMB 3.1.1 connections can also be slower on fast networks.

### Work in Progress

- **samba**: The ELTS side of the update above.
  - **[ELTS]**: Claimed in `ela-needed`. I've had a first look at how the bookworm patches apply to the older versions; now that bookworm is out, the actual back-porting comes next, most likely in January.

- **libwebsockets**: Out-of-bounds write when parsing HTTP/2 headers, which could allow remote code execution ([CVE-2026-19773](https://security-tracker.debian.org/tracker/CVE-2026-19773)).
  - **[ELTS]**: Claimed in `ela-needed` for bullseye. Will roll out the fix in January.

- **libhttp-parser-xs-perl**: Truncation of `PATH_INFO` at an encoded NUL byte, so an application could route on a shorter path than the one a proxy or filter had checked ([CVE-2026-116130](https://security-tracker.debian.org/tracker/CVE-2026-116130)).
  - **[LTS]**: Claimed in `dla-needed` for bookworm. Will roll out the fix in January.
  - **[ELTS]**: Claimed in `ela-needed` for bullseye. Will roll out the fix in January.

### Other Activities

- **[E/LTS]** Did my front-desk week from 30-11 to 06-12, and covered 07-12 for Bastien as he was away. Also gave him a handoff for his week.
  - Over the week (and the extra day) I did roughly:
    - **247 commits** to the LTS and ELTS security trackers, triaging around **250 unique issues** (CVEs, plus a few GHSA/TEMP entries without one) across **102 source packages** and all four suites - 198 lines for bookworm, 120 for bullseye, 98 for buster, and 70 for stretch.
    - Plus 2 automated ELTS end-of-life sweeps, and one run of the renamed-packages sync, which imported 56 package lines for the older source names ELTS still ships ([mariadb-10.1](https://deb.freexian.com/extended-lts/tracker/source-package/mariadb-10.1)/[10.3](https://deb.freexian.com/extended-lts/tracker/source-package/mariadb-10.3)/[10.5](https://deb.freexian.com/extended-lts/tracker/source-package/mariadb-10.5), [openssl1.0](https://deb.freexian.com/extended-lts/tracker/source-package/openssl1.0), [qt4-x11](https://deb.freexian.com/extended-lts/tracker/source-package/qt4-x11), [python2.7](https://deb.freexian.com/extended-lts/tracker/source-package/python2.7)/[3.5](https://deb.freexian.com/extended-lts/tracker/source-package/python3.5)/[3.7](https://deb.freexian.com/extended-lts/tracker/source-package/python3.7), and so on).
    - Additional data for **72 CVEs** across 41 packages. This round's front-desk mail also asked us to revisit the severity of the Critical/High issues as part of the job.
  - Newly queued **17 source packages** - 12 in `dla-needed` ([ca-certificates](https://deb.freexian.com/extended-lts/tracker/source-package/ca-certificates), [ca-certificates-java](https://deb.freexian.com/extended-lts/tracker/source-package/ca-certificates-java), [exim4](https://deb.freexian.com/extended-lts/tracker/source-package/exim4), [libapache2-mod-perl2](https://deb.freexian.com/extended-lts/tracker/source-package/libapache2-mod-perl2), [libheif](https://deb.freexian.com/extended-lts/tracker/source-package/libheif), [mercurial](https://deb.freexian.com/extended-lts/tracker/source-package/mercurial), [opensaml](https://deb.freexian.com/extended-lts/tracker/source-package/opensaml), [openssl](https://deb.freexian.com/extended-lts/tracker/source-package/openssl), [prosody](https://deb.freexian.com/extended-lts/tracker/source-package/prosody), [shibboleth-sp](https://deb.freexian.com/extended-lts/tracker/source-package/shibboleth-sp), [strongswan](https://deb.freexian.com/extended-lts/tracker/source-package/strongswan), and [xen](https://deb.freexian.com/extended-lts/tracker/source-package/xen)) and 11 in `ela-needed` ([ca-certificates](https://deb.freexian.com/extended-lts/tracker/source-package/ca-certificates), [ca-certificates-java](https://deb.freexian.com/extended-lts/tracker/source-package/ca-certificates-java), [cups](https://deb.freexian.com/extended-lts/tracker/source-package/cups), [gst-plugins-bad1.0](https://deb.freexian.com/extended-lts/tracker/source-package/gst-plugins-bad1.0), [gstreamer-editing-services1.0](https://deb.freexian.com/extended-lts/tracker/source-package/gstreamer-editing-services1.0), [libapache2-mod-perl2](https://deb.freexian.com/extended-lts/tracker/source-package/libapache2-mod-perl2), [libcpanel-json-xs-perl](https://deb.freexian.com/extended-lts/tracker/source-package/libcpanel-json-xs-perl), [mercurial](https://deb.freexian.com/extended-lts/tracker/source-package/mercurial), [opensaml](https://deb.freexian.com/extended-lts/tracker/source-package/opensaml), [php-mongodb](https://deb.freexian.com/extended-lts/tracker/source-package/php-mongodb), and [shibboleth-sp](https://deb.freexian.com/extended-lts/tracker/source-package/shibboleth-sp)), 6 of them in both. A few have already gone out: [libheif](https://deb.freexian.com/extended-lts/tracker/source-package/libheif) as [DLA 4966-1](https://www.debian.org/lts/security/2026/DLA-4966-1), [exim4](https://deb.freexian.com/extended-lts/tracker/source-package/exim4) as [DLA 4980-1](https://www.debian.org/lts/security/2026/DLA-4980-1), [strongswan](https://deb.freexian.com/extended-lts/tracker/source-package/strongswan) as [DLA 4992-1](https://www.debian.org/lts/security/2026/DLA-4992-1), [opensaml](https://deb.freexian.com/extended-lts/tracker/source-package/opensaml) as [DLA 4981-1](https://www.debian.org/lts/security/2026/DLA-4981-1) and [ELA 1947-1](https://www.freexian.com/lts/extended/updates/ela-1947-1-opensaml/) (I did the ELA), and [shibboleth-sp](https://deb.freexian.com/extended-lts/tracker/source-package/shibboleth-sp), which I did myself (see above).
  - Caught a few problems in already-released updates and in the tracker:
    - [exim4](https://deb.freexian.com/extended-lts/tracker/source-package/exim4): [CVE-2026-141382](https://security-tracker.debian.org/tracker/CVE-2026-141382) is a regression from the first-round fix for CVE-2026-137702, which our own DLA 4940-1 had back-ported. Queued it for Emilio and it went out as [DLA 4980-1](https://www.debian.org/lts/security/2026/DLA-4980-1).
    - [cups](https://deb.freexian.com/extended-lts/tracker/source-package/cups): ELA 1916-1, 1917-1, and 1918-1 lacked follow-up fixes that bookworm got in DLA 4952-2, so [cups](https://deb.freexian.com/extended-lts/tracker/source-package/cups) is back in `ela-needed`, with Thorsten on it.
    - [php-mongodb](https://deb.freexian.com/extended-lts/tracker/source-package/php-mongodb): an older `<not-affected>` for [CVE-2026-6811](https://security-tracker.debian.org/tracker/CVE-2026-6811) in stretch didn't hold - the recursion is there, just in older code - so dropped it and queued stretch.
    - [prosody](https://deb.freexian.com/extended-lts/tracker/source-package/prosody): corrected the tracker's fix reference for one issue (the muc#user filtering) after upstream's erratum, and confirmed that DSA 6678-1 had shipped the lint-only commit instead of the fix; noted it on our queue entries. It's since been fixed in DSA 6686-1.
    - DLA 4835-1 ([mariadb](https://deb.freexian.com/extended-lts/tracker/source-package/mariadb)) was missing the epoch in its fixed version.
  - Did a round of newly supported packages and closed the four tickets for it ([#460](https://gitlab.com/freexian/services/deblts-team/extended-lts/-/work_items/460), [#461](https://gitlab.com/freexian/services/deblts-team/extended-lts/-/work_items/461), [#465](https://gitlab.com/freexian/services/deblts-team/extended-lts/-/work_items/465), [#466](https://gitlab.com/freexian/services/deblts-team/extended-lts/-/work_items/466)): 85 source packages, or 97 package-suite pairs, newly supported in stretch, buster, and bullseye. Most of them needed no tracker change; the rest came down to queueing [dovecot](https://deb.freexian.com/extended-lts/tracker/source-package/dovecot) and [modsecurity-apache](https://deb.freexian.com/extended-lts/tracker/source-package/modsecurity-apache) for stretch, widening the [nginx](https://deb.freexian.com/extended-lts/tracker/source-package/nginx) (stretch) and [vlc](https://deb.freexian.com/extended-lts/tracker/source-package/vlc) (bullseye) entries, triaging [opendmarc](https://deb.freexian.com/extended-lts/tracker/source-package/opendmarc), [jxrlib](https://deb.freexian.com/extended-lts/tracker/source-package/jxrlib), [libdbd-sqlite2-perl](https://deb.freexian.com/extended-lts/tracker/source-package/libdbd-sqlite2-perl), and [libnet-statsd-perl](https://deb.freexian.com/extended-lts/tracker/source-package/libnet-statsd-perl), dropping stale end-of-life lines, and additional data for another 19 CVEs.
  - Opened 6 merge requests to fix the bugs I'd found in the additional-data and renamed-packages tooling, some of which I mentioned back in September (!6, !7, and !51 are already merged):
    - cve-ad: `--package` had stopped working altogether since "packages" became a mapping, and `--package P --severity tbd` wiped the CVE-level severity instead. [!5](https://salsa.debian.org/freexian-team/extended-lts/security-tracker/-/merge_requests/5)
    - elts-sync-renamed-packages: releases were processed in a random order, which silently dropped lines for packages renamed twice (e.g. [python3.5](https://deb.freexian.com/extended-lts/tracker/source-package/python3.5) → [python3.7](https://deb.freexian.com/extended-lts/tracker/source-package/python3.7)). [!6](https://salsa.debian.org/freexian-team/extended-lts/security-tracker/-/merge_requests/6)
    - related-cves: it created duplicate CVE entries when several packages missed the same CVE, which broke `check-syntax`. [!7](https://salsa.debian.org/freexian-team/extended-lts/security-tracker/-/merge_requests/7)
    - additional-data schema: the CVSS vector pattern accepted any string containing "CVSS:". [!8](https://salsa.debian.org/freexian-team/extended-lts/security-tracker/-/merge_requests/8)
    - elts-retrieve-cve-severities: a hand-set `cvss.freexian` was overwritten on the next run. [!9](https://salsa.debian.org/freexian-team/extended-lts/security-tracker/-/merge_requests/9)
    - documentation: the page still described the removed Urgency field, and its example command no longer ran. [!51](https://gitlab.com/freexian/services/deblts-team/documentation/-/merge_requests/51)
    - Plus a direct fix for the one additional-data file that no longer validated (a leftover package-level urgency in CVE-2021-3618).
  - Reported a few security issues I found whilst triaging:
    - [globus-gss-assist](https://deb.freexian.com/extended-lts/tracker/source-package/globus-gss-assist): reported privately to the GridCF security team, who acknowledged it. More on that once it's fixed and public.
    - [libvmdk](https://deb.freexian.com/extended-lts/tracker/source-package/libvmdk): reported a heap out-of-bounds read to the upstream maintainer, along with a possible fix, which has since been [applied upstream](https://github.com/libyal/libvmdk/commit/7ad7a53f53). It isn't in a release yet.
    - [gwhois](https://deb.freexian.com/extended-lts/tracker/source-package/gwhois): a shell command injection in this generic whois client. Reported it to the Debian Security team first and, at their suggestion, filed it publicly as a grave bug - [#1157866](https://bugs.debian.org/1157866) - with a patch.
  - Shared some notes from the week's triage with the Debian Security team - mostly small tracker updates, like fix references and a few issues that weren't tracked yet. They've been very responsive, and several of these are already in the tracker.

- **[E/LTS]** Monitored discussions on mailing lists, IRC, and all the documentation updates.

- **[E/LTS]** Attended the monthly LTS meeting on Jitsi. [Meeting notes here](https://lists.debian.org/debian-lts/2026/12/msg00121.html).

---

Until next time.  
`:wq` for today.
