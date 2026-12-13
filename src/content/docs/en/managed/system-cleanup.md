---
title: Gentoo Linux Maintenance and Cleanup
kind: guide
scope: general
status: current
last_verified: null
verified_on: []
---

If a build ran out of space, first identify the full filesystem. Cleaning your
home directory will not help a full `tmpfs` or ESP. If you have enough space,
regular updates and a review of the Portage plan are usually sufficient.
Do a deeper review after changing your desktop, profile or application selection.

Use only the relevant steps, one at a time. Before deleting anything, check that
you can restore data and configuration from an independent copy. A snapshot on
the same disk is not a backup. Replace `category/package`, versions, paths and
IDs with your own. `equery` and `eclean` require `app-portage/gentoolkit`.

## Regular maintenance

### Where space is running out

```bash
df -h / /var/tmp /boot "$HOME"
df -i / /var/tmp "$HOME"
doas du -xh --max-depth=1 /var
ncdu -x -r -r "$HOME"
```

`df -h` shows the available space on the filesystem for each path. Include the
actual ESP and build directory. On filesystems with a fixed inode count, check
`df -i`: many small files can exhaust inodes before blocks.

`du` totals allocated blocks by top-level directory; repeat for the largest one.
Browse directories with `ncdu` (`sys-fs/ncdu-bin`); specifying `-r` twice
disables deletion and shell access. `-x` limits traversal to one filesystem, so
inspect separate mounts individually. Watch for permission errors. Repeat the
measurement **for the same path** after each step.

### Updates and dependencies

Once you have enough free space, sync repositories and read Gentoo news as
described in the [Portage guide](../portage/). Then preview the plan:

```bash
doas emerge --pretend --verbose --update --deep --newuse @world
```

`--pretend` shows the plan without installing packages; `--verbose` includes USE
flags. `--update --deep` checks for updates throughout the dependency graph;
`--newuse` also accounts for changes in available flags. Investigate blockers,
skipped updates and slot changes. If the plan looks right, replace `--pretend`
with `--ask`, check the list before confirming and merge configuration updates
with `doas dispatch-conf`. Postpone cleanup if the update fails.

```bash
doas emerge --pretend --verbose --depclean --with-bdeps=y
```

Without arguments, `--depclean` finds installed packages outside the `@world`
graph. `--with-bdeps=y` explicitly includes build dependencies (the usual
depclean behavior). With `n`, tools needed only for rebuilding from source can
be marked for removal. Binary package installation and cleanup handle build
dependencies differently. Do not disable them just to shorten the installed list.

An empty list is fine. If you see a required application, a fallback kernel or
a tool used for manual builds, **stop** and review the sets below. Portage does
not know what local scripts depend on. Only for a reviewed list:

```bash
doas emerge --ask --depclean --with-bdeps=y
```

After an update or removal, if Portage reports preserved libraries, check
`emerge --pretend @preserved-rebuild`. If the plan is not empty, run
`doas emerge --ask @preserved-rebuild` to rebuild consumers of old libraries.
Do not delete the `.so` files yourself. Repeat the check until the plan is
empty; if a build fails, fix it first.

## Freeing disk space

### Sources and local binary packages

```bash
portageq envvar DISTDIR PKGDIR PORTAGE_TMPDIR CCACHE_DIR
doas eclean --pretend distfiles
doas eclean --pretend packages
```

First confirm the paths with `portageq` and measure each with `du -sh PATH`.
Both `eclean` checks are for **local** caches with no builds or downloads in
progress. Without `--deep`, available ebuilds guide file retention. A missing
ebuild does not mean you can download the source again or that you no longer
need a specific GPKG for rollback.

Save manually fetched archives, files no longer available upstream and known-good
builds outside the directories being cleaned. Check version, USE and `BUILD_ID`,
not just the name. If the list includes something you need, cancel or configure
exclusions in `/etc/eclean/distfiles.exclude` and `/etc/eclean/packages.exclude`
as described in `eclean(1)` and preview again. For the selected cache after review:

```bash
doas eclean --interactive distfiles
doas eclean --interactive packages
```

Confirm only expected removals. Repeat `--pretend` and measure again. The next
installation may require a download or full rebuild.

