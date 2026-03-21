# Arch Linux Downloads
# Release Info 

The image can be burned to a CD, mounted as an ISO file, or be directly written to a USB stick using a utility like dd. It is intended for new installations only; an existing Arch Linux system can always be updated with pacman -Syu.

Current Release: 2024.07.10
Included Kernel: 6.9.7.arch1-1.2
ISO Size (i686 only): 796.0 MB

# Existing Arch32 Users
If you are an existing Arch32 user, there is no need to download a new ISO to update your existing system. You may be looking for an updated mirrorlist instead.

#Package Archive

Older versions of packages can be found in the Package Archive. It works similar to the Arch Linux Archive which is documented in the ArchWiki.

# Fixing Broken Pacman
If pacman is unable to work properly (due to partial upgrade, broken libraries, missing compression support, etc.), there are two possibilities to fix it:

* Boot a recent live medium, mount the broken system on /mnt and use pacman --sysroot /mnt ... to reinstall/update the broken/outdated packages.
* Install pacman-static (either from the AUR before breaking the system or the extracted binary compiled by Eli Schwartz if your system is already broken) and use pacman-static in place of pacman to reinstall/update the broken/outdated packages.

# Fixing Broken Keyring(s)
Sometimes an ISO contains broken keys. This can easily be fixed by updating your keyring with pacman -S archlinux-keyring archlinux32-keyring and then pacman-key --init, pacman-key populate archlinux archlinux32 and pacman-key --refresh. Eventually this is something you want to do in the chroot of your installation (arch-chroot /mnt).

Eventually manually import the key with pacman-key -r CEB167EFB5722BD6 --keyserver hkp://keyserver.ubuntu.com:80 or replace the keyserver line in /etc/pacman.d/gnupg/gpg.conf accordingly if necessary.

