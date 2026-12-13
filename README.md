# Dontknow09's auto-update PKGBUILD repo
## Usage
### As a pacman repo (recommended for extended use)
First you must add the public key (which exists in the package `dontknow09-keyring`) to the keyring, or use SigLevel set to never (not recommended). By you using this repo I trust that you can achieve it in any of these ways:
* Downloading `dontknow09-keyring-*-any.pkg.tar.zst` from the repo release and installing it with `pacman -U dontknow09-keyring-*-any.pkg.tar.zst`
* Building it with your aur helper of choice
* Building it with makepkg
* By adding the key manually: 
```bash
sudo pacman-key --recv-keys 404487C468055C36D1697CA91BABAB3C7B3A82EC
sudo pacman-key --lsign-key 404487C468055C36D1697CA91BABAB3C7B3A82EC
```


Then you have to add the following to the bottom of `/etc/pacman.conf`:
```ini
[dontknow09]
SigLevel = Required
Server = https://github.com/Dontknow09/pkgbuilds/releases/download/repo-x86_64
```
(if you also have `chaotic-aur` installed I recommend you place this repo above chaotic as I have fixed override pkgbuilds in this repo that chaotic might overshadow unless prefixed)

And after that you just sync the repositories like always:
```bash
pacman -Syu
```

And now you're free to install a package from the repo like any other:
```bash
pacman -S <packagename>
```

If you have a higher repo that overshadows a package from this one you can install it from this repo using the prefix:
```bash
pacman -S dontknow09/<packagename>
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
paru -Sy <packagename>
```
or
```bash
paru -S <packagename>
```
depending on if you want to also sync the repository, for example if a new package update has been added (yes you have to sync every time there was an update, I'm equally as annoyed by it and prefer to use it as a pacman repo for that exact reason).

If you use a different aur helper I recommend you read its documentation on how to add custom repositories.

## Want to add a package?
Open an issue named `add: <packagename>` (make sure the name isn't already taken on the aur or official repos) with either:
* A detailed description of how your project is distributed (tarball, appimage, deb, rpm, source build) and the needed metadata (dependencies, description, license).
* A link to upstream
* A complete and working PKGBUILD (I will audit that it is up to standards for arch packaging)

If you are the maintainer of the upstream project for any of these repos and have complaints about your package, open an issue depending on what you want addressed, either:
* `edit: <packagename>` for changes to packaging that you would like to see (this can also be opened by regular users)
* `remove: <packagename>` for asking to remove the package from this repo

You will be asked to provide proof that you own the upstream project repo and if you fail to do so, then no action will be taken.

## How it works
The repo has a workflow that is scheduled to run 42 minutes past every 6 hours. When that happens, the workflow:
1. Checks each package for upstream updates using official arch repo tools including `nvchecker` and `pkgctl`
2. Signs and builds the updated packages into the github release for easier end user usage while the aur registration is down
3. Pushes the updated package metadata back to this repo
4. (Later) pushes those same edits to the aur