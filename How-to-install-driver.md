# Driver for Asus Xonar Audio card
_Tested in MacOS in Sonoma_

1. Disable SIP (sign kext) in opencore: `csr-active-config = 01000000 (disable Kext Signing)`
2. Clear NVRAM
3. `sudo cp -r PCIAudioDriver.kext /Library/Extensions/`
4. Grant access in Settings if needed and Reboot
5. `sudo kextload /Library/Extensions/PCIAudioDriver.kext`
Reboot if needed

If seems to be must work but No sound - just set up Volume to 0 and then sound will appear (reset volume)
For me - kext works only v1.0.0/1.0.1, Latest version did not work - no sound
working [v.1](https://github.com/d3fa/C-Media/releases/tag/v1.0.1) :)