# stab

a tiny POSIX shell crypttab/fstab "replacement"

this was written primarily for my distro [Basix Linux](https://basixlinux.org/), but is pretty agnostic as to where it runs.

the motivation behind this was avoiding an awk parser or otherwise for crypttab, and i had decided both fstab and crypttab functions could be covered by one thing, in one spot, and could be configured consistently

this is *small*. as of the time of writing, this `cloc`s in at 63 lines of shell and 44 lines of comments.

# Dependencies

* any POSIX-capable shell
* A handful of basic utilities such as `findfs` or `blkid`, and a set of coreutils in general
* sometimes `util-linux` (read below)
* cryptsetup if you intend on mounting LUKS devices

# Usage

by default, stab will look for "mountfiles" in /etc/mnt.d

these "mountfiles" are just POSIX shell scripts that are sourced to set variables.

given these files are executed as root, stab will refuse to run files that aren't writable only to root (shell injection would be a problem otherwise)

an example of this directory structure could be something like:

```
/etc/mnt.d
├── 10-swap
├── 20-secondssd
└── 30-hdd
```

where they are run in the order they come in (note the 10/20/30 at the start of the files)

## Options

every option is optional, anything unset by a file is empty, values are never inherited from the environment:

* `dev` - what to mount, a path like `/dev/sda2`, `UUID=`, `LABEL=`, `PARTUUID=`, `PARTLABEL=`, or a source like `tmpfs`, `proc`, `or host:/export`
* `dir` - where to mount it, created if it doesn't exist. if this isn't specified, nothing will be mounted.
* `type` - filesystem type passed to `mount`, leave it out to let `mount` detect it. `swap` means run `swapon` instead of mounting something.
* `opts` - mount options passed to `mount`, e.g. `noatime,nodev`
* `fsck` - set to run `fsck -p` prior to mounting, if it reports errors it couldnt fix, the device will not be mounted.
* `luks` - LUKS device to unlock first, same formats as `dev`
* `luks_name` - name for the unlocked device under `/dev/mapper`, defaults to the mountfile name
* `luks_key` - keyfile, without it `cryptsetup` will prompt for the passphrase
* `luks_header` - detached LUKS header file
* `luks_discard` - set to allow TRIM, off by default due to privacy concerns
* `swap_pri` - swap priority passed to `swapon`, only used with `type=swap`

## Examples

an encrypted fs unlocked with a key with TRIM enabled:

```
luks=UUID=1234abcd-...
luks_key=/root/home.key
luks_discard=1
dir=/home
type=xfs
```

an encrypted fs with a typed passphrase and fixed name:

```
luks=PARTLABEL=vault
luks_name=vault
dir=/vault
```

swap:

```
dev=LABEL=swap
type=swap
```

tmpfs:

```
dev=tmpfs
dir=/tmp
type=tmpfs
opts=mode=1777,size=2G
```

a bind mount:

```
dev=/data/www
dir=/srv/www
opts=bind
```

a bit more complex, 8GB of zram with lz4 compression and a priority of 100:

```
z=/sys/block/zram0
[ -e "$z" ] || modprobe zram || return 1
[ "$(cat "${z}/disksize")" = 0 ] && {
    printf '%s\n' 'lz4' > "${z}/comp_algorithm" 2>/dev/null
    printf '%s\n' '8G' > "${z}/disksize" || return 1
    mkswap /dev/zram0 >/dev/null || return 1
}
dev=/dev/zram0
type=swap
swap_pri=100
```

since these are just POSIX shell scripts, we get to "abuse" that a little bit.

# Notes

the root filesystem isn't and shouldn't be handled here, your initramfs or init system or kernel or whatever should mount it

`UUID=/LABEL=` lookups use `findfs` or `blkid` (util-linux, busybox, or toybox), `PARTUUID=` and `PARTLABEL=` need util-linux

mounts with spaces in their path aren't recognized as already mounted so a second run will attempt to mount them again, this is harmless and it's reported as a failure

swap isn't checked first, a second run will just error

nothing is unmounted or locked at shutdown (your init should do this)

this script was very much inspired by [tinyramfs](https://github.com/illiliti/tinyramfs)
