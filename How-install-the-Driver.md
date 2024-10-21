# Driver for Asus Xonar Audio card

## Tested in MacOS in Sequoia and older

* Disable SIP (skip kext sign check) in opencore NVRAM>csr-active-config = 01000000. Save->Reboot
* Clear NVRAM
* sudo cp -r PCIAudioDriver.kext /Library/Extensions/
* Grant app permission in Settings>Privacy & Security
* Reboot
* sudo kextload /Library/Extensions/PCIAudioDriver.kext
* Reboot if needed
* If seems to be must work but No sound - just set up Volume to 0 and then sound will appear (reset volume) For me - kext works only v1.0.0/1.0.1
* You can try Latest version but in my case it did't work. 100% Working on Sonoma is [v.1](https://github.com/d3fa/C-Media/releases/tag/v1.0.1) :)
