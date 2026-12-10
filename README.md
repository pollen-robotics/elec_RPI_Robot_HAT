# "RPI_Robot_HAT" Electronic Board

> "RPI_Robot_HAT" is a raspberry pi HAT designed for small/medium size robots. It has an IMU, Dynamixel connectors and audio. Its size fits a Raspberry PI zero.

<img src="./docs/img/elec_RPI_Robot_HAT.png" alt="3d view" width="400"/>

The RPI_Robot_HAT gathers:

- **IMU** over I2C + data fusion
- **Dynamixel motor communication**: both TTL and 485 to drive Dynamixel/Feetech motor (requires cable adaptation)
- **in/out audio device** with an integrated mems microphone. Wago connectors allows connection of loudspeaker and extra microphone.
- **expension Qwiic connectors**, 1 mm/3V3. Please refer to the schematic for knowing which can be use on you raspberry pi.

The RPI_Robot_HAT can be power from 5 to 28V. It is designed to use of the motor connector as an power input.


## Releases
| Release | Date       | Designer | Check  | Comments                               |
|---------|------------|----------|--------|----------------------------------------|
| A1      | 06/03/2026 | EB       | SN     | Initial drawing                        |
| B1      | 06/05/2026 | EB       | SN     |[fixed] Acc. is at 0x19 I2C address<br />[fixed] Soft reset of the audio DAC<br />[fixed] Ideal diode<br />[fixed] Know position of IMU<br />[update] Dynamixel_dir is based on Tx<br />[added] IMU can be disconnected<br />[added] IMU_IT is cabled<br />[added] Access to I2C0<br />[added] Switch off detection|
| C1      | 08/07/2026 | EB       | SN     | [fix] 3V3 on IO10/11<br />[fix] MOS direction of Ideal diode<br />[update] I2C3 is by default instead of reserved I2C|
| D1      | 06/10/2026 | EB       | Claude | [update] IMU is now LSM6DSV16XTR<br />[update] RS485 Driver<br /> [update] screwable terminals for audio|

## Audio setup

### 1. Enable I2S

Add or modify the following lines in `/boot/firmware/config.txt`:

```ini
dtparam=i2s=on
dtparam=audio=off
```

### 2. Device tree overlay

The overlay `tlv320aic3104.dts` must be compiled and installed (see file in firmware/ folder):

```bash
dtc -@ -I dts -O dtb -o tlv320aic3104.dtbo tlv320aic3104.dts
sudo cp tlv320aic3104.dtbo /boot/firmware/overlays/
```

Then add this line to `/boot/firmware/config.txt`:

```ini
dtoverlay=tlv320aic3x
```

### 3. Init script

`aic3104-init.sh` sets the PLL of the audio device (see file in firmware/ folder). ALSA handles the rest.

> We recommend a systemd service that runs this script at startup.

### 4. Set the output volume

```bash
amixer -c aic3104 sset 'PCM' 127,127
amixer -c aic3104 sset 'Line DAC' 118,118
amixer -c aic3104 sset 'Line' 0,0
```

To get the volume you want, raise `'Line'` from `0,0` up to `9,9`.

### 5. Play a sound

Check the device number with `aplay -l`. It can be `hw:0,0` instead of `hw:1,0`.

```bash
aplay -D hw:1,0 -r 44100 wake_up.wav
```

### 6. Set up the onboard microphone

Adapt the mappings to your use case.

```bash
# Enable Mic3R on the right PGA
amixer -c 1 set 'Right PGA Mixer Mic3R' on

# Disable the other Mic3 inputs
amixer -c 1 set 'Left PGA Mixer Mic3R' off
amixer -c 1 set 'Left PGA Mixer Mic3L' off
amixer -c 1 set 'Right PGA Mixer Mic3L' off

# Disable the Line1 inputs
amixer -c 1 set 'Right PGA Mixer Line1R' off
amixer -c 1 set 'Right PGA Mixer Line1L' off
amixer -c 1 set 'Left PGA Mixer Line1R' off
amixer -c 1 set 'Left PGA Mixer Line1L' off

# Sensitivity (setting it too high causes saturation)
amixer -c 1 set 'PGA' 20
```

> The recording may come out with two channels, with data only on the second one (the `sox` volume bars show this). When it is played back on the speaker, the volume is very low. We have not found a workaround yet.


## Basically
 - Designed with KiCAD 9.
