# Build

base: `$HOME/mystuff/gitrepos/meshcore`

```
python3 -m venv venv
cd venv && source bin/activate
pip install -U platformio
cd ../MeshCore/
export DISABLE_DEBUG=1
export FIRMWARE_VERSION=v1.16-mmoll1
./build.sh build-firmware RAK_4631_companion_radio_ble (RAK_4631_repeater RAK_3401_repeater)
```

# HEX -> UF2

`~/meshcore/uf2/utils$`:
`./uf2conv.py -f 0xADA52840 -c -o /home/mmoll/meshcore/MeshCore/.pio/build/RAK_4631_repeater/firmware.uf2 /home/mmoll/meshcore/MeshCore/.pio/build/RAK_4631_repeater/firmware.hex`
