# Lenovo IdeaPad 3 15ITL6 BIOS Patch(Unofficial GGCN62WW + GGCN63WW Update)

*Use at your own risk*

## Prerequisites
- have "GGCN61WW" update installed(Cloned here for convenience)
- have an available USB stick to run EfiShell
- Disable "Secure Boot"(to boot into EfiShell usb, if you have problems booting to windows 11 during installation, you may want to consider a second usb with [Hiren's BootCD PE](https://www.hirensbootcd.org/))

## Changelog
### GGCN63WW
- Unlocked All Bios Setup Utility menus
### GGCN62WW
- Updated Intel ME to CSME 15.0.55.2751(vuln INTEL-SA-00539, INTEL-SA-00699, INTEL-SA-00610, INTEL-SA-00613, INTEL-SA-00783, INTEL-SA-00923, INTEL-SA-00999, INTEL-SA-01152, INTEL-SA-01280, INTEL-SA-01315, INTEL-SA-01342)
- Updated Microcode to Latest from <https://github.com/intel/Intel-Linux-Processor-Microcode-Data-Files/releases/tag/microcode-20260210> (More info [here](https://cdrdv2.intel.com/v1/dl/getContent/631123))

## Instructions
### Update Intel ME and Disable flash protection from EfiShell
1. format a flashdrive to fat32 then extract efi_env.zip and copy all the files to the usb(The root of the usb should contain the EFI folder)
1. boot to the usb(you can get to the Boot menu by powering on the laptop with the Novo Button)
1. Navigate to the flashdrive(Should be fs0 or fs1) by writing its alias followed by a Colon(i.e. fs0:) then press ENTER
1. Run update_iME.nsh(by typing "update_iME.nsh" and pressing ENTER)
1. Run disable_flash_protection.nsh
1. reset to get into windows(type "reset" then ENTER)

### Patch Microcode
1. extract win_env.zip then run cmd as administrator in the newly created folder
1. run "dump_and_patch.bat", you will need to manually patch the microcode in when you will be requested to.
1. run "flash_patched.bat", then reboot

### enable flash protection from efi shell
1. boot to the efishell flash drive
1. navigate to the flash drive
1. run "enable_flash_protection.nsh"
1. reboot(using "reset" then ENTER)
