# noafs, pm-tui and pm-apt — English-interface snapshot

This English snapshot contains the current `noafs`, `pm-tui` and `pm-apt`
with English user-interface strings. The code and the manifest format are
unchanged; only the visible UI text was translated.

---

## Dependencies

The tools are plain shell scripts, but they are not dependency-free. The
list below is the practical minimum for a Debian Dog / Debian live system.
Package names are Debian names; equivalents from other distributions can be
substituted.

### Kernel and filesystem requirements

- Linux kernel with mount namespaces (`CONFIG_NAMESPACES`);
- `overlayfs` support;
- loop device support (`CONFIG_BLK_DEV_LOOP`);
- squashfs support for `.squashfs` / `.sb` images;
- root privileges, or `sudo` / `pkexec` for privilege escalation.

`noafs` does not require user namespaces when it is started as root. It
also does not require bubblewrap.

### Required by `noafs`

| Debian package | Commands / purpose |
|---|---|
| `util-linux` | `unshare`, `nsenter`, `mount`, `umount`, `mountpoint`, `flock` |
| `coreutils` | `realpath`, `readlink`, `stat`, `mkdir`, `rm`, `rmdir`, `mv`, `chmod`, `chown`, `cmp`, `cut`, `env` |
| `gawk` or `mawk` | parsing the registry, journals, manifests and autoload list |
| `grep`, `sed` | filtering and small text transformations |
| `sudo` or `pkexec` | optional privilege escalation when not already root |

The kernel must provide working `mount --bind`, loop mounts and overlay
mounts. A module image is mounted read-only; writes go to the ephemeral
overlay upper layer inside the namespace.

### Required by `pm-apt`

| Debian package | Commands / purpose |
|---|---|
| `apt` | `apt-cache`, `apt-get`, dependency resolution and package download |
| `dpkg` | `dpkg-deb -x`, `dpkg-query` |
| `squashfs-tools` | `mksquashfs` |
| `coreutils` | `realpath`, `readlink`, `mkdir`, `rm`, `mv`, `ln`, `sort`, `comm`, `tr`, `du` |
| `findutils` | `xargs` |
| `gawk` or `mawk` | `.desktop` parsing and manifest generation |
| `grep`, `sed` | runtime / wrapper detection and normalisation |
| `util-linux` | `flock` |
| `sudo` or `pkexec` | optional privilege escalation when not already root |

`pm-apt` also needs network access to the configured apt repositories.
Maintainer scripts are not executed, so `dpkg` is used only for unpacking
and querying, not for configuring packages.

### Required by `pm-tui`

| Debian package | Commands / purpose |
|---|---|
| `fzf` | interactive module, package, desktop and compression selection |
| `util-linux` | `setsid`, `flock` |
| `coreutils` | `mktemp`, `realpath`, `sort`, `tr`, `head`, `sed` |
| `gawk` or `mawk` | menu parsing, desktop parsing and manifest lookups |
| `grep` | bridge header detection |
| `noafs` | required runtime backend |
| `pm-apt` | required only for creating new modules |

Optional `pm-tui` helpers:

| Debian package | Command | Purpose |
|---|---|---|
| `desktop-file-utils` | `update-desktop-database` | refresh the application menu after exporting/removing `.desktop` files |
| `xdg-utils` | `xdg-mime` | register MIME associations for exported desktop entries |
| `libnotify-bin` | `notify-send` | desktop notification after deleting a module |
| `apt` | `apt-cache pkgnames` | full package list in the fzf picker; without it `pm-tui` falls back to manual package input |

### Optional companion `run-as-puppy`

`run-as-puppy` is included in this directory as an optional companion. It is
the launcher used by the current Debian Dog setup for unprivileged GUI
applications.

The copy here is **modified relative to the stock Debian Dog launcher**: the
final privilege drop uses `setpriv` with ambient capabilities instead of
`sudo -u puppy`. Applications keep uid `puppy`, so files they create remain
puppy-owned, but they may read and write root-owned paths across the live
system. This is a deliberate policy choice and a security trade-off, not a
requirement of `noafs`.

| Debian package | Commands / purpose |
|---|---|
| `bash` | launcher script |
| `sudo` | starting the per-user session D-Bus and initial privilege drop |
| `util-linux` | `unshare`, `setpriv`, `mount`, `flock` |
| `dbus-daemon` | private session bus for the target user |
| `coreutils` | `install`, `stat`, `realpath`, `id`, `cut`, `chmod`, `chgrp` |
| `x11-xserver-utils` | `xhost` (optional, for X11 access) |
| `libc-bin` | `getent`, used to find the target home directory |

