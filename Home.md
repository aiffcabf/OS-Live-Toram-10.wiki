Welcome to the OS-Live-Toram-10 wiki!
- Download a Ubuntu 18.04 AMD 64 ISO
- Mount it and copy only EFI/ and boot/ to your USB drive
- Copy the ISO to your USB drive
- Create a "grub.txt" file in your USB

`menuentry "Ubuntu 20.04 ISO" {` <br />
    `set root=(hd0,msdos1` <br />
    `set isofile="/ubuntu-18.04-desktop-amd64.iso"` <br />
        `loopback loop $isofile` <br />
        `linux (loop)/casper/vmlinuz.efi boot=casper iso-scan/filename=$isofile toram --` <br />
        `initrd (loop)/casper/initrd.lz` <br />
`}`

- Boot from your USB in EFI