
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>Arch Linux 32</title>
    <link rel="stylesheet" type="text/css" href="/static/archweb.css" media="screen, projection" />
    <link rel="icon" type="image/x-icon" href="/static/favicon.ico" />
    <link rel="shortcut icon" type="image/x-icon" href="/static/favicon.ico" />
    <link rel="stylesheet" type="text/css" href="/static/flags/fam.47411010d402.css" media="screen, projection" />

</head>

<body>
    <div id="archnavbar" class="anb-download">
        <div id="archnavbarlogo"><h1><a href="/" title="Return to the main page">Arch Linux 32</a></h1></div>
        <div id="archnavbarmenu">
            <ul id="archnavbarlist">
                <li id="anb-home"><a href="http://www.archlinux32.org">Home</a></li>
                <li id="anb-packages"><a href="https://www.archlinux32.org/packages">Packages</a></li>
                <li id="anb-forum"><a href="https://bbs.archlinux32.org">Forums</a></li>
                <li id="anb-bugs"><a href="https://bugs.archlinux32.org/" title="Report and track bugs">Bugs</a></li>
                <li id="anb-mailing-list"><a href="https://lists.archlinux.org/archives/list/arch-ports@lists.archlinux.org/latest">Mailing List</a></li>
                <li id="anb-download"><a href="https://www.archlinux32.org/download/" title="Get Arch Linux">Download</a></li>
                <li id="anb-arch-linux-official"><a href="https://www.archlinux.org/">Arch Linux Official</a></li>
            </ul>
        </div>
    </div>
    <div id="content">