For audio and display bridging it also relies on the host sockets:

```text
$XDG_RUNTIME_DIR/pulse/native
$XDG_RUNTIME_DIR/pipewire-0
$XDG_RUNTIME_DIR/wayland-0
```

The capability-based filesystem access used by the current launcher
(`cap_dac_override`, `cap_dac_read_search`, `cap_fowner`) requires a kernel
with ambient capability support and a `setpriv` implementation that
supports `--ambient-caps`.

### Quick Debian install example

On a Debian-based system the core set can be installed approximately with:

```sh
apt-get install \
    util-linux coreutils gawk grep sed findutils \
    squashfs-tools apt dpkg fzf \
    desktop-file-utils xdg-utils libnotify-bin
```

The exact package names and availability depend on the Debian Dog / Puppy
derivative and its repository.

---

## 1. What this is

This is a small module system for a Debian Dog style live system:

- `pm-apt` builds a compressed module (`.squashfs` / `.sb`) from Debian
  packages without installing them into the live system.
- `noafs` mounts that module and projects it into a private mount
  namespace. Applications can then run with the module visible while the
  host root stays untouched.
- `pm-tui` is an `fzf` frontend: select a package, build a module, mount
  it, launch it, export a desktop entry or CLI wrapper, manage autoload,
  and delete modules.
- `.noafs-bridge` is a flat manifest generated inside the module. It tells
  `noafs` and `pm-tui` exactly which commands, desktop files and runtime
  environment the module provides, so neither program has to guess.

The design is intentionally conservative: POSIX shell where possible,
small state, strict cleanup, deterministic behaviour, no hidden mounts and
no global symlink farms.

---

## 2. Files in this directory

```text
noafs         layered module projection tool
pm-tui        fzf frontend / launcher / module manager
pm-apt        Debian package -> squashfs module builder
run-as-puppy  optional unprivileged GUI launcher (modified)
README.md     this document
SHA256SUMS    checksums of the four scripts
```

They are copies of the current working scripts with English UI text.

### Installation

The three main tools **must be installed into `/usr/local/bin`**. This is
the default path expected by `pm-tui` for `noafs` and `pm-apt`, and the
generated desktop/CLI launchers reference stable absolute paths:

```text
/usr/local/bin/noafs
/usr/local/bin/pm-tui
/usr/local/bin/pm-apt
```

The optional launcher, if used, should also be installed there because
`pm-tui` expects it at `/usr/local/bin/run-as-puppy` by default:

```text
/usr/local/bin/run-as-puppy
```

Install command:

```sh
install -m 0755 noafs pm-tui pm-apt run-as-puppy /usr/local/bin/
```

If `run-as-puppy` is not needed, install only the three main tools:

```sh
install -m 0755 noafs pm-tui pm-apt /usr/local/bin/
```

Review the code first. These tools perform mounts, create namespaces and
run applications; they are not a sandbox for hostile code.

---

## 3. Why not just use plain `mount --bind` or symlinks?

On a live Debian Dog system, the tempting simple approach is:

- mount a module over `/usr`, `/opt`, etc. directly in the host namespace;
- or create a pile of symlinks from host paths into the module tree.

Both approaches look simple, but they become fragile very quickly.

### Plain host `mount --bind`

A direct bind mount over `/usr` changes the view for **every** process on
the system, not just the application being launched. Problems include:

- two modules that both provide `/usr` cannot be active independently;
- a module can hide host libraries or tools that the rest of the session
  still needs;
- unmount order becomes critical, and a busy mount can leave the system in
  a partially modified state;
- cleanup after a crash is manual and error-prone;
- a failed mount can leave the host tree half-projected;
- it is difficult to run an old and a new version of the same package side
  by side;
- it encourages broad host mounts that are hard to reason about.

`noafs` still uses `mount --bind` internally, but **inside a private mount
namespace**. The host namespace is not changed by ordinary module
projection. Each module gets its own namespace and can be removed
independently.

### Host-level symlinks

Squashed Debian packages contain absolute and relative symlinks:

```text
/usr/bin/tuxguitar -> ../share/tuxguitar/bin/tuxguitar.sh
/usr/bin/java      -> /usr/lib/jvm/default-java/bin/java
```

Copying or recreating those links on the host creates several issues:

- absolute targets point at host paths, not at module paths;
- relative targets depend on the exact directory layout;
- links collide between modules and with the live system;
- package managers and update tools do not understand the link farm;
- a removed module leaves dangling links;
- link chains are hard to validate and easy to break;
- symlink-based bridges do not merge a module subtree with the host
  subtree; they replace individual paths.