**Production binhost.** If `PKGDIR` serves clients, do not apply this procedure
to it. The builder's installed packages do not describe client needs. Keep a
consistent copy of the GPKGs and `Packages` index, accounting for different builds
of the same version, client needs and the rollback window. Do not delete anything
without an agreed retention policy. After maintenance, check that the index and
files are accessible and that the client selects the expected binpkgs in
`emerge --pretend --verbose category/package`. A source build instead of the
expected GPKG warrants checking the repository and, if necessary, restoring files
and index together. See the [builder](../../systems/gentoo-builder-01/) and
[workstation](../../systems/asus-b5402/system/boot-and-portage/) guides.

### ccache and build leftovers

For a large ccache, check the builder's directory, not your personal cache.
Example for `/var/tmp/ccache` as the cache owner:

```bash
ccache -d /var/tmp/ccache -s
ccache -d /var/tmp/ccache -p
```

`-d` selects the directory, `-s` shows statistics and `-p` shows settings.
Compare `max_size` and `max_files` with the Portage environment. Normally ccache
enforces limits automatically. To apply the verified limits now,
`ccache -d /var/tmp/ccache -c` evicts less recently used entries without a
preview. Repeat `-s`; cache misses will slow down future builds. No full reset
is necessary.

After a failure, check `PORTAGE_TMPDIR` and overrides in `/etc/portage/package.env`
and `/etc/portage/env/`. For the default path start with `doas du -xh --max-depth=2 /var/tmp/portage`.
Check that the build has ended, you will not resume it, and you have saved
`temp/build.log` and manual changes. For one known version with an available ebuild:

```bash
doas ebuild /path/to/repo/category/package/package-1.2.3.ebuild clean
```

`clean` removes that build's working directory, including unpacked sources and
the temporary install image. Recheck the path and size. If the mapping is
unclear, leave the directory alone; do not clear all of `/var/tmp`.

### systemd journal

```bash
doas journalctl --disk-usage
doas journalctl --list-boots
```

Compare usage and available history with your diagnostic needs. If older logs
are already backed up or unnecessary, here is a one-off cleanup with a 30-day
threshold:

```bash
doas journalctl --rotate --vacuum-time=30d
```

`--rotate` archives active files; `--vacuum-time` deletes entire old archived
files, not individual entries. There is no preview. Repeat both checks: total
usage also includes active files. Deleted history is only available from a
backup. For sustained growth, identify the source of messages and review
`/etc/systemd/journald.conf` and `/etc/systemd/journald.conf.d/*.conf`:
`SystemMaxUse` limits persistent journals, `RuntimeMaxUse` limits journals in
`/run`, and `MaxRetentionSec` sets retention time. This does not govern separate
log files written by other services.

### Personal files, trash and duplicates

As your own user, check the default XDG paths (substitute any overrides).
Close applications before cleaning up.

```bash
du -sh ~/.cache ~/.config ~/.local/share ~/.local/state
find "$HOME/Downloads" -xdev -type f -size +1G -print
rmlint -T duplicates -o pretty "$HOME/Downloads"
```

- `find` lists regular files with a logical size over 1 GiB without crossing
  filesystems. Check allocated blocks with `du -h` for the individual file.
- `rmlint` looks only for duplicate files; `-o pretty` replaces default formats
  with terminal output without generating a script. Scan small directories and
  exclude backups, synced folders and snapshots. Compare a pair with
  `cmp -- file1 file2` (exit code 0 means identical bytes). The choice of
  “original” is a guess: check the purpose of both paths and references to them.
  Manually remove only a redundant copy, then repeat the search. Do not execute
  commands from the report.
- In `~/.cache`, select only regenerable data, preferably through application
  settings. Other directories can hold profiles, databases and projects.
  An uninstalled package does not prove they are abandoned. Check other installs,
  shared profiles and dotfile management. Back up the directory, temporarily
  rename it and test applications; put it back if settings are missing.
- Open Trash in the file manager, including on mounted drives, restore anything
  needed and permanently delete only reviewed items. Moving files to Trash alone
  does not free space on the same partition. Repeat `df`.

### Flatpak

Compare applications, runtimes and pinned refs in the relevant installation:

