# DuckieWeather radio notes

The console label identifies a **VEVOR YT60233**. The console fell and
stopped receiving outdoor readings after reconnection. The roof unit was
untouched. DuckieWeather aims to receive its broadcasts directly so we can
check the outdoor sensor independently of the console.

[VEVOR’s UK specification](https://www.vevor.co.uk/weather-station-c_12074/vevor-7-in-1-solar-powered-wi-fi-weather-station-7-tft-with-outdoor-sensor-p_010459792132)
lists **868 MHz** for the UK/EU outdoor link and 915 MHz for US units.
The console uses 2.4 GHz for Wi-Fi. The [YT60233 manual](https://manuals.plus/vevor/yt60233-meteorological-station-manual)
gives a 20-second transmit interval for the 7-in-1 sensor. That makes passive
reception a useful check even when pairing fails. The exact carrier and
whether the sensor ever listens for a reply remain unverified.

## Receiver on dictator

On 21 December 2026, macOS saw one **Nooelec NESDR SMArt v5** on a USB hub,
vendor and product IDs `0bda:2838`. It opened as device `0`, an RTL2832U with
a Rafael Micro R820T-family tuner. Recheck the index if another radio is added.

Fit the **short black mast** to the magnetic base for 868 or 915 MHz. Stand it
upright near a window facing the roof sensor and away from the computer and
USB hub. The long black mast is for 433 MHz. The telescopic mast tunes by
length. See [Nooelec’s antenna guide](https://support.nooelec.com/hc/en-us/articles/360005814794-RF-Accessories-Balun-Antennas)
and [receiver specifications](https://nooelec.com/store/nesdr-smart.html).

## See the signal

[SDR++ 1.3.2](https://github.com/AlexandreRouma/SDRPlusPlus/releases/tag/nightly)
is installed in Applications on dictator (Apple silicon build, 18 November 2026).
Select **RTL-SDR**, set **868.300 MHz** and **2.4 MS/s**, set gain to **38.6 dB**,
mute the audio and press Play. The top trace shows power by frequency.
The waterfall below it shows when bursts occurred. The [nominal live span is 2.4 MHz](https://support.nooelec.com/hc/en-us/articles/360005805834-NESDR-Series).
The large readout follows the red tuning marker, which can move away from
the centre. Read the horizontal scale to locate the bursts.
Retune to see another band. Quit SDR++ before opening the dongle in a decoder.

## Try to decode the outdoor readings

The investigation used temporary Homebrew binaries for `rtl_433` 25.12,
`librtlsdr` 2.0.3 and `libusb` 1.0.30. These are local receiver tools.
DuckieWeather started at `20a3989` with a title and MIT licence, and has
no background receiver or app to start. If the decoder is absent, the
Homebrew install command is `brew install rtl_433`.

```sh
ioreg -p IOUSB -w0 | grep 'NESDR SMArt'
command -v rtl_433
rtl_433 -c 0 -R help 2>&1 | grep -i vevor
rtl_433 -c 0 -d 0 -f 868.38M -s 2048k -g 40.2 -Y minmax -Y autolevel \
  -R 263 -R 215 -M time:iso:utc:usec -M protocol -M level \
  -M stats:2:30 -F json -T 130
```

Run this on the computer with the USB receiver. Protocol 263 is
[VEVOR 7-in-1](https://github.com/merbanan/rtl_433/blob/25.12/src/devices/vevor_7in1.c).
It was written for a related model. Protocol 215 checks the related Emax
family. The tuning frequency sets the centre of the receiver window.

Look for repeated `Vevor-7in1` messages with `mic` equal to `CHECKSUM`, a
consistent `id`, plausible weather fields and approximately 20 seconds between
reports. A statistics line, an FSK count or a bright stripe alone cannot
identify the station. If the console still shows a saved ID under **Sensor
setting**, compare the all-in-one row with the decoded ID before deleting
anything. The separate CH1–CH7 rows are for additional sensors.

## What we heard on 21 December 2026

**No confirmed local VEVOR packets.** The antenna was indoors with a clear
view of the roof unit through a closed window about 10 m away. The effect
of the glass remains untested.

| Receiver centre | Sample rate | Requested time | Result |
| --- | --- | --- | --- |
| 868.300 MHz | 1.024 MS/s | 85 s | Initial scan before antenna confirmation. No valid packet. |
| 867.980 MHz | 250 kS/s | 100 s | Short mast confirmed during this run. No valid packet. |
| 868.180 MHz | 1.024 MS/s | 70 s | Strong intermittent signals around 868.3 MHz. |
| 915.000 MHz | 1.024 MS/s | 75 s | No VEVOR reading on the US frequency. |
| 433.920 MHz | 1.024 MS/s and 250 kS/s | 135 s and 95 s | Checked 43 weather-related decoders with the long mast fitted during the first run. No match. |
| 868.350 MHz | 250 kS/s | 110 s | Narrow scan during the return to the short mast. No valid packet. |
| 868.380 MHz | 2.048 MS/s | 130 s | Short mast confirmed. Repeating bursts near 868.34 MHz. No valid packet. |

In the final recording, seven short bursts started about 0.92, 3.92, 6.92,
9.92, 12.92, 15.92 and 18.92 seconds in. Their strongest tones were near
868.316 and 868.364 MHz. This three-second pattern differs from the
documented 20-second reporting interval. Longer overlapping transmissions
made the channel busy. We could not attribute either signal to the roof.

As a separate check, protocol 263 decoded a
[public VEVOR recording](https://github.com/merbanan/rtl_433/issues/3020#issuecomment-2269393236)
with a valid checksum. An independent search for the same radio preamble
and checksum also succeeded on that file. This verifies the decoding method
on a known sample. It does not establish YT60233 compatibility or diagnose
the console or transmitter.

For the next comparison, keep the short mast and receiver settings fixed.
If the console still works, first record any saved all-in-one sensor ID.
If the roof unit’s indicator is visible from indoors, check whether it
flashes every 20 seconds as described in the manual. Avoid a factory reset
while checking for a saved pairing.
