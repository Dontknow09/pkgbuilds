# Dontknow09's auto-update PKGBUILD repo
## Usage
### As a pacman repo (recomended for extended use)
First you must add the package key to the keyring, or use SigLevel set to never (not recomended). By you using this repo I trust that you can achieve it in any of these ways:
* Downloading `dontknow09-keyring-20261204-1-any.pkg.tar.zst` from the repo release and installing it with `pacman -U dontknow09-keyring-20261204-1-any.pkg.tar.zst`
* Building it with your aur helper of choice
* Building it with makepkg
* By adding the key manually
### As a pkgbuild repo
With paru:
Add the following at the end of the paru config located at `/etc/paru.conf`
```
[dontknow09]
Url=https://github.com/Dontknow09/pkgbuilds
```
Then you can install a package with either
```
paru -Sy *package*
```
or
```
paru -S *package*
```
depending on if you want to also sync the repository, for example if a new package update has been added.

If you use a different aur helper I recomend you read it's documentation on how to add custom repositories.
## How it works
The repo has a workflow that is scheduled to run 42 minutes past every 6 hours. When that happens, the workflow:
1. Checks each package for upstream updates using official arch repo tools including `nvchecker` and `pkgctl`
2. Signs and builds the updated packages into the github release for easier end user usage while the aur registration is down
3. Pushes the updated package metadata back to this repo
4. (Later) pushes those same edits to the aur