<div id="arch-downloads" class="box">

    <h2>Arch Linux Downloads</h2>

    <h3>Release Info</h3>

    <p>The image can be burned to a CD, mounted as an ISO file,
    or be directly written to a USB stick using a utility like <code>dd</code>. It
    is intended for new installations only; an existing Arch Linux system
    can always be updated with <code>pacman -Syu</code>.</p>

    <ul>
        <li><strong>Current Release:</strong> 2024.07.10</li>
        <li><strong>Included Kernel:</strong> 6.9.7.arch1-1.2</li>
        <li><strong>ISO Size (i686 only):</strong> 796.0 MB</li>
        <li><strike><strong>ISO Size (dual bootable):</strong> 1365.2 MB</strike></li>
    </ul>

    <h3>Existing Arch32 Users</h3>

    <p>If you are an existing Arch32 user, there is no need to download a new ISO
    to update your existing system. You may be looking for
    <a href="https://git.archlinux32.org/packages/plain/core/pacman-mirrorlist/mirrorlist">an updated mirrorlist</a> instead.</p>

    <h3>Package Archive</h3>

    <p>Older versions of packages can be found in the <a href="https://archive.archlinux32.org">Package Archive</a>.
    It works similar to the <a href="https://archive.archlinux.org">Arch Linux Archive</a> which is documented <a href="https://wiki.archlinux.org/index.php/Arch_Linux_Archive">in the ArchWiki</a>.
    </p>

    <h3>Transition from Archlinux to Archlinux32</h3>

    <p>If you plan to move from <a href="https://www.archlinux.org/packages/">Archlinux</a>
    to <a href="https://mirror.archlinux32.org/pentium4/">Archlinux32</a>, follow
    these steps:</p>
    <ul>
        <li> Put <code>Server=https://archive.archlinux32.org/repos/2020/01/01/$arch/$repo</code> as <i>only</i> mirror into <code>/etc/pacman.d/mirrorlist</code>.
            <ul>
                <li>Note, that it is not necessary to use the archive, if one uses a recent pacman-static to provide zstd support.
                See "Fixing Broken Pacman" below for details on how to obtain pacman-static.</li>
            </ul>
        </li>
        <li> Execute <code>pacman -Syy archlinux32-keyring-transition</code> to install our keyring transition package signed by one of the x86_64 archlinux devs.</li>
        <li> Run <code>pacman -Syuu</code> to update to a state, when pacman was capable of installing zstd-compressed packages.
        <li> Put any mirror from <a href="https://git.archlinux32.org/packages/plain/core/pacman-mirrorlist/mirrorlist">our mirrorlist</a>
             into <code>/etc/pacman.d/mirrorlist</code>.</li>
        <li> Run <code>pacman -Syuu</code> for a full transition to the most recent state.
            <ul>
                <li> Note, that packages found in your package cache won't match the signatures from Archlinux32 - either allow pacman to delete these cached packages or run <code>pacman -Sc</code> to clean your cache before you start and after you finish upgrading.</li>
            </ul>
        </li>
    </ul>

    <h3>Fixing Broken Pacman</h3>
    If pacman is unable to work properly (due to partial upgrade, broken libraries, missing compression support, etc.), there are two possibilities to fix it:
    <ul>
        <li> Boot a recent live medium, mount the broken system on <code>/mnt</code> and use <code>pacman --sysroot /mnt ...</code> to reinstall/update the broken/outdated packages.</li>
        <li> Install <a href="https://aur.archlinux.org/packages/pacman-static/#pinned-666894">pacman-static</a> (either from the <a href="https://aur.archlinux.org/packages/pacman-static/">AUR</a> before breaking the system or the <a href="https://pkgbuild.com/~eschwartz/repo/i686-extracted/pacman-static">extracted binary compiled by Eli Schwartz</a> if your system is already broken) and use <code>pacman-static</code> in place of <code>pacman</code> to reinstall/update the broken/outdated packages.</li>
    </ul>
    
    <h3>Fixing Broken Keyring(s)</h3>
    <p>Sometimes an ISO contains broken keys. This can easily be fixed by
    updating your keyring with <code>pacman -S archlinux-keyring archlinux32-keyring</code>
    and then <code>pacman-key --init</code>, <code>pacman-key populate archlinux archlinux32</code>
    and <code>pacman-key --refresh</code>. Eventually this is something you
    want to do in the chroot of your installation (<code>arch-chroot /mnt</code>).</p>
    
    <p>Eventually manually import the key with
    <code>pacman-key -r CEB167EFB5722BD6 --keyserver hkp://keyserver.ubuntu.com:80</code>
    or replace the keyserver line in <code>/etc/pacman.d/gnupg/gpg.conf</code> accordingly if
    necessary.</p>

    <h3>BitTorrent Download (recommended)</h3>

    <p>If you can spare the bytes, please leave the client open after your
    download is finished, so you can seed it back to others.
    <em>A web-seed capable client is recommended for fastest download speeds.</em></p>

    <ul>
	<li><strike><a href="magnet:?xt=urn:btih:c8805600d1a001b47eac390f3ed3989951a7ea96&dn=archlinux32-2024.07.10-i686.iso&tr=http%3A%2F%2Farchlinux32.org%3A6969%2Fannounce&ws=https%3A%2F%2Fmirror.qctronics.com%2Farch32%2Farchisos%2F&ws=http%3A%2F%2Fmirror.datacenter.by%2Fpub%2Farchlinux32%2Farchisos%2F&ws=https%3A%2F%2Fmirror.datacenter.by%2Fpub%2Farchlinux32%2Farchisos%2F&ws=http%3A%2F%2Farchlinux32.agoctrl.org%2Farchisos%2F&ws=https%3A%2F%2Farchlinux32.agoctrl.org%2Farchisos%2F&ws=http%3A%2F%2Fde.mirror.archlinux32.org%2Farchisos%2F&ws=https%3A%2F%2Fde.mirror.archlinux32.org%2Farchisos%2F&ws=http%3A%2F%2Fmirror.archlinux32.org%2Farchisos%2F&ws=https%3A%2F%2Fmirror.archlinux32.org%2Farchisos%2F&ws=http%3A%2F%2Fmirror.archlinux32.oss%2Farchisos%2F&ws=http%3A%2F%2Fgr.mirror.archlinux32.org%2Farchisos%2F&ws=http%3A%2F%2Fmirror.juniorjpdj.pl%2Farchlinux32%2Farchisos%2F&ws=https%3A%2F%2Fmirror.juniorjpdj.pl%2Farchlinux32%2Farchisos%2F&ws=http%3A%2F%2Farch86.takehiko.pl%2Farchisos%2F&ws=https%3A%2F%2Farch86.takehiko.pl%2Farchisos%2F&ws=http%3A%2F%2Fmirror.yandex.ru%2Farchlinux32%2Farchisos%2F&ws=https%3A%2F%2Fmirror.yandex.ru%2Farchlinux32%2Farchisos%2F&ws=https%3A%2F%2Farchlinux32.andreasbaumann.cc%2Farchisos%2F&ws=http%3A%2F%2Farchlinux32.andreasbaumann.cc%2Farchisos%2F&ws=https%3A%2F%2F32.arlm.tyzoid.com%2Farchisos%2F&ws=https%3A%2F%2Fmirror.math.princeton.edu%2Fpub%2Farchlinux32%2Farchisos%2F&ws=http%3A%2F%2Fmirror.math.princeton.edu%2Fpub%2Farchlinux32%2Farchisos%2F&ws=https%3A%2F%2Fmirror.clarkson.edu%2Farchlinux32%2Farchisos%2F&ws=http%3A%2F%2Fmirror.clarkson.edu%2Farchlinux32%2Farchisos%2F"
            title="Magnet link">Magnet link for 2024.07.10 (i686 only) <img width="12" height="12" src="/static/magnet.29ed728b8ae4.png"
            alt=""/></a></strike></li>
	<li><strike><a href="magnet:?xt=urn:btih:e412c271ac825b42e8d94ccfae4aa02ceb554aac&dn=archlinux-2020.07.03-dual.iso&tr=http%3A%2F%2Farchlinux32.org%3A6969%2Fannounce&ws=http%3A%2F%2Farch32.mirrors.simplysam.us%2Farchisos%2F&ws=http%3A%2F%2Fmirror.datacenter.by%2Fpub%2Farchlinux32%2Farchisos%2F&ws=https%3A%2F%2Farchlinux32.mirror.roelf.org%2Farchisos%2F&ws=http%3A%2F%2Farchlinux32.vollzornbrot.de%2Farchisos%2F&ws=https%3A%2F%2Farchlinux32.vollzornbrot.de%2Farchisos%2F&ws=http%3A%2F%2Fmirror.archlinux32.org%2Farchisos%2F&ws=https%3A%2F%2Fmirror.archlinux32.org%2Farchisos%2F&ws=http%3A%2F%2Fmirror.archlinux32.oss%2Farchisos%2F&ws=https%3A%2F%2Find.mirror.archlinux32.org%2Farchisos%2F&ws=https%3A%2F%2Fmex.mirror.archlinux32.org%2Farchisos%2F&ws=http%3A%2F%2Fmirror.yandex.ru%2Farchlinux32%2Farchisos%2F&ws=https%3A%2F%2Fmirror.yandex.ru%2Farchlinux32%2Farchisos%2F&ws=https%3A%2F%2Fsgp.mirror.archlinux32.org%2Farchisos%2F&ws=http%3A%2F%2Farchlinux32.andreasbaumann.cc%2Farchisos%2F&ws=https%3A%2F%2F32.arlm.tyzoid.com%2Farchisos%2F&ws=https%3A%2F%2Fmirror.math.princeton.edu%2Fpub%2Farchlinux32%2Farchisos%2F"
            title="Magnet link">Magnet link for 2021.02.01 (dual bootable) <img width="12" height="12" src="/static/magnet.29ed728b8ae4.png"
            alt=""/></a></strike></li>
	<li><strike><a href="https://pool.mirror.archlinux32.org/archisos/archlinux32-2024.07.10-i686.iso.torrent"
            title="Download torrent">Torrent for 2024.07.10 (i686 only) <img width="12" height="12" src="/static/download.301a2aacd2a2.png"
            alt=""/></a></strike></li>
	<li><strike><a href="https://pool.mirror.archlinux32.org/archisos/archlinux-2021.02.01-dual.iso.torrent"
            title="Download torrent">Torrent for 2021.02.01 (dual bootable) <img width="12" height="12" src="/static/download.301a2aacd2a2.png" alt=""/></a></strike></li>
    </ul>

    <h3>HTTP Direct Downloads</h3>

    <p>Install images can be downloaded via HTTP from the mirror sites. Please
    ensure the download image matches the checksum from the md5sums or
    sha512sums file in the same directory as the image.</p>

    <h4>Checksums</h4>

    <p>File integrity checksums for the latest releases can be found below:</p>

    <ul>
        <li><a href="https://mirror.archlinux32.org/archisos/archlinux32-2024.07.10-i686.iso.sig"
            title="PGP signature">PGP signature (i686 only)</a></li>
        <li><strike><a href="https://mirror.archlinux32.org/archisos/archlinux32-2022.02.01-dual.iso.sig"
            title="PGP signature">PGP signature (dual bootable)</a></strike></li>
        <li><strong>PGP Key:</strong> <a href="http://www.archlinux32.org/buildmaster/gpg-keys.php?fp=16194A82231E9EF823562181C8E8F5A0AF9BA7E7">16194A82231E9EF823562181C8E8F5A0AF9BA7E7</a></li>
        <li><strong>MD5 (i686 only):</strong> d66328286370366cae23519169b1c728</li>
        <li><strike><strong>MD5 (dual bootable):</strong>a9786e209ed2d2cf1687a6c64f52881e</strike></li>
        <li><strong>SHA512 (i686 only):</strong> cd6d540691600bfd48d05826fbb87e7ac9a5b6ab8621c1c6ad82247a8cdc544f99e2f6491cdc4c5cec7b7437ed041cd732fed0add511ba9b1823d312fbefd683</li>
        <li><strike><strong>SHA512 (dual bootable):</strong>62c36f22d25cfc61c97db9b73a39daad1927f71a0d22bdc06bd877e3558a5dcace9b8d58335a5e8352aea6ef242be6a947646ac53b1d0718f0cf336976d53880</strike></li>
    </ul>

    <div id="download-mirrors">

        <h5><span class="fam-flag fam-flag-by" title="Belarus"></span> Belarus</h5>

        <ul>

            <li><a href="http://mirror.datacenter.by/pub/archlinux32/archisos/"
                title="Download from http://mirror.datacenter.by/pub/archlinux32/">mirror.datacenter.by</a></li>

            <li><a href="https://mirror.datacenter.by/pub/archlinux32/archisos/"
                title="Download from https://mirror.datacenter.by/pub/archlinux32/">mirror.datacenter.by</a></li>


        </ul>

        <h5><span class="fam-flag fam-flag-ca" title="Canada"></span> Canada</h5>

        <ul>

            <li><a href="https://mirror.qctronics.com/arch32/archisos/"
                title="Download from https://mirror.qctronics.com/arch32/">mirror.qctronics.com</a></li>


        </ul>

        <h5><span class="fam-flag fam-flag-fr" title="France"></span> France</h5>

        <ul>

            <li><a href="http://archlinux32.agoctrl.org/archisos/"
                title="Download from http://archlinux32.agoctrl.org/">archlinux32.agoctrl.org</a></li>

            <li><a href="https://archlinux32.agoctrl.org/archisos/"
                title="Download from https://archlinux32.agoctrl.org/">archlinux32.agoctrl.org</a></li>


        </ul>

        <h5><span class="fam-flag fam-flag-de" title="Germany"></span> Germany</h5>

        <ul>

            <li><a href="http://de.mirror.archlinux32.org/archisos/"
                title="Download from http://de.mirror.archlinux32.org/">de.mirror.archlinux32.org</a></li>

            <li><a href="https://de.mirror.archlinux32.org/archisos/"
                title="Download from https://de.mirror.archlinux32.org/">de.mirror.archlinux32.org</a></li>

            <li><a href="http://mirror.archlinux32.org/archisos/"
                title="Download from http://mirror.archlinux32.org/">mirror.archlinux32.org</a></li>

            <li><a href="https://mirror.archlinux32.org/archisos/"
                title="Download from https://mirror.archlinux32.org/">mirror.archlinux32.org</a></li>

            <li><a href="http://mirror.archlinux32.oss/archisos/"
                title="Download from http://mirror.archlinux32.oss/">mirror.archlinux32.oss</a></li>


        </ul>

        <h5><span class="fam-flag fam-flag-gr" title="Greece"></span> Greece</h5>

        <ul>

            <li><a href="http://gr.mirror.archlinux32.org/archisos/"
                title="Download from http://gr.mirror.archlinux32.org/">gr.mirror.archlinux32.org</a></li>


        </ul>

        <h5><span class="fam-flag fam-flag-pl" title="Poland"></span> Poland</h5>

        <ul>

            <li><a href="http://mirror.juniorjpdj.pl/archlinux32/archisos/"
                title="Download from http://mirror.juniorjpdj.pl/archlinux32/">mirror.juniorjpdj.pl</a></li>

            <li><a href="https://mirror.juniorjpdj.pl/archlinux32/archisos/"
                title="Download from https://mirror.juniorjpdj.pl/archlinux32/">mirror.juniorjpdj.pl</a></li>


        </ul>

        <h5><span class="fam-flag fam-flag-ru" title="Russia"></span> Russia</h5>

        <ul>

            <li><a href="http://mirror.yandex.ru/archlinux32/archisos/"
                title="Download from http://mirror.yandex.ru/archlinux32/">mirror.yandex.ru</a></li>

            <li><a href="https://mirror.yandex.ru/archlinux32/archisos/"
                title="Download from https://mirror.yandex.ru/archlinux32/">mirror.yandex.ru</a></li>


        </ul>

        <h5><span class="fam-flag fam-flag-ch" title="Switzerland"></span> Switzerland</h5>

        <ul>

            <li><a href="http://archlinux32.andreasbaumann.cc/archisos/"
                title="Download from http://archlinux32.andreasbaumann.cc/">archlinux32.andreasbaumann.cc</a></li>

            <li><a href="https://archlinux32.andreasbaumann.cc/archisos/"
                title="Download from https://archlinux32.andreasbaumann.cc/">archlinux32.andreasbaumann.cc</a></li>


        </ul>

        <h5><span class="fam-flag fam-flag-us" title="United States"></span> United States</h5>

        <ul>

            <li><a href="https://32.arlm.tyzoid.com/archisos/"
                title="Download from https://32.arlm.tyzoid.com/">32.arlm.tyzoid.com</a></li>

            <li><a href="http://mirror.clarkson.edu/archlinux32/archisos/"
                title="Download from http://mirror.clarkson.edu/archlinux32/">mirror.clarkson.edu</a></li>

            <li><a href="https://mirror.clarkson.edu/archlinux32/archisos/"
                title="Download from https://mirror.clarkson.edu/archlinux32/">mirror.clarkson.edu</a></li>

            <li><a href="http://mirror.math.princeton.edu/pub/archlinux32/archisos/"
                title="Download from http://mirror.math.princeton.edu/pub/archlinux32/">mirror.math.princeton.edu</a></li>

            <li><a href="https://mirror.math.princeton.edu/pub/archlinux32/archisos/"
                title="Download from https://mirror.math.princeton.edu/pub/archlinux32/">mirror.math.princeton.edu</a></li>

        </ul>

    </div>
</div>

        <div id="footer">
            <p>Copyright © 2002-2017 <a href="mailto:jvinet@zeroflux.org"
                title="Contact Judd Vinet">Judd Vinet</a> and <a href="mailto:aaron@archlinux.org"
                title="Contact Aaron Griffin">Aaron Griffin</a>.
               Copyright © 2018-2022 <a href="mailto:arch@eckner.net"
                title="Contact Erich Eckner">Erich Eckner</a>.</p>

            <p>The Arch Linux name and logo are recognized
            <a href="https://wiki.archlinux.org/index.php/DeveloperWiki:TrademarkPolicy"
                title="Arch Linux Trademark Policy">trademarks</a>. Some rights reserved.</p>

            <p>The registered trademark Linux® is used pursuant to a sublicense from LMI,
            the exclusive licensee of Linus Torvalds, owner of the mark on a world-wide basis.</p>
        </div>
    </div>
    <script type="application/ld+json">
    {
       "@context": "http://schema.org",
       "@type": "WebSite",
       "url": "/",
       "potentialAction": {
         "@type": "SearchAction",
         "target": "/packages/?q={search_term}",
         "query-input": "required name=search_term"
       }
    }
    </script>

</body>
</html>