Inside a namespace the module keeps its original filesystem layout. The
kernel resolves absolute and relative symlinks exactly as the package
intended, because the module's `/usr`, `/opt`, `/lib` and so on are the
real roots visible to that namespace.

### The noafs approach

`noafs` combines the useful parts:

- a read-only squashfs or a plain directory is the module source;
- the source is visible in a private mount namespace;
- top-level module entries are projected with `mount --bind` or a single
  `overlayfs` merge;
- existing host directories are merged, not blindly replaced;
- the namespace is anchored by a keeper process;
- `noafs enter` runs a command inside that namespace;
- `noafs drop` performs strict reverse cleanup, with no lazy or forced
  unmounts;
- host shortcuts are small wrappers or `.desktop` files, not system-wide
  mounts.

This is a better fit for Debian Dog because modules are expected to be
optional, removable, stackable and independent, while the live root must
remain usable.

---

## 4. The mounting mechanism in detail

### 4.1 Source

`noafs apply SOURCE [NAME]` accepts:

- a `.squashfs` / `.sb` image, mounted read-only with `mount -o loop,ro`;
- a plain directory, used directly.

The module tree always has normal absolute paths inside the namespace:
`/usr/bin/foo`, `/opt/app/bin/app`, `/usr/share/applications/app.desktop`.

### 4.2 Private namespace

`apply` starts a private mount namespace with:

```sh
unshare --mount --propagation private noafs __apply ...
```

Inside it, `mount --make-rprivate /` prevents mount events from leaking to
the host. The namespace lives as long as its keeper process.

### 4.3 Top-level projection

For every top-level entry of the module (`usr`, `opt`, `etc`, ...):

- if the target directory does not exist on the host, one bind mount is
  enough;
- if the target exists, `overlayfs` merges the module over the live
  directory:

```text
lowerdir=module-dir:host-dir
upperdir=<ephemeral upper>
workdir=<ephemeral work>
```

The upper layer is temporary. Module files appear, host files remain
visible, and writes made inside the namespace do not modify the module
image. This is why an application can see both its module libraries and
the rest of the live system.

`proc`, `sys`, `dev` and `run` are deliberately never projected.

### 4.4 Namespace keeper and `enter`

A small keeper process holds the namespace. `noafs enter NAME -- CMD`
uses `nsenter` to enter that namespace and execute the command there. The
caller does not need to keep a shell open or manually manage mounts.

The keeper records its PID, start time and namespace inode in a registry.
If the namespace survives longer than the keeper, `noafs` can still find a
live process by namespace inode.

### 4.5 Strict drop

`drop`:

- removes the module namespace and its state directory;
- refuses to tear down a busy projection;
- terminates orphan helper processes in the module namespace;
- stops the keeper and lets the kernel tear the namespace down;
- never uses `umount -l` or `umount -f`.

A busy module returns a distinct exit code and keeps its journal, so the
same `drop` can be retried later.

### 4.6 Bridge manifest

`pm-apt` writes `.noafs-bridge` into the module root. It is a flat TSV file:

```text
cli<TAB>NAME<TAB>/absolute/path
desktop<TAB>FILE.desktop<TAB>/absolute/path
env<TAB>VAR<TAB>/absolute/value
```

Example:

```text
cli	tuxguitar	/usr/share/tuxguitar/bin/tuxguitar.sh
desktop	tuxguitar.desktop	/usr/share/applications/tuxguitar.desktop
env	JAVA_HOME	/usr/lib/jvm/default-java
env	PATH_PREPEND	/usr/lib/jvm/default-java/bin
```

All paths are inside the module namespace. Host paths such as the build
directory, `/tmp` or `/mnt/live` are never written. `noafs bridges NAME`
validates the file and prints its records.

`noafs enter` applies the `env` records before starting the command.
`noafs expose` creates host wrappers from `cli` records. `pm-tui` uses
`desktop` and `cli` records instead of guessing the main `.desktop` or the
main executable.

### 4.7 Host exposure without global mounts

The host does not need a permanent mount of the module. Instead:

- `noafs expose NAME [DIR]` writes tiny wrappers that call
  `noafs enter NAME -- /real/path`;
- `pm-tui` writes `.desktop` launchers whose `Exec` calls
  `pm-tui --run NAME`;
- `pm-tui` can also write CLI wrappers that call `pm-tui --enter`.

Bridges do **not** mount the module by themselves. If the module was
explicitly unmounted, `pm-tui --run` and `pm-tui --enter` exit with
`module is not mounted` (status 2) instead of silently applying it again.
Mount the module explicitly from the TUI or with `noafs apply`.

