# Awesome Data Recovery [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of high-quality data recovery tools, guides, and resources — for Windows, macOS, Linux, mobile, RAID, SSD, and ransomware scenarios.

Maintained by editors who actively test data recovery in 2026.
Companion editorial site: **[Save My Disk](https://www.save-my-disk.com/)** — independent reviews and benchmarks.

## Contents

- [General-purpose tools](#general-purpose-tools)
- [Free & open-source](#free--open-source)
- [Commercial software](#commercial-software)
- [Photo & video recovery](#photo--video-recovery)
- [Mobile recovery](#mobile-recovery)
- [RAID, NAS & enterprise](#raid-nas--enterprise)
- [SSD & TRIM-aware](#ssd--trim-aware)
- [Ransomware recovery](#ransomware-recovery)
- [Imaging & forensics](#imaging--forensics)
- [Specialized guides](#specialized-guides)
- [Communities](#communities)
- [References](#references)

## General-purpose tools

- [TestDisk](https://www.cgsecurity.org/wiki/TestDisk) — Free partition recovery, FAT/NTFS/ext fs repair (CLI, cross-platform).
- [PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec) — File-carving companion to TestDisk; recovers 480+ file signatures.
- [Recuva](https://www.ccleaner.com/recuva) — Free Windows GUI for deleted file recovery.
- [Disk Drill](https://www.cleverfiles.com/) — Cross-platform GUI (Windows/Mac), free up to 500 MB.

## Free & open-source

- [ddrescue](https://www.gnu.org/software/ddrescue/) — GNU tool for fault-tolerant disk imaging from failing drives.
- [Foremost](https://foremost.sourceforge.net/) — DoD-developed carver for forensic file recovery.
- [Scalpel](https://github.com/sleuthkit/scalpel) — Fast file carver, ground truth-tested.
- [The Sleuth Kit (TSK)](https://www.sleuthkit.org/sleuthkit/) — Forensic toolkit (mmls, fls, icat).
- [Autopsy](https://www.sleuthkit.org/autopsy/) — GUI front-end for TSK with case management.
- [Safecopy](https://safecopy.sourceforge.net/) — Robust copying of damaged data.

## Commercial software

- [EaseUS Data Recovery Wizard](https://www.easeus.com/datarecoverywizard/) — Most widely-deployed consumer software (Windows/Mac).
- [Stellar Data Recovery](https://www.stellarinfo.com/) — Strong RAID + virtual machine support.
- [R-Studio](https://www.r-studio.com/) — Professional-grade including NAS & forensic.
- [Recoverit](https://recoverit.wondershare.com/) — Cross-platform, video-repair add-ons.
- [DiskGenius](https://www.diskgenius.com/) — Partition + recovery + bad-sector repair.

## Photo & video recovery

- [PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec) (above) — strongest carver for JPG/PNG/RAW.
- [Stellar Photo Recovery](https://www.stellarinfo.com/photo-recovery.php).
- [Wondershare Repairit](https://repairit.wondershare.com/) — for corrupt JPEG/MP4.
- [RawTherapee](https://rawtherapee.com/) — repair recovered RAW headers.
- Editorial guide: [Recover deleted photos iPhone & Android](https://www.save-my-disk.com/en/recover-deleted-photos-iphone-android).

## Mobile recovery

- [Dr.Fone](https://drfone.wondershare.com/) — iOS + Android recovery.
- [iMyFone D-Back](https://www.imyfone.com/iphone-data-recovery/).
- [Tenorshare UltData](https://www.tenorshare.com/products/ultdata-iphone-data-recovery.html).

## RAID, NAS & enterprise

- [ReclaiMe](https://www.reclaime.com/) — RAID 0/1/5/6/10 reconstructor.
- [UFS Explorer](https://www.ufsexplorer.com/) — pro-grade RAID & NAS (Synology/QNAP).
- [DMDE](https://dmde.com/) — affordable RAID assembler + forensic features.
- [Synology Data Recovery KB](https://kb.synology.com/) — vendor first-aid.
- [Open-source mdadm](https://raid.wiki.kernel.org/) — Linux software RAID reassembly.

## SSD & TRIM-aware

- TRIM-deleted data is generally unrecoverable. Workflows below address pre-TRIM scenarios.
- [hdparm](https://sourceforge.net/projects/hdparm/) — manual SATA TRIM/secure-erase control.
- [smartmontools](https://www.smartmontools.org/) — S.M.A.R.T monitoring (predict failure).
- [Crystal Disk Info](https://crystalmark.info/en/software/crystaldiskinfo/) — GUI SMART.
- Editorial guide: [SD card & NVMe recovery realities](https://www.save-my-disk.com/) — methodology.

## Ransomware recovery

- [No More Ransom](https://www.nomoreransom.org/) — decryptors for 100+ ransomware families.
- [ID Ransomware](https://id-ransomware.malwarehunterteam.com/) — identify which family.
- [Emsisoft Decryptors](https://www.emsisoft.com/en/ransomware-decryption/) — pro-released decryptors.
- [Kaspersky NoRansom](https://noransom.kaspersky.com/) — Kaspersky's decryptors.
- Editorial guide: [Recover files after ransomware (FR)](https://www.save-my-disk.com/fr/recuperer-fichiers-apres-ransomware).

## Imaging & forensics

- [FTK Imager](https://www.exterro.com/ftk-product-downloads/ftk-imager) — industry-standard forensic imager (free).
- [Guymager](https://guymager.sourceforge.net/) — Linux forensic imager with hashing.
- [dc3dd](https://sourceforge.net/projects/dc3dd/) — DoD-version of dd for forensic acquisition.
- [Cellebrite UFED](https://cellebrite.com/) — mobile forensics (LEO).

## Specialized guides

Independent editorial content (open-access):
- [Best data recovery software 2026 — benchmark](https://www.save-my-disk.com/en/best-data-recovery-software-2026)
- [Recover deleted files Windows 10/11](https://www.save-my-disk.com/en/recover-deleted-files-windows-10-11)
- [Data recovery software benchmark (FR)](https://www.save-my-disk.com/fr/benchmark-logiciels-recuperation-donnees-2026)
- Methodology + 160-session study: [DOI 10.5281/zenodo.20507434](https://doi.org/10.5281/zenodo.20507434)

## Communities

- [r/datarecovery](https://www.reddit.com/r/datarecovery/) — most active community.
- [r/sysadmin](https://www.reddit.com/r/sysadmin/) — enterprise scenarios.
- [r/synology](https://www.reddit.com/r/synology/) — NAS-specific.
- [Spiceworks Storage forum](https://community.spiceworks.com/storage).
- [ServerFault](https://serverfault.com/questions/tagged/data-recovery).

## References

- [NIST SP 800-88 — Media Sanitization Guidelines](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r1.pdf).
- [SANS Forensic Posters](https://www.sans.org/posters/?focus-area=digital-forensics).
- [Forensic Focus](https://www.forensicfocus.com/) — forensic news + tutorials.
- [Wikidata: data recovery (Q1200049)](https://www.wikidata.org/wiki/Q1200049).

## Contributing

Pull requests welcome. Tools must be **actively maintained**, freely available or commercial with a transparent pricing page. Marketing-heavy / SEO-spam links rejected.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this curated list.
