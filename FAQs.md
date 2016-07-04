**Q** - Why not sign the firmware with a code signing certificate?

**A** - We did consider this option but there is one big security weakness this introduces. If the registered holder of the signing certificate is forced to give up the private key then whoever gains access to the private key could make modifications to the firmware and release it to unsuspecting users. In order to make sure this is not possible the makers of OnlyKey will generate a firmware release and provide the SHA256 hash. Then other users can compile the code and generate the same SHA256 hash demonstrating that the compiled code is the same code shown in the repository. Finally, less technical users who do not compile the code themselves can trust that independent parties have verified that the hash displayed is the hash of the compiled code.

**Q** - What does entering the self destruct PIN do?

**A** - Currently this overwrites the content of EEPROM (where your usernames and passwords are stored) and the variables stored in flash sectors (TOTP/U2F Keys). 

**Q** - When should I use the self destruct PIN?

**A** - Whenever you wish to wipe all sensitive data from the OnlyKey and restore it to a factory default state.

**Q** - What does entering the plausible deniability PIN do?

**A** - This activates a second profile that is designed to be indistinguishable from the OnlyKey (International Version) firmware while actually running the OnlyKey (U.S.) version firmware. The objective of this feature is to allow users to run the OnlyKey (U.S.) version and travel overseas to areas where devices using encryption might not be allowed. The user would have a plausible story in showing that their device is just a basic password manager without any encryption.
For more information on encryption and international travel see https://www.princeton.edu/itsecurity/encryption/encryption-and-internatio/

**Q** - When should I use the plausible deniability PIN?

**A** - Whenever you wish for your OnlyKey to appear to be a simple password manager that does not utilize encryption.
Form more information on Plausible Deniability encryption see https://en.wikipedia.org/wiki/Deniable_encryption

**Q** - When should I not use the plausible deniability PIN?

**A** - Plausible deniability is only good if you are in a country where your worst case scenario is that you will be fined for using encryption.  If someone is holding a gun to your head or there is risk of torture plausible deniability is pretty much useless. For more information on why see this https://en.wikipedia.org/wiki/Rubber-hose_cryptanalysis.

If you think an adversary has the resources to decap a chip and inspect the contents with an electron microscope, or equivalent method, and is willing to spend these resources to obtain your passwords, then this implementation of plausible deniability would be defeated as there is no tamper respondent enclosure surrounding the device. 

**Q** - What specifically are the differences between the U.S. Version firmware and the International Version firmware

**Q** - The International Version firmware is essentially a stripped down version of the U.S. Version firmware. The crypto libraries have been removed so that it will be a fully functional password manager but not utilize encryption and may be usable in countries where encryption is illegal.

**Q** - Why have the two different versions of Firmware

**A** - There are two big reasons to have the two separate versions of firmware.
1) The International Version is not subject to any export restrictions that would apply to export of crypto outside of the US since it performs no encryption.
2) By actually having a version in use that does not utilize encryption the plausible deniability feature is actually plausible. If for example all devices shipped with encryption and a plausible deniability mode it would not be plausible that a device does not perform encryption because anyone with the ability to search online would see that this is a feature available on all devices. By having this as a feature on some devices and other devices being legitimately without any encryption capabilities it is plausible that your device does not utilize encryption.



