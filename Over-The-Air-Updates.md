# Over The Air Update support architecture for the PineTime

Steps:

 1. Transfer firmware image from host computer to device 
 2. Firmware image signature verification
 3. Store the image in one of the external SPI flash slots
 4. (soft-)Reboot the PineTime.
 5. Bootloader checks firmware image versions against current MCU firmware
 6. Bootloader transfers firmware image to the MCU flash
 7. Bootloader starts watchdog timer
 8. Image boots
 9. Image marks itself as functional.
Or:
 9. Bootloader boots
10. Bootloader detects a non-functional image
11. Bootloader transfers old firmware image to the MCU flash

### Remarks:

[See the flash layout for the two firmware slots](https://github.com/bosmoment/PineTime-apps/wiki/SPI-Flash-layout)

The bootloader should be relative simple: 
 - it should not need any crypto, the images stored on the flash are already cryptographically verified.
 - Only a SPI flash driver and an MCU flash writer are required for transferring the images, no need to include full bluetooth.

It is possible to migrate between different operating systems as long as they honor the architecture described here. As long as the operating system provides a mechanism to store a next firmware image in the SPI Flash at a specific offset, the bootloader should be able to load it.

The two-slot external SPI flash approach has several advantages.
The first advantage is that only very limited linker offset magic is required, all updates can be linked against the same offset address.
Second is that roll-back support is easy to implement.