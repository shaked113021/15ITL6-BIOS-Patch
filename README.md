# Lenovo IdeaPad 3 15ITL6 BIOS Patch(Unofficial GGCN62WW Update)

*Use at your own risk*

## Prerequisites
- have "GGCN61WW" update installed
- have an available USB stick to run EfiShell

## Changelog
- Updated Intel ME to CSME 15.0.55.2751
- Updated Microcode to Latest from <https://github.com/intel/Intel-Linux-Processor-Microcode-Data-Files/releases/tag/microcode-20260210>

## Instructions
### Update Intel ME and Disable flash protection from EfiShell
1. format a flashdrive to fat32 then extract efi_env.zip and copy all the files to the usb(The root of the usb should contain the EFI folder)
1. boot to the usb(you can get to the Boot menu by powering on the laptop with the Novo Button)
1. Navigate to the flashdrive(Should be fs0 or fs1) by writing its alias followed by a Colon(i.e. fs0:) then press ENTER
1. Run update_iME.nsh(by typing "update_iME.nsh" and pressing ENTER)
1. Run disable_flash_protection.nsh
1. reset to get into windows

### Patch Microcode
1. extract win_env.zip then run cmd as administrator in the newly created folder
1. run "dump_and_patch.bat", you will need to manually patch the microcode in when you will be requested to
1. run "flash_patched.bat", then reboot

### enable flash protection from efi shell
1. boot to the efishell flash drive
1. navigate to the flash drive
1. run "enable_flash_protection.nsh"
1. reboot
