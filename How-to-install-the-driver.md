Driver for Asus Xonar Audio card

Tested in MacOS in Sonoma

Disable SIP (sign kext) in opencore: csr-active-config = 01000000 (disable Kext Signing)
Clear NVRAM
sudo cp -r PCIAudioDriver.kext /Library/Extensions/
Grant access in Settings if needed and Reboot
sudo kextload /Library/Extensions/PCIAudioDriver.kext Reboot if needed
If seems to be must work but No sound - just set up Volume to 0 and then sound will appear (reset volume) For me - kext works only v1.0.0/1.0.1, Latest version did not work - no sound working [v.1](https://github.com/d3fa/C-Media/releases/tag/v1.0.1) :)