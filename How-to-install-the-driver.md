# Driver for Asus Xonar Audio card

_Tested in MacOS in Sonoma_

1. Disable SIP (skip kext sign check) in opencore N`VRAM->add: csr-active-config = 01000000`
2. Clear NVRAM
3. `sudo cp -r PCIAudioDriver.kext /Library/Extensions/`
4. Grant app permission in Settings>Privacy & Security
5. Reboot if needed
6. `sudo kextload /Library/Extensions/PCIAudioDriver.kext`
7. Reboot if needed

If seems to be must work but No sound - just set up Volume to 0 and then sound will appear (reset volume) For me - kext works only v1.0.0/1.0.1
You can try Latest version but in my case it did't work. 100% Working on Sonoma is [v.1](https://github.com/d3fa/C-Media/releases/tag/v1.0.1) :)