<p align="center"><img src="https://raw.githubusercontent.com/go-filesystems/brand/main/social/go-filesystems.png" alt="go-filesystems" width="640"></p>

<h1 align="center">go-filesystems</h1>
<p align="center">Pure-Go filesystem drivers — read & write disk images, no cgo, no root.</p>
<p align="center"><a href="https://go-filesystems.github.io/docs/"><img src="https://img.shields.io/badge/docs-hugo-0A6E96?style=flat-square&logo=hugo&logoColor=white" alt="docs"></a> <img src="https://img.shields.io/badge/drivers-15-0079A8?style=flat-square" alt="drivers"> <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"> <img src="https://img.shields.io/badge/license-BSD--3--Clause-0A6E96?style=flat-square" alt="license"></p>

---

## What is this?

`go-filesystems` is a set of independent, dependency-free Go modules that read and
write on-disk filesystem images — one module per filesystem, all implementing
a small shared contract. No cgo, no root.

The contract lives in [`go-filesystems/interface`](https://github.com/go-filesystems/interface):

```go
// package filesystem
type Filesystem interface {
	Close() error
	ReadFile(path string) ([]byte, error)
	ListDir(path string) ([]DirEntry, error)
	Stat(path string) (Stat, error)
	WriteFile(path string, data []byte, perm os.FileMode) error
	ReadLink(path string) (string, error)
	MkDir(path string, perm os.FileMode) error
	DeleteFile(path string) error
	DeleteDir(path string) error
	Rename(oldPath, newPath string) error
}
```

## Filesystem drivers (15)

| | Module | Filesystem | On-disk format |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-apfs.png" width="34"> | [`apfs`](https://github.com/go-filesystems/apfs) | Apple File System. | Real APFS on-disk (kext-mountable), GPT-aware |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-btrfs.png" width="34"> | [`btrfs`](https://github.com/go-filesystems/btrfs) | Copy-on-write Linux fs; read-only subvolumes/snapshots. | Single-device, CRC32c (btrfs-progs ≥ 5.x) |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-exfat.png" width="34"> | [`exfat`](https://github.com/go-filesystems/exfat) | Extended FAT for large media. | exFAT |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-ext4.png" width="34"> | [`ext4`](https://github.com/go-filesystems/ext4) | Linux ext4 — extents, 64-bit, journaling, metadata_csum. | ext4 — extents, 64-bit, flex_bg, dir htree, metadata_csum (CRC32c) |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-fat32.png" width="34"> | [`fat32`](https://github.com/go-filesystems/fat32) | FAT with 32-bit allocation. | FAT32 |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-ffs.png" width="34"> | [`ffs`](https://github.com/go-filesystems/ffs) | NetBSD/OpenBSD Berkeley Fast File System. | FFSv1/FFSv2 (= UFS1/UFS2), re-export of `ufs` |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-hfsplus.png" width="34"> | [`hfsplus`](https://github.com/go-filesystems/hfsplus) | Apple HFS+ / HFSX (Mac OS Extended). | Big-endian catalog + extents-overflow B-trees |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-iso9660.png" width="34"> | [`iso9660`](https://github.com/go-filesystems/iso9660) | ISO 9660 / ECMA-119 optical-disc filesystem. | ISO 9660 / ECMA-119 + Rock Ridge (names/perms/symlinks) + Joliet (UCS-2 names) |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-ntfs.png" width="34"> | [`ntfs`](https://github.com/go-filesystems/ntfs) | Windows NT filesystem. | Minimal in-image blob model — NOT the real NTFS on-disk format; separate read-only real-NTFS reader |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-squashfs.png" width="34"> | [`squashfs`](https://github.com/go-filesystems/squashfs) | Compressed read-only archive filesystem. | SquashFS 4.0 read-only archive; gzip/xz/zstd/lzo/lz4 blocks + fragments |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-uefi.png" width="34"> | [`uefi`](https://github.com/go-filesystems/uefi) | EFI System Partition (FAT-based). | OVMF/EDK2 NvVar variable store; time-based authenticated writes |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-ufs.png" width="34"> | [`ufs`](https://github.com/go-filesystems/ufs) | Unix File System (BSD). | UFS2 (FreeBSD 14.x) read+write; UFS1 read; NetBSD/OpenBSD FFSv1/FFSv2 (via `ffs` alias module) |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-xfs.png" width="34"> | [`xfs`](https://github.com/go-filesystems/xfs) | High-performance journaling filesystem. | XFS v5 (CRC32c, ftype), reflink + quotas |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems-zfs.png" width="34"> | [`zfs`](https://github.com/go-filesystems/zfs) | Copy-on-write pooled storage filesystem. | Single pool, single-vdev writer; multi-vdev/RAID-Z read |
| <img src="https://raw.githubusercontent.com/go-filesystems/brand/main/avatar/go-filesystems.png" width="34"> | [`oci`](https://github.com/go-filesystems/oci) | Read-only OCI/Docker image filesystem. | Merged tar-layer overlay (whiteouts, opaque dirs, hardlinks) — image-as-filesystem, not an on-disk format |

Also in the org: [`detect`](https://github.com/go-filesystems/detect), a
`blkid`-style type prober and driver-opener registry that dispatches to the
drivers above (not an on-disk format, so it has no row here), and
[`cfb`](https://github.com/go-filesystems/cfb), a read-only reader of the
Microsoft Compound File Binary container (MS-CFB, OLE2: `.doc`, `.xls`, `.msg`,
`.msi`), which is deliberately not a `Filesystem`.

> More drivers are added over time. This table is the on-disk formats;
> the sections below carry the rest of the org, which it used to claim to
> cover and did not — nine repositories were named on no page at all.

## Archives, read as a filesystem (7)

Not on-disk formats, so they have no row above — but each one answers the same
`filesystem.Filesystem` contract, so anything that walks a disk image walks
these too.

| Module | What it reads |
|---|---|
| [`cab`](https://github.com/go-filesystems/cab) | Microsoft Cabinet (`.cab`) |
| [`rar`](https://github.com/go-filesystems/rar) | RAR, including multi-volume sets |
| [`rpm`](https://github.com/go-filesystems/rpm) | RPM packages — the lead, the signature and header regions, and the payload |
| [`sevenzip`](https://github.com/go-filesystems/sevenzip) | 7z, through `bodgit/sevenzip` — and it **writes** |
| [`warc`](https://github.com/go-filesystems/warc) | WARC, ISO 28500 — reader **and** writer |
| [`xar`](https://github.com/go-filesystems/xar) | XAR — the macOS `.pkg` installer: a gzip'd XML table of contents and a heap |
| [`unarchive`](https://github.com/go-filesystems/unarchive) | any of the above, sniffed from the bytes rather than the extension |

## A parser the modules share, and no filesystem (1)

| Module | What it parses |
|---|---|
| [`cpio`](https://github.com/go-filesystems/cpio) | cpio records — newc, crc, odc and the old binary variant, both byte orders |

It has no row in the section above on purpose. Two modules needed this parser
and needed different filesystems over it: [`unarchive`](https://github.com/go-filesystems/unarchive)
indexes into an `io.ReaderAt` it keeps open, [`rpm`](https://github.com/go-filesystems/rpm)
has the whole payload decompressed in memory. Sharing the filesystem would have
meant one of them taking the other's shape; sharing the parser costs neither
anything — and the parser is where the defects live.

## Serving one to something else (5)

The other direction: take any driver above and put it on a port, so a machine
that cannot link Go can still read the image.

| Module | Protocol |
|---|---|
| [`nfs`](https://github.com/go-filesystems/nfs) | NFSv3 — mountable on macOS, Linux and Windows |
| [`smb`](https://github.com/go-filesystems/smb) | SMB2 |
| [`sftp`](https://github.com/go-filesystems/sftp) | SFTP v3 — one TCP port, SSH keys, no client to install |
| [`webdav`](https://github.com/go-filesystems/webdav) | WebDAV over HTTP — browsable and mountable |
| [`s3`](https://github.com/go-filesystems/s3) | an S3-compatible object API |

## The same filesystem, in another process (1)

Not serving to a foreign client, but splitting one filesystem across two
processes so the one that touches the files need not be the one that talks to
the network. `Serve` answers requests against any driver above; `New` is that
driver at the other end of the connection, with the same optional interfaces
and the same errors — an errno comes back as itself, so
`errors.Is(err, fs.ErrNotExist)` answers as it did on the server.

[`go-fileshare/fileshare`](https://github.com/go-fileshare/fileshare) uses it to
serve a person's files **as that person**: a worker under their uid holds the
directory, behind a front that parses SMB, WebDAV or SFTP and holds no
privilege. Neither side trusts the other's bytes — every frame and every field
in it is bounded before anything is allocated for it.

| Module | What it does |
|---|---|
| [`remote`](https://github.com/go-filesystems/remote) | a `Filesystem` served over any `io.ReadWriteCloser` — a socketpair to a child, a pipe, a TCP connection |

## A host directory, as a filesystem (1)

Every driver above decodes a format out of an image. This one does not: it
hands each call to the host kernel, relative to one directory, so a server
from the section above can serve a plain directory with no image in the way.

| Module | What it does |
|---|---|
| [`osfs`](https://github.com/go-filesystems/osfs) | a host directory as a `Filesystem`, confined with [`os.Root`](https://pkg.go.dev/os#Root) |

## Making a read-only image writable (1)

| Module | What it does |
|---|---|
| [`overlay`](https://github.com/go-filesystems/overlay) | changes land in a spool, cheaply, and one rewrite happens when you say so |
| [`kerneljudge`](https://github.com/go-filesystems/kerneljudge) | the Linux kernel and the native `fsck` as the judge for go-filesystems drivers, run in a Tart VM |

## Moving bytes between two of them (1)

Copying a range out of one driver and into another normally means pulling it
through this process. When both ends are files of the host, it does not have
to: the kernel can be asked to do the copy and the bytes never arrive here.

| Module | What it does |
|---|---|
| [`inflight`](https://github.com/go-filesystems/inflight) | bounded, optionally ordered concurrent request dispatch shared by the NFS, SMB and SFTP servers: per-connection and server-wide caps taken before a request is read, in-order or any-order replies (v0.2.0 batches ready replies into one write), byte-range ordering, barriers |
| [`ssh`](https://github.com/go-filesystems/ssh) | a fork of `golang.org/x/crypto/ssh` that flushes once per channel `Write` instead of once per packet: 96 → 32 writes per MiB; same API, to be reported upstream; used by `sftp` v0.11.0 |
| [`hostcopy`](https://github.com/go-filesystems/hostcopy) | one call that becomes `copy_file_range(2)` when both files are the host's, and `ReadAt`/`WriteAt` when they are not |
| [`lockedfs`](https://github.com/go-filesystems/lockedfs) | serialises a driver behind one mutex without losing an optional capability (`Opener`, `Truncater`, `TimesReader`), and latches the first failed fsync |

## Trying one without installing anything (1)

| Module | What it does |
|---|---|
| [`playground`](https://github.com/go-filesystems/playground) | the drivers compiled to WebAssembly: open a disk image in the browser and walk it. The image is read in the page and **nothing is uploaded** — [try it](https://go-filesystems.github.io/playground/) |

## Support matrix

Read = open & inspect images · Write = mutate in place · Format = create a fresh image.
Per-driver details on the [docs site](https://go-filesystems.github.io/docs/drivers/).

| Module | Read | Write | Format | Label | Symlinks | Quota | Snapshots | Encryption | Platform |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|---|
| [`apfs`](https://github.com/go-filesystems/apfs) | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | macOS / iOS |
| [`btrfs`](https://github.com/go-filesystems/btrfs) | ✅ | ✅ | ✅ | ✅ | ✅ | ✕ | ✅ read-only | — | Linux |
| [`exfat`](https://github.com/go-filesystems/exfat) | ✅ | ✅ | ✅ | ✅ | ✕ | — | — | — | Windows / removable |
| [`ext4`](https://github.com/go-filesystems/ext4) | ✅ | ✅ | ✅ | ✅ | ✅ | ✕ | — | ✕ | Linux |
| [`fat32`](https://github.com/go-filesystems/fat32) | ✅ | ✅ | ✅ | ✅ | ✕ | — | — | — | cross-platform |
| [`ffs`](https://github.com/go-filesystems/ffs) | ✅ | ✅ | ✅ | — | ✅ | ✕ | ✕ | — | BSD |
| [`hfsplus`](https://github.com/go-filesystems/hfsplus) | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | macOS (legacy) |
| [`iso9660`](https://github.com/go-filesystems/iso9660) | ✅ | ✕ | ✕ | — | ✅ | — | — | — | cross-platform (optical) |
| [`ntfs`](https://github.com/go-filesystems/ntfs) | ✅ | ✅ | ✅ | ✅ | ✕ | — | — | — | Windows |
| [`squashfs`](https://github.com/go-filesystems/squashfs) | ✅ | ✕ | ✅ | — | ✅ | — | — | — | Linux |
| [`uefi`](https://github.com/go-filesystems/uefi) | ✅ | ✅ | ✅ | — | — | — | — | — | firmware (UEFI) |
| [`ufs`](https://github.com/go-filesystems/ufs) | ✅ | ✅ | ✅ | — | ✅ | ✕ | ✕ | — | BSD |
| [`xfs`](https://github.com/go-filesystems/xfs) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✕ | Linux |
| [`zfs`](https://github.com/go-filesystems/zfs) | ✅ | ✅ | ✅ | — | ✅ | ✕ | ✅ | ✅ read-only | illumos / BSD / Linux |
| [`oci`](https://github.com/go-filesystems/oci) | ✅ | ✕ | — | — | ✅ | — | — | — | any (image, not disk) |

**Legend:** ✅ supported by the driver · ✕ not yet implemented (the on-disk format has the feature) · — not applicable (the format has no such feature).
Read = open & inspect · Write = mutate in place · Format = create a fresh image · Label = volume label (`Labeller`). Quota / Snapshots / Encryption reflect what the **driver** implements today.

## Links

- 📖 Docs — <https://go-filesystems.github.io/docs/>
- 🌐 Site — <https://go-filesystems.github.io/>
- 🧩 Interface — <https://github.com/go-filesystems/interface>
- 🎨 Brand assets — <https://github.com/go-filesystems/brand>

---
<p align="center"><sub>Branding in <a href="https://github.com/go-filesystems/brand">go-filesystems/brand</a>.</sub></p>

