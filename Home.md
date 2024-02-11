Welcome to the OS-Live-Toram-10 wiki!
- Download a Ubuntu 18.04 AMD 64 ISO (just an example this method works old lots of old ISO to 19.04). https://old-releases.ubuntu.com/releases/12.04/ is still lower than 700 MB
- Mount it and copy only EFI/ and boot/ to your USB drive
- Copy the ISO to your USB drive
- Create a "grub.txt" file in your USB

`menuentry "Live" {` <br /> 
  `  set root=(hd0,msdos1)` <br /> 
  \### use hd0,gpt1 instead if u have a GPT (GUID Partition Table) formatted drive <br />
  `  set isofile="/ubuntu-18.04-desktop-amd64.iso"` <br /> 
  `  loopback loop $isofile` <br /> 
  `  linux (loop)/casper/vmlinuz.efi boot=casper iso-scan/filename=$isofile toram ---` <br /> 
  `  initrd (loop)/casper/initrd.lz` <br /> 
`}`

- Boot from your USB in EFI
- When GRUB appears press C on keyboard
- Command `configfile (hd0,msdos1)/grub.txt`
- Press ENTER or CTRL-X

- When u'll be on Desktop press CTRL-Alt-T and type these commands

`shutdown -c` <br /> 
`shutdown -h 10`