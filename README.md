# flagman-template

A template repository for monitoring AUR packages with
[flagman](https://github.com/stiermid/flagman). Create a repository from this
template, list your packages, and flagman runs on a schedule to flag outdated
ones.

## Setup

1. Create a new repository from this template (or copy its files).
2. Add the AUR packages you want to monitor to `packages.txt`, one per line.
3. Optionally add packages to exclude to `exceptions.txt`.
4. Add `AUR_USERNAME` and `AUR_PASSWORD` repository secrets under
   **Settings → Secrets and variables → Actions**.
5. Adjust the schedule in `.github/workflows/flagman.yml` if needed.

`packages.txt` and `exceptions.txt` support blank lines and comments beginning
with `#`.