```bash
flatpak list --user --app --columns=application,runtime
flatpak list --user --runtime --all
flatpak pin --user
flatpak uninstall --user --unused
```

The last command offers to remove unused refs, including extensions; answer “no”
to preview. For the system installation repeat with `--system` instead of `--user`.
Do not remove pins just to clean up or add `--delete-data`. After confirming,
check the list again and launch applications. If you need a previous runtime,
install the exact ref from an available remote. More on
[EOL, pins and recovery](../../settings/flatpak/).

### Docker and Podman

Check the Docker context or Podman user: rootless and rootful storage differ.
For Docker:

```bash
docker system df -v
docker ps -a
docker volume ls
docker inspect --format '{{json .Mounts}}' CONTAINER_ID
docker diff CONTAINER_ID
```

`-v` details disk usage; `-a` includes stopped containers. Check mounts and
changes in the writable layer. For Podman, substitute `podman` for `docker`.
An unused volume might hold the only copy of a database. Save the data, launch
parameters and mappings between volumes and paths, including anonymous volumes.
Make sure you can obtain the image again.

Only for a selected stopped container and, separately, an unwanted tag:

```bash
docker container rm CONTAINER_ID
docker image rm --no-prune REPOSITORY:TAG
```

The equivalents are `podman rm CONTAINER_ID` and `podman rmi --no-prune REPOSITORY:TAG`.
There may be no confirmation. Removing a container destroys its writable layer;
without `-v`, volumes remain. `--no-prune` preserves untagged parent images.
Do not force removal. Repeat the inventory and check remaining services and
volumes. Removing a tag may free no space, particularly with shared layers.

### Btrfs and Snapper

If `du` and changes in free space disagree, inspect Btrfs itself:

```bash
doas btrfs filesystem usage /
doas btrfs filesystem du -s /var/cache
doas snapper list-configs
doas snapper -c root list
```

Select a path on the relevant filesystem and the actual configuration name
instead of `root`. `usage` shows data and metadata allocation and estimated free
space. `du -s` summarizes usage by path: `Exclusive` means unshared extents;
`Set shared` counts shared extents accounting for overlaps within the set.
This does not predict space reclaimed. With CoW, snapshots and reflink copies
can reference the same blocks; blocks remain allocated while referenced.
Even byte-for-byte duplicates do not necessarily use twice the space.

Check descriptions, pre/post pairs, retention policy and rollback points. For
candidate `123`, `doas snapper -c root status 123..0` shows differences from the
current state, not the space you would reclaim. Only for a reviewed, unnecessary
standalone snapshot, `doas snapper -c root delete --sync 123` removes the restore
point and requests filesystem synchronization. You cannot recover it without a
separate copy. Repeat `list`, `usage` and `df`; accounting may lag. See
[Btrfs](../../filesystem/btrfs-setup/) and [Snapper](../../filesystem/snapper-backups/).

## In-depth review

### What should stay in @world

```bash
cat /var/lib/portage/world
cat /var/lib/portage/world_sets
emerge --list-sets
equery list '*'
equery depends category/package
```

`world` contains direct selections and `world_sets` contains selected sets.
The sets file may not exist. `--list-sets` shows available sets, not just
selected ones. Read definitions in `/etc/portage/sets/` and check nested sets
and repeated entries. A short `world` does not mean applications are unnecessary:
`@world` also accounts for the profile, `@system` and selected sets.

`equery list '*'` lists all installed versions. Quotes prevent shell expansion of `*`.
`equery depends` helps identify reverse dependencies: a tool pulled in by a trial
application may still be needed by another program. Check the final decision
against the full Portage graph.

1. Save the original selection and copies of sets you edit. For a direct selection
   use `doas emerge --ask --deselect category/package`. This deselects the package
   without uninstalling it. For a set member, remove just its line from the
   definition, not the entire set.
2. Repeat the `@world` update plan and depclean preview. If you need the package
   independently, restore the set entry or select the installed package directly
   with `doas emerge --ask --noreplace category/package`.
3. If everything looks right, apply the reviewed depclean, not `--unmerge`, which
   does not protect reverse dependencies. Test remaining applications. If the
   package is already gone, restore the selection, reinstall from the saved build
   or an available ebuild and restore data from backup.

### Portage rules

