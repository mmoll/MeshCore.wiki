# Build

base: $HOME

```
python3 -m venv meshcore
cd meshcore && source bin/activate
pip install -U platformio
git clone https://github.com/mmoll/MeshCore.git
cd MeshCore/
pio run -e RAK_4631_repeater
ls -l .pio/build/RAK_4631_repeater/
```

# HEX -> UF2

`~/meshcore/uf2/utils$`:
`./uf2conv.py -f 0xADA52840 -c -o /home/mmoll/meshcore/MeshCore/.pio/build/RAK_4631_repeater/firmware.uf2 /home/mmoll/meshcore/MeshCore/.pio/build/RAK_4631_repeater/firmware.hex`
