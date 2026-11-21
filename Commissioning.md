Every gateway has its own Matter identity, so several can be in the same home. The firmware derives it at boot from the chip's unique ID (FICR DEVICEID), on every board and in every build: serial number `BLEGW-<chip ID>`, and discriminator, setup code, SPAKE2+ salt and rotating device ID hashed from the chip ID ([common/identity/](https://github.com/BerndDA/enocean-ble-matter-bridge/blob/main/firmware/common/identity/chip_id_identity.h)). One firmware image thus works for every board, and the same board always gets the same codes, also after a re-flash. Certificates, vendor and product still come from the factory data.

To get a board's setup code:

- `matter onboardingcodes ble` in the gateway's shell, or
- `make identity` (DK, chip ID read over the J-Link), `make identity BOARD=promicro-uf2` (board on its UF2 drive), or `make identity CHIP_ID=<16 hex digits>` for any board. It also writes a QR code image to `<build folder>/identity/<chip ID>/factory_data.png`. `make flash BOARD=promicro-uf2` prints the code as well.

The derivation isn't secret, just like a code printed on a device: anyone holding the board can read its chip ID. Apple Home shows an "Uncertified Accessory" warning; choose **Add Anyway**. To factory-reset the gateway, hold **Button 1** on the DK for about 6 seconds, or run `matter device factoryreset` in the shell. A gateway commissioned with older firmware that had other codes keeps working, but must be factory-reset and removed from Apple Home (see below) before it can be added again with its new codes.

**Removing and adding again.** iOS adds the gateway to two Matter fabrics: the Home app's and its own. Removing it in the Home app only removes the first one. The gateway then stays commissioned and doesn't advertise, so it can't be added again. Also remove it under **Settings → General → Matter Accessories** on the iPhone. With its last fabric gone, the gateway erases itself and restarts, ready to be added again. A factory reset does the same.
