***Release Notes***

**Firmware Versions Included**

**OnlyKey_Beta_US.cpp.hex**

This is the official beta release of the OnlyKey firmware US Version. For further explanation on the differences between the US and International versions see our [FAQs] (https://github.com/onlykey/OnlyKey-Firmware-US/wiki/FAQs). Just load the firmware (firmware loading demonstration video here) and configure with the OnlyKey Chrome App (available from the Chrome Web App Store [here] (https://chrome.google.com/webstore/detail/onlykey-configuration/adafilbceehejjehoccladhbkgbjmica)).

**OnlyKey_Beta_IN.cpp.hex**

This is the official beta release of the OnlyKey firmware IN Version. For further explanation on the differences between the US and International versions see our [FAQs] (https://github.com/onlykey/OnlyKey-Firmware-US/wiki/FAQs). Just load the firmware (firmware loading demonstration video here) and configure with the OnlyKey Chrome App (available from the Chrome Web App Store [here] (https://chrome.google.com/webstore/detail/onlykey-configuration/adafilbceehejjehoccladhbkgbjmica)). 

**Features**

**Encryption**

The original AES-128 library (From Yubico Github) has been replaced with an implementation of AES-256-GCM. 

**Flash Security**

The Freescale MK20 has flash security features. These features are enabled the first time a device is powered on after loading firmware. WARNING - Changes to the flash security settings can brick your device. We tested this feature in this release to ensure this does not happen but any changes you make to source code are at your own risk.

With Flash security enabled all read and write to flash memory from external sources is disabled. In order to disable flash security a jumper must be placed between the two connectors shown in the following image while the device is powered on which completes a mass erase. 

![](https://drive.google.com/file/d/0B7SBNa10_4RhSUFqaVJxQmdkR1E/view?usp=sharing)

This will also completely wipe everything from the OnlyKey. If you would like to read more about the flash security features of the MK20 here is the document that describes in detail - https://www.pjrc.com/teensy/K20P64M72SF1RM.pdf

**LED Definitions**

Solid Light = Unlocked

No Light = Locked

Single Flash = Button Pressed

3 Flash = Wrong PIN

Continuous Flash = Exceeded PIN tries


**Cryptographically Secure Random Number Generator**

After much research it was concluded that Arduino and other microcontrollers such as MK20 are not ideal for generating truly random numbers. While the Arduino Reference Manual recommends using analog pins, which read random atmospheric noise to seed a PRNG, it was concluded that this method alone may not generate a cryptographically secure random number. The paper here goes into more detail - http://benedikt.sudo.is/ardrand.pdf. A true random number generator uses non-deterministic sources to produce randomness. Thus, the random number generation function in use requires user provided entropy. This is similar to how TrueCrypt used mouse movements to generate entropy during key generation. The OnlyKey RNG function uses a combination of the entropy provided from two separate analog pins (atmospheric noise) and the user’s key presses on the six capacitive touch sensors (conductivity of user’s skin, duration of key press, number of key presses, conductivity of air).

Below is an example of values read from the analog 0 pin and the touchpins values, read once per second for 3 seconds without any user provided entropy.

Analog 0 Value = 123

Touchpin 1 Value = 552

Touchpin 2 Value = 553

Touchpin 3 Value = 607

Touchpin 4 Value = 700

Touchpin 5 Value = 662

Touchpin 6 Value = 723


Analog 0 Value = 87

Touchpin 1 Value = 553

Touchpin 2 Value = 555

Touchpin 3 Value = 610

Touchpin 4 Value = 700

Touchpin 5 Value = 663

Touchpin 6 Value = 724


Analog 0 Value = 242

Touchpin 1 Value = 552

Touchpin 2 Value = 553

Touchpin 3 Value = 605

Touchpin 4 Value = 699

Touchpin 5 Value = 662

Touchpin 6 Value = 723



Without any interaction from the user there is entropy generated from analog 0 and some entropy generated from the touchpins. The touchpin’s values change slightly based on temperature, humidity, and no two pins have exactly the same sensing calibration. Below is an example of values read from the analog 0 pin and the touchpins, values read once per second for 3 seconds with user entering a three digit PIN.

Analog 0 Value = 221

Touchpin 1 Value = 551

Touchpin 2 Value = 559

Touchpin 3 Value = 6452

Touchpin 4 Value = 700

Touchpin 5 Value = 662

Touchpin 6 Value = 709

Analog 0 Value = 84

Touchpin 1 Value = 550

Touchpin 2 Value = 559

Touchpin 3 Value = 611

Touchpin 4 Value = 712

Touchpin 5 Value = 5684

Touchpin 6 Value = 729

Analog 0 Value = 130

Touchpin 1 Value = 550

Touchpin 2 Value = 553

Touchpin 3 Value = 609

Touchpin 4 Value = 6228

Touchpin 5 Value = 669

Touchpin 6 Value = 721



With user interaction, the touchpin values change significantly. Also the touchpins next to the button that was pressed change slightly just from the proximity of a user’s finger to that button. As implemented, touchpin values are read from all six capacitive touch sensors once every ~10ms and users are required to have a PIN of 7 – 10 digits. During a typical login (One button press per second), this generates approximately 56 - 80 numbers based on the conductivity of a user’s skin and 280 - 400 numbers based on the conductivity of the air around the buttons not being pressed. By performing xor and bitshift operations on these numbers we can generate a random number that is based on non-deterministic values that are completely unpredictable. Additionally, if a user enters an incorrect PIN this would generate even more entropy as this would require reentering the PIN and during use the buttons are also pressed to select sites to authenticate to which generates constantly unpredictable entropy.