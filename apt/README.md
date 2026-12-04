# Voice OS updates

This is the signed ARM64 package archive for Voice OS. The Voice OS menu includes **Settings → Software Updates**. The operating system gets Debian and Chromium packages from Debian and Voice OS packages from this archive.

The release verification key fingerprint is `3348 1C6C 92F9 0C7F 9C9C 3D5D E435 DCBF C1BC 3120`. The ISO already includes the verification key. The public feed contains only update files and the public key.

## Publishing another release

The installer contains the matching build sources, including `vm/release/publish.py`. On the owner's trusted release machine, use GnuPG to import the private passphrase-protected publisher key. Keep the private key and passphrase outside this repository. Build the changed components with higher Debian package versions. From a checkout that contains the complete existing archive, run the publisher with `--repo apt`, `--fingerprint 33481C6C92F90C7F9C9C3D5DE435DCBFC1BC3120`, `--valid-days 60`, and the paths to new packages. Commit the resulting public archive changes together after testing.

To renew metadata without changing any package, run the same publisher on the existing archive with no new package paths. The signed release lists its deadline in `Valid-Until`. The initial release expires on 2 February 2027 at 20:41 UTC. Renew before that date. Superseded package bytes can still be used by an installation that checked shortly before a release.
