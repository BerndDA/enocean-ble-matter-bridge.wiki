The project is pinned to **nRF Connect SDK v3.4.2**. The build stops with an error on any other SDK version, because the nRF52840 port has only been checked on this one.

In VS Code, `firmware/ble-gateway` and `firmware/enocean-gateway` appear in the nRF Connect panel. Add a build configuration for board `nrf52840dk/nrf52840` with sysbuild.

From a terminal:

```sh
make flash          # build and flash; keeps commissioning and stored devices
make flash-erase    # full erase: the gateway must be commissioned again
make release        # release configuration (prj_release.conf) into build-release
make release-flash  # build the release configuration and flash it
```

Add `BOARD=promicro` or `BOARD=promicro-uf2` to any target for the Pro Micro nRF52840. See [Pro Micro nRF52840](Boards). Add `APP=enocean-gateway` for the EnOcean gateway (DK or Pro Micro). `make test` runs the host tests of the chosen app.

On the UF2 boards (`promicro-uf2`, `enmt`, `enmt-dk`), `make build` and `make release` also write `<app>.uf2` (app and factory data) into the build folder, for example `firmware/enocean-gateway/build-release-enmt/enocean-gateway.uf2`. Copy it to the bootloader drive by hand, or let `make flash` / `make release-flash` do it.

On `enmt` and `enmt-dk`, `make ota` and `make release-ota` run a pristine build and write the Matter OTA image `<app>-<version>-<board>[-debug].ota` into the build folder, for example `make release-ota APP=enocean-gateway BOARD=enmt`. See [Matter OTA](Matter-OTA) for installing it.

The targets set up the SDK themselves through `scripts/ncs-env.sh`. For `west` by hand, run `source scripts/ncs-env.sh` first. The script uses the external drive if it's mounted and `/opt/nordic` otherwise. Set `NCS_ROOT` to use a different location. If `/opt/nordic` is a symlink, point `NCS_ROOT` at the real path instead, because the symlink breaks some linker script includes. It also points `NRFUTIL_HOME` at the nrfutil that ships with the VS Code extension, which `west flash` needs.
