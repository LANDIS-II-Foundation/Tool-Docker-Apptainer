# Working in this repository

This repository builds the LANDIS-II Docker and Apptainer images. Most images
install the core, libraries and extensions at the commits pinned in the `*.yaml`
files; the `Clean_Docker_*` images pin them in their Dockerfiles.

- Propose image changes here, as pull requests. Extend the existing images; add a
  new image flavour only once the maintainers have agreed to it.
- A pin may point at a commit in a fork (its `org:` is the fork's owner) while
  that change waits as a pull request upstream. Once upstream merges it, repoint
  the pin to the upstream commit and update the READMEs that describe it.
- The docs never cite a version that exists only in a fork.
- Keep the image the tests use current: pull or rebuild it before a test run, so
  a stale local copy does not decide the result.
- `scripts/update_csproj_*.sh`, which patch extensions' project files, and
  `EXT_DROP_SHADOWING_DLLS`, which deletes an extension's own copies of DLLs the
  image already builds, stay as a safeguard. An extension or library that still
  needs either does not build on Linux as it stands: fix it in that repository,
  with a pull request there, rather than adding a patch here.
- Merge one pull request at a time, and wait for its CI to pass before merging
  the next.