The `pm-tui` Unmount action and its idle auto-drop remove the generated
`.desktop` and CLI bridges after a successful drop. A direct `noafs drop`
only removes the projection; host launchers created earlier remain, but
they are inactive.

The module tree stays isolated; only small host files are created.

### 4.8 Optional unprivileged GUI launch

For GUI applications, a companion launcher such as `run-as-puppy` can
drop privileges to a normal user while keeping the module namespace,
session D-Bus, X11/Wayland and audio sockets working. That is a separate
policy layer. The copy included in this directory grants filesystem
override capabilities (`cap_dac_override`, `cap_dac_read_search`,
`cap_fowner`) so unprivileged applications can read and write root-owned
files. That choice is a security trade-off and should be documented by
whoever deploys it.

`noafs` itself does not require bubblewrap. It uses `unshare`, `mount` and
`nsenter`. Bubblewrap is a different isolation engine; it unconditionally
sets `no_new_privs`, which can break `fusermount` and setuid helpers used by
AppImages and Chromium-based applications. A plain mount namespace keeps
those helpers usable.

---

## 5. Components

### 5.1 `pm-apt`

- resolves dependencies with `apt-cache depends`;
- skips packages already installed on the live system;
- downloads only missing `.deb` files with `apt-get download`;
- unpacks them with `dpkg-deb -x` (no maintainer scripts, no dpkg database
  inside the module);
- materialises the common Java alternative (`/usr/bin/java`);
- scans `.desktop` files, CLI entry points and runtime directories;
- writes `.noafs-bridge` deterministically (`LC_ALL=C sort -u`);
- optionally strips fonts/locales/doc/man;
- packs the result with `mksquashfs`.

`--no-bridge` disables manifest generation.

### 5.2 `noafs`

Main commands:

```text
noafs apply SOURCE [NAME]
noafs enter NAME -- CMD...
noafs drop NAME | --all
noafs status
noafs list
noafs path NAME
noafs expose NAME [DIR]
noafs bridges NAME
noafs autoload
noafs autoload-add SOURCE [NAME]
noafs autoload-remove NAME|SOURCE
noafs autoload-list
```

State lives under `/run/noafs`:

```text
registry                 NAME<TAB>SOURCE<TAB>PID<TAB>START<TAB>NS_INODE
<NAME>/src               loop mount of a squashfs
<NAME>/mounts.list       SRC<TAB>TARGET<TAB>CREATED journal
<NAME>/is_loop           1 when the source is a loop mount
<NAME>/keeper.pid        namespace keeper
<NAME>/app.lock          shared by running applications
global.lock              serialises apply/drop
```

### 5.3 `pm-tui`

- lists modules from `~/modules` (or `PMPLUG_MODULE_DIR`);
- builds modules from apt with an `fzf` package selector;
- mounts, launches, exports and deletes modules;
- manages the persistent autoload list and the XDG autostart entry;
- refreshes active projections after updating `noafs` or `pm-tui`;
- `Alt+D` unmounts a selected module, removes generated host bridges and
  deletes the module file from the module directory;
- sends a desktop notification after a successful deletion.

It works with the bridge manifest when present and falls back to the old
layout heuristics for older modules.

---

## 6. Why this approach suits Debian Dog

Debian Dog / Puppy-style systems often:

- boot from a live or frugal installation;
- keep the base system read-only or reset at boot;
- use squashfs modules for optional software;
- run as root or a mix of root and unprivileged GUI users;
- avoid permanent package installation into the base system;
- need to keep the host root usable while a module is active.

The `noafs` model fits those constraints:

- modules are removable images, not installed packages;
- each module gets an independent view;
- the host root is not globally rewritten;
- a failed or busy module can be retried or dropped without reinstalling;
- GUI and CLI entry points are generated explicitly from a manifest;
- multiple modules can be present without fighting over host paths;
- old modules still work through fallback logic.

---

## 7. Advantages

- **Isolation by default.** Ordinary module projection does not change the
  host namespace.
- **Reversible.** `drop` removes the namespace and journals; busy modules
  are not forcibly torn down.
- **Read-only modules.** The squashfs image is never modified; ephemeral
  upper layers absorb writes.
- **Correct symlinks.** Absolute and relative package links resolve inside
  the namespace, not on the host.
- **Merged trees.** Overlayfs merges an existing directory instead of
  hiding the whole host subtree.
- **Deterministic bridges.** `.noafs-bridge` removes guessing for GUI
  launchers, CLI wrappers, Java, Python and custom `/opt` runtimes.
