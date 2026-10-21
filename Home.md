# nextbsd-userland

Design notes for the NextBSD userland — launchd, accounts/directory service, the
single `/compat/linux` root, and the pieces that connect them. Per-feature tickets
live in the [nextbsd/nextbsd](https://github.com/nextbsd/nextbsd) meta repo; this
wiki holds the cross-cutting design that spans components.

## Design documents

- [Linux: user-aware chroot](Linux-users-in-chroot) — issue
  [#529](https://github.com/nextbsd/nextbsd/issues/529). Let a regular (non-root)
  user enter `/compat/linux` **as themselves**, landing in **their home** and reaching
  **their own data**, to run an AppImage / portable app. Directory-service NSS in the
  chroot + `/Local`/`/Network` mounts + unprivileged chroot.
- [The `nss_nextbsd` glibc NSS module](Linux-chroot-glibc-nss-module) — the in-chroot
  identity provider (a glibc port of `nss_directory_services`); the implementation
  blueprint for the NSS piece above.

## Epic plans

- [E2 Boot, init & console — completion plan](E2-Boot-Init-Console-Plan) — epic
  [nextbsd#435](https://github.com/nextbsd/nextbsd/issues/435): status, fixes, PR waves and open
  decisions for the remaining E2 tickets.

## Related

- The `/dev/ptmx` (new-pty inside the chroot) fix is designed in the
  [nextbsd-kernel wiki](https://github.com/nextbsd/nextbsd-kernel/wiki/Linux-pty-ptmx)
  (issue #530) — it makes *interactive* apps that allocate a pty work once a user is
  inside the root. It is adjacent to, and complementary with, the user-aware chroot.
