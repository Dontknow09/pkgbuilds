# Dontknow09's auto-update PKGBUILD repo
## Usage
### As a pacman repo (recomended for extended use)
First you must add the public key (which exists in the package `dontknow09-keyring`) to the keyring, or use SigLevel set to never (not recomended). By you using this repo I trust that you can achieve it in any of these ways:
* Downloading `dontknow09-keyring-20261204-1-any.pkg.tar.zst` from the repo release and installing it with `pacman -U dontknow09-keyring-20261204-1-any.pkg.tar.zst`
* Building it with your aur helper of choice
* Building it with makepkg
* By adding the key manually

Then you have to add the following to the bottom of `/etc/pacman.conf`:
```ini
[dontknow09]
SigLevel = Required
Server = https://github.com/Dontknow09/pkgbuilds/releases/download/repo-x86_64
```
(if you also have `chaotic-aur` installed I recomend you place this repo above chaotic as I have fixed override pkgbuilds in this repo that chaotic might overshadow unless prefixed)

And after that you just sync the repositories like always:
```bash
pacman -Syu
```

And now you're free to install a package from the repo like any other:
```bash
pacman -S *package*
```

If you have a higher repo that overshadows a package from this one I would first and foremost recomend moving this above it in the order but you can also do it with a prefix:
```bash
pacman -S dontknow09/*package*
```

### As a pkgbuild repo
With paru:
Add the following at the end of the paru config located at `/etc/paru.conf`
```ini
[dontknow09]
Url=https://github.com/Dontknow09/pkgbuilds
```
Then you can install a package with either
```bash
paru -Sy *package*
```
or
```bash
paru -S *package*
```
depending on if you want to also sync the repository, for example if a new package update has been added (yes you have to sync every time there was an update, I'm equally as annoyed by it and prefer to use it as a pacman repo for that exact reason).

If you use a different aur helper I recomend you read it's documentation on how to add custom repositories.

## How it works
The repo has a workflow that is scheduled to run 42 minutes past every 6 hours. When that happens, the workflow:
1. Checks each package for upstream updates using official arch repo tools including `nvchecker` and `pkgctl`
2. Signs and builds the updated packages into the github release for easier end user usage while the aur registration is down
3. Pushes the updated package metadata back to this repo
4. (Later) pushes those same edits to the aur