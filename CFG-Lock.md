Taking some notes about the CFG Lock here

Removing the CFG Lock may enable better power management although it's unclear how much better battery life will be obtained at the moment.

Sources:
* https://dortania.github.io/OpenCore-Desktop-Guide/extras/msr-lock.html
* https://www.reddit.com/r/Dell/comments/fzv599/xps_7590_160_uefi_unlock_undervolting_and_remove/ 

One needs to boot the modified grub shell and change the variable that controls the CFG Lock. Here is a list of ones I have determined already. Remember, this is only for the XPS 15 7590 and only for the given BIOS version.

* 1.6.0 - `0x6ED`

One then boots the modified shell from the OpenCore page and runs the command `setup_var_3 <variable> 0x00` where `<variable>` is the hexadecimal number corresponding to your BIOS version in the list above.

It is incredibly important that one uses the correct variable for their BIOS version as failure to do so may result in bricking the computer.