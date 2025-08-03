# ZMK Module Template

This repository contains a template for a ZMK module, as it would most frequently be used. 

## Usage

Read through the [ZMK Module Creation](https://zmk.dev/docs/development/module-creation) page for details on how to configure this template.

## More Info

For more info on modules, you can read through  through the [Zephyr modules page](https://docs.zephyrproject.org/3.5.0/develop/modules.html) and [ZMK's page on using modules](https://zmk.dev/docs/features/modules). [Zephyr's west manifest page](https://docs.zephyrproject.org/3.5.0/develop/west/manifest.html#west-manifests) may also be of use.

## How I call it to run locally:

cd /home/cox/Development/zmk/
source .venv/bin/activate
cd app/

west build -p -b seeeduino_xiao_ble -- -DSHIELD=apiaster_dongle -DZMK_EXTRA_MODULES="/home/cox/Development/zmk_nordic_dongle_module"

## ToDo:

Change the device from XIAO to Nordic NRF52840 Dongle
How? No idea!
