## Building

At the moment, [assets published on GitHub](https://github.com/HorlogeSkynet/archey4/releases/latest) are currently built with the `packaging/build.sh` script.  
It's a Bash wrapper to:

* [FPM](https://github.com/jordansissel/fpm), building .DEB & .RPM packages ;
* [Setuptools](https://github.com/pypa/setuptools), building Python wheel and source distribution tarball ;
* [Twine](https://github.com/pypa/twine), to publish the latter two on [PyPI](https://pypi.org/project/archey4/).

For the Arch Linux community (and Arch-based distributions), an official package is maintained on [AUR](https://aur.archlinux.org/packages/archey4/). Locally built .TAR.ZSTD archives are also published as releases assets.

For Darwin (macOS) users, there is a proper [Homebrew formula](https://formulae.brew.sh/formula/archey4) available on the default tap.

## Signing

Debian package, Python wheel and source distribution packages are signed using [@HorlogeSkynet](https://github.com/HorlogeSkynet)'s GPG development key [`0x8208EC982FDB87DAB081D5BAA4765B091C0B650F`](https://github.com/HorlogeSkynet.gpg).  
Wheels (as long as their signatures) are uploaded as releases assets too.
Source distributions may be watched [here](https://pypi.debian.net/archey4/).

## Notes

:warning: [archey4-git](https://aur.archlinux.org/packages/archey4-git) AUR package **is not** maintained by project development team

:warning: .DEB packages are compatible with **any** Python 3.6+ version

:warning: Several .RPM packages are built, each one compatible with a **specific** Python version
