# Driver for Asus Xonar Audio card

_Tested in MacOS in Sonoma_

1. Disable SIP (skip kext sign check) in opencore `NVRAM>7C436110-AB2A-4BBB-A880-FE41995C9F82>csr-active-config = 01000000`  
    * Clear NVRAM
2. `sudo cp -r PCIAudioDriver.kext /Library/Extensions/`
    * Grant app permission in Settings>Privacy & Security
    * Reboot if needed
3. `sudo kextload /Library/Extensions/PCIAudioDriver.kext`
    * Reboot if needed

* If seems to be must work but No sound - just set up Volume to 0 and then sound will appear (reset volume) For me - kext works only v1.0.0/1.0.1
* You can try Latest version but in my case it did't work. 100% Working on Sonoma is [v.1](https://github.com/d3fa/C-Media/releases/tag/v1.0.1) :)