After a profile change, version stabilization or bug fix, review files or
directories under `/etc/portage/`:

| Rule | What to check before removing it |
| --- | --- |
| `package.use` | Defaults, required features, dependency USE flags and GPKG compatibility |
| `package.accept_keywords` | Availability of a suitable stable version for the architecture and slot |
| `package.mask` | Whether the original issue is resolved and the fixed version builds and runs correctly |
| `package.license` | Whether selected versions and USE require acceptance, including on reinstall |

Search for a specific name with `grep -rFn -- 'category/package' /etc/portage/package.use`
and similarly in the other paths. Also check patterns, license groups, version
ranges, slots and overlays. A missing ebuild, an uninstalled package or an old
version is a reason to investigate, not to delete a rule. It may prevent a
regression, serve another set or allow a future rollback.

Back up the configuration. Compare `emerge --pretend --verbose category/package`
and the full `@world` plan before and after temporarily commenting out **one**
rule. For a source build, repeat the plan with `--usepkg=n --getbinpkg=n`.
Compare USE, version changes, blockers and binary package selection. An empty plan
does not prove a build issue is fixed or the application works. If you cannot
confirm the purpose and outcome, restore the line and recheck the plan.

### Kernels, modules and boot files

Proceed only after successfully booting the new kernel and checking a separate
working fallback. Prepare recovery media, access to the encrypted disk without
TPM and a copy of boot files outside the ESP. Example for dist-kernel and
systemd-boot with the ESP at `/boot`:

```bash
uname -r
equery list sys-kernel/gentoo-kernel
ls -1 /lib/modules
findmnt --mountpoint /boot
doas bootctl list
doas ls -lh /boot/EFI/Linux
```

Match the running release, package versions, module trees, boot entries and UKIs
(or kernels with initramfs). The release suffix may differ from the ebuild
version. Check external modules too. If the partition is not mounted as expected
or you cannot tell which image boots, stop. Keep **the running kernel, the one
selected for the next boot and the tested fallback** with all their files.

For a redundant Portage-managed version, specify the exact atom including revision:

```bash
doas emerge --pretend --verbose --depclean '=sys-kernel/gentoo-kernel-1.2.3'
```

With an argument, depclean checks that package for reverse dependencies instead
of listing all orphans. It does not know about your boot fallback. Only after
review, replace `--pretend` with `--ask`. Check installation hook messages and
repeat the inventory. For leftovers, check ownership with `equery belongs PATH`
and determine how the files were installed. Generated images normally have no
package owner. Use the mechanism that installed them; do not delete module trees
or UKIs based on age. Removing `sys-kernel/gentoo-sources` does not maintain a
manually installed kernel.

Before rebooting, verify both entries, files, modules and, with Secure Boot,
signatures. If anything is missing, restore the package and boot artifacts;
if boot fails, use the fallback. See [UKI setup](../../installation/systemd-uki-setup/)
and [Secure Boot and TPM](../../installation/secure-boot-tpm/).

## Final checks

Repeat the three Portage plans in the cheat sheet. Resolve any unexplained
blockers, removals or pending rebuilds of old library consumers. On systemd,
compare `systemctl --failed` with the baseline before maintenance. Launch affected
applications, test required features and check data access. Check free space on
the target filesystem. If something regresses, stop cleanup, undo the last change
and repeat the checks.

References: `emerge(1)`, `portage(5)`, `ebuild(1)`, `equery(1)`, `eclean(1)`,
`ccache(1)`, `rmlint(1)`, `flatpak-uninstall(1)`, `docker-container-rm(1)`,
`podman-rm(1)`, `btrfs-filesystem(8)`, `snapper(8)`, [ncdu](https://dev.yorhel.nl/ncdu/man),
[journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html).

## Regular maintenance cheat sheet

| When | What to check |
| --- | --- |
| Before and after maintenance | `df -h / /var/tmp /boot "$HOME"` |
| After syncing and reading news | `emerge --pretend --verbose --update --deep --newuse @world` |
| After updating and merging configuration | `emerge --pretend --verbose --depclean --with-bdeps=y` |
| After library changes | `emerge --pretend @preserved-rebuild` |
| When `/var` grows | `doas du -xh --max-depth=1 /var` and `doas journalctl --disk-usage` |
