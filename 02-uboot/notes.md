```console
sushant@sushant-pc:~/02-uboot/shallowclone$ time git clone --depth 1 https://git.u-boot-project.org/u-boot/u-boot.git --branch v2026.10
Cloning into 'u-boot'...
remote: Enumerating objects: 40710, done.
remote: Counting objects: 100% (40710/40710), done.
remote: Compressing objects: 100% (35801/35801), done.
remote: Total 40710 (delta 7255), reused 21739 (delta 4335), pack-reused 0 (from 0)
Receiving objects: 100% (40710/40710), 54.27 MiB | 368.00 KiB/s, done.
Resolving deltas: 100% (7255/7255), done.
warning: refs/tags/v2026.10 a58e2b7af42c179ace2c6210de0a219fa3f3cf3c is not a commit!
Note: switching to '5508406582f6f7120dce0c4b3059819a41788db2'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

Updating files: 100% (38480/38480), done.

real	2m37.806s
user	0m3.439s
sys	0m2.043s
sushant@sushant-pc:~/02-uboot/shallowclone$ du -sh
419M	.
sushant@sushant-pc:~/02-uboot/shallowclone$ 
```

```console
sushant@sushant-pc:~/02-uboot/fullclone$ time git clone https://git.u-boot-project.org/u-boot/u-boot.git
Cloning into 'u-boot'...
remote: Enumerating objects: 1150275, done.
remote: Counting objects: 100% (5264/5264), done.
remote: Compressing objects: 100% (1758/1758), done.
Receiving objects: 100% (1150275/1150275), 233.77 MiB | 284.00 KiB/s, done.
remote: Total 1150275 (delta 3471), reused 5258 (delta 3468), pack-reused 1145011 (from 1)
Resolving deltas: 100% (952066/952066), done.
Updating files: 100% (39249/39249), done.

real	14m16.652s
user	0m39.964s
sys	0m8.148s
sushant@sushant-pc:~/02-uboot/fullclone$ du -sh
641M	.
sushant@sushant-pc:~/02-uboot/fullclone$ 
```

A full clone requires more time and storage because it downloads the entire commit history and every branch, whereas a shallow, single-branch clone is much faster and smaller because it fetches only the latest snapshot of one specific branch.

A shallow clone trades away historical context and multi-branch visibility to download only the exact snapshot needed—such as building a specific release like v2026.10 rather than pulling the entire repository history.

```text
release / tag used - v2026.10
64 bit rpi_arm64_defconfig 
#rpi_arm64_defconfig uses the device-tree provided by the firmware instead of the embedded one. It allows to use the same U-Boot binary to boot different boards.
```

```sh
sudo apt-get install gcc gcc-aarch64-linux-gnu

sudo apt-get install bc bison build-essential coccinelle \
  device-tree-compiler dfu-util efitools flex gdisk graphviz imagemagick \
  libgnutls28-dev libguestfs-tools libncurses-dev \
  libpython3-dev libsdl2-dev libssl-dev lz4 lzma lzma-alone openssl \
  pkg-config python3 python3-asteval python3-coverage python3-filelock \
  python3-pkg-resources python3-pycryptodome python3-pyelftools \
  python3-pytest python3-pytest-xdist python3-sphinxcontrib.apidoc \
  python3-sphinx-rtd-theme python3-subunit python3-testtools \
  python3-venv swig uuid-dev
  
git clone --depth 1 https://github.com/raspberrypi/firmware.git -b 1.20260915
```

```text
SERIAL OUTPUT FOR UBOOT ON RPI

U-Boot 2026.10 (Dec 16 2026 - 20:40:16 +0530)

DRAM:  948 MiB
RPI 4 Model B (0xa03111)
Core:  214 devices, 17 uclasses, devicetree: board
MMC:   mmcnr@7e300000: 1, mmc@7e340000: 0
Unable to read "uboot.env" from mmc0:1... 
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
USB XHCI 1.00
Bus xhci_pci: 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
Card did not respond to voltage select! : -110
Cannot persist EFI variables without system partition
** Booting bootflow '<NULL>' with efi_mgr
Loading Boot0000 'mmc 0' failed
EFI boot manager: Cannot load any image
Boot failed (err=-14)
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
Could not start ethernet@7d580000
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
Could not start ethernet@7d580000
U-Boot>   
```
