# flagman-template

A template repository for monitoring AUR packages with
[flagman](https://github.com/stiermid/flagman). Create a repository from this
template, configure your AUR account, and flagman runs on a schedule to flag
outdated packages you maintain plus any additional packages you list.

## Setup

1. Create a new repository from this template (or copy its files).
2. Add `AUR_USERNAME` and `AUR_PASSWORD` repository secrets under
   **Settings → Secrets and variables → Actions**.
3. Optionally add additional AUR packages you want to monitor to `packages.txt`,
   one per line.
4. Optionally add packages to exclude to `exceptions.txt`.
5. Adjust the schedule in `.github/workflows/flagman.yml` if needed.

Packages maintained by the account in `AUR_USERNAME` are discovered
automatically from the AUR; new or adopted packages require no repository
changes. Entries in `packages.txt` are added to those owned packages, and
`exceptions.txt` applies to both.

`packages.txt` and `exceptions.txt` support blank lines and comments beginning
with `#`.