- **Small state.** A registry, a few state files and small host wrappers.
- **No global mount pollution.** No permanent bind mount over `/usr`.
- **Good live-system behaviour.** Modules can be added, removed and
  autoloaded without repacking the base.
- **Compatibility.** Modules without `.noafs-bridge` still use the old
  fallback path.

---

## 8. Difficulties and limitations

- **Root privileges are required** for mount namespaces and binding. This
  is not a rootless design.
- **Kernel and filesystem support** are required: mount namespaces,
  overlayfs, loop mounts and squashfs.
- **Overlayfs restrictions** apply. Paths containing `:` or `,` cannot be
  used as overlay lower/upper directories; the code rejects such sources.
- **Not a security sandbox for hostile code.** It isolates filesystem
  views and mounts, not arbitrary malicious processes. Applications run
  inside the namespace with the privileges they are given.
- **GUI integration needs help.** D-Bus, X11, Wayland, PulseAudio and
  PipeWire sockets are outside the module namespace and must be bridged by
  a launcher such as `run-as-puppy`.
- **Unprivileged GUI users need a policy decision.** If applications are
  dropped to a normal user, they cannot edit root-owned files unless the
  deployment grants capabilities, ACLs or another mechanism. That is a
  deliberate security trade-off.
- **Busy modules cannot be dropped.** This is intentional; the module
  stays mounted until the application exits.
- **Legacy modules.** Modules built before the manifest format do not have
  `.noafs-bridge`; they still use heuristics and may pick the wrong
  `.desktop` or command.
- **Desktop caches.** After exporting or deleting a `.desktop` file, the
  menu may need `update-desktop-database`, a panel refresh or a new login
  session.
- **Package drift.** Rebuilding a module from apt may pull newer versions
  and different dependencies. Keep the old module until the new one has
  been tested.
- **Mount namespace lifetime.** The keeper process must stay alive; the
  registry records its start time and namespace inode to detect stale
  entries.
- **Bridge cleanup is best-effort.** Deleting a module removes host files
  only when they carry the tool's own bridge header or match the generated
  desktop pattern. User-created files are not removed.

---

## 9. Typical workflows

### Build and mount a module

```sh
pm-apt --name geany -- geany
noafs apply /root/modules/geany.squashfs geany
noafs bridges geany
```

### Run a command inside the module

```sh
noafs enter geany -- geany
```

### Expose CLI commands on the host

```sh
noafs expose geany ~/.local/bin-noafs
```

### Export a desktop entry and CLI wrappers

```sh
pm-tui --export geany
```

### Autoload at session start

```sh
noafs autoload-add /root/modules/geany.squashfs geany
```

### Remove a module

In the TUI, select the module and press `Alt+D`. This drops it if mounted,
removes generated bridges and deletes the module file. The same operations
can be done manually with `noafs drop` and `rm`.

---

## 10. The manifest contract

`pm-apt` writes only normalised, sorted records:

```text
cli<TAB>NAME<TAB>/path
desktop<TAB>FILE.desktop<TAB>/path
env<TAB>VAR<TAB>/value
```

Rules:

- paths must be absolute and stay inside the module root;
- `..` and `.` are collapsed lexically; escaping above `/` is rejected;
- names must not contain `/`, whitespace or unsafe characters;
- values must not contain whitespace or glob characters;
- `cli` targets must exist and be executable;
- `desktop` targets must be regular files;
- `JAVA_HOME`, `PYTHONPATH`, `LD_LIBRARY_PATH` and `PATH_PREPEND` must point
  to existing directories;
- comments (`#...`) and empty lines are ignored by readers;
- the generator writes a plain sorted list, without comments.

`noafs bridges NAME` performs validation. `noafs enter` applies `env`
records. `noafs expose` uses `cli`. `pm-tui` uses `desktop` and `cli`.

---

## 11. Security notes

- `noafs` projects modules into a private mount namespace, but the
  application itself still runs with whatever UID/capabilities the launcher
  gives it.
- Running applications as root gives them full system access by design.
- Running them as an unprivileged user is safer, but then they cannot edit
  root-owned files unless capabilities or ACLs are granted.
- Granting `cap_dac_override`, `cap_dac_read_search` and `cap_fowner` to an
  unprivileged launcher effectively makes that launcher root-equivalent for
  filesystem access. Use that only on systems where this is the intended
  policy.
- This project does not try to be a hardened sandbox. It is a transparent
  module and namespace manager for a live system.

---

## 12. Reuse

If you maintain a Debian Dog derivative, a Puppy remaster, a module
repository or a related tool, feel free to reuse the ideas, rename the
commands, rewrite the shell code, adapt the manifest or integrate it with
your own launcher.
