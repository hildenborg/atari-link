## About
The purpose of Atari-Link is to give developers using [m68k-atari-dev toolchain](https://github.com/hildenborg/m68k-atari-dev) the possibillity of developing for real Atari computers the same way they are used to target the Hatari emulator.  
If you aren't a developer and only want a ACSI SD-Card hard disk emulator, then there are many other options with better support.  
The [wiki](https://github.com/hildenborg/atari-link/wiki) is recommended for deeper information  

## Hardware
The hardware is designed in KiCad and the project can be found in the "kicad" directory.  
The ACSI version is designed to be "easy" to build by hand, and the wiki have more information about that.

## Firmware
The hardware is based around the Raspberry Pico and the formware source is in the "firmware" directory.  
The project is dependent on a submodule, so do not forget to do `git submodule init` and `git submodule update` after cloning this git repository.  

## SCSI variant
There is also a design for the SCSI port of the Atari TT, in the "kicad_scsi" directory, built around an RP2350B. It is not yet built or tested; see the [wiki page](https://github.com/hildenborg/atari-link/wiki/ScsiVariant).  
Unlike the ACSI version, the SCSI variant is not designed to be built by hand. It is designed to be cheap to manufacture: a small 4-layer board with surface mount parts on one side, meant to be ordered assembled from a PCB manufacturer.  
The firmware for it is built from the same source with `cmake -B build_scsi -DATARI_LINK_VARIANT=SCSI`.

## Setup
If you have built the hardware, and just want to get going, then download [atari-link.zip](https://github.com/hildenborg/atari-link/releases/download/Release2/atari_link.zip) and extract its contents.  
Flash the Pico with "atari_link.uf2" and put "config.txt, "tos32mb_ahdi5_boot.img" and "tos32mb_gdbsrv.img" on a FAT32 formatted SD-card.  
This will set you up with a development system that should work on pretty much anything Atari have made.  
You may need to edit the "config.txt" file if you have other hard drives connected, so there aren't any device id collision.  
The hard disk images in the release is TOS 32MB formatted images so they should work on just about anything.  
The "config.txt" in the release is set up so the "tos32mb_ahdi5_boot.img" disk image is not seen by the PC and the "tos32mb_gdbsrv.img" is read-only by the Atari. The "tos32mb_gdbsrv.img" is visible on the PC as a USB drive and files written to it are immediately accessible on the Atari.  
NOTE: Even TOS formatted hard disk images are accessible to the PC as a USB drive. There's a [wiki page](https://github.com/hildenborg/atari-link/wiki/ProblemsSolutions) that describes how it works.

## Usage
The "extras" directory contains a "hello world" example using VsCode and Atari-Link with m68k-atari-dev toolchain.  
This example works exactly the same as the "vscode_hatari" example in the m68k-atari-dev examples.  
After having set up your Atari-Link with firmware and a SD-Card with the released images, you should now be able to start your atari and have a C and D drive (you may have to install the D drive).  
The D drive is the drive that appears as a USB drive on your PC. This is specified in the "config.txt" file that came with the disk images.  
On the D drive there is "gdbsrv.ttp" which you start with "--multi hello.prg" arguments.  
On your PC, execute "./vscode.sh" and in VsCode, press "Shoft-Ctrl-B" to build and "F5" to execute on your atari.  

## License:
This project is MIT licensed.  
The submodule: [no-OS-FatFS-SD-SPI-RPi-Pico](https://github.com/carlk3/no-OS-FatFS-SD-SPI-RPi-Pico) is a separate project and is Apache-2.0 licensed.  


