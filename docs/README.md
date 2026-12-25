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

## Power and the transmit light

The 7-in-1 roof unit **charges its own battery**. The
[YT60233 specification sheet](https://images.thdstatic.com/catalog/pdfImages/d2/d2ac2aef-62e2-4bc8-a7a5-7b4bec9ae8dc.pdf)
shows a three-cell **3.6 V, 2,000 mAh NiMH pack** (about 7.2 Wh nominal).
The 100 × 70 mm panel is rated at 5.4 V and 200 mA at 38,000 lux.
That is about 1.08 W in bright light. The battery covers the night and
cloudy periods. The manual describes a plug inside the battery compartment
and gives no routine external charging procedure. The console's 5 V supply
is separate.

From indoors, try a minute of zoomed video of the outdoor unit.
[Item 10 in the sensor diagram](https://manuals.plus/m/999a16eeb5f434d617946258e6ee059e0b0ee3a9069730cc05efdafc7759aac3_optim.pdf#page=9)
is the LED that flashes when the unit transmits, normally every 20 seconds.
Seeing it flash would show that the sensor has power and attempts to
transmit. A distant LED can be hard to see in daylight. Neither the LED
nor these recordings can measure the remaining battery charge.

When the unit is safely accessible for service, check for shading, dirt
and a loose pack connector. VEVOR recommends a south-facing panel in the
UK, tilted to the setting nearest the local latitude, and cleaning with a
damp cloth every three months. If the LED stays dark on close inspection,
follow the [outdoor sensor troubleshooting steps](https://manuals.plus/m/999a16eeb5f434d617946258e6ee059e0b0ee3a9069730cc05efdafc7759aac3_optim.pdf#page=62)
before replacing the pack. No reset or battery inspection was done here.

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
| 433.920 MHz | 1.024 MS/s and 250 kS/s | 135 s and 95 s | Long mast fitted during the first run. No live match. Filtering later revealed a thermometer in both recordings. |
| 868.350 MHz | 250 kS/s | 110 s | Narrow scan during the return to the short mast. No valid packet. |
| 868.380 MHz | 2.048 MS/s | 130 s | Short mast confirmed. Repeating bursts near 868.34 MHz. No valid packet. |

As a separate check, protocol 263 decoded a
[public VEVOR recording](https://github.com/merbanan/rtl_433/issues/3020#issuecomment-2269393236)
with a valid checksum. An independent search for the same radio preamble
and checksum also succeeded on that file. This verifies the decoding method
on a known sample. It does not establish YT60233 compatibility or diagnose
the console or transmitter.

### Wider survey

The short mast stayed indoors behind the closed window. We recorded
overlapping windows sequentially at 2.4 MS/s and 40.2 dB gain, keeping
the central 2 MHz of each for comparison. Each 65 s run allowed about
three expected transmissions on a given frequency.

| Band | Receiver centres in MHz |
| --- | --- |
| 863–870 MHz | 863.86, 865.60, 867.35, 868.30, 869.10 |
| 902–928 MHz | 902.91, 904.77, 906.63, 908.49, 910.35, 912.21, 914.07, 915.93, 917.79, 919.65, 921.51, 923.37, 925.23, 927.09 |

All 19 recordings contained 64.2–65.0 seconds of samples, 20 min 23 s
in total. None produced a weather reading or a valid VEVOR checksum.
The tuner printed `[R82XX] PLL not locked!` once on each startup.
The same strong bursts near 868.3 MHz appeared at three different tuner
settings. No independent calibration was available for the quieter bands.

We used 83 weather and temperature decoders live with `-Y minmax`, then
replayed the IQ recordings with `-Y classic`. Both used `-Y autolevel`.
A separate search checked the known VEVOR preamble and checksum at 8 kHz
steps across each window, using 88 and 89 µs symbols. In an offline
comparison, the same search recovered the public sample at the centre
and 1 MHz to either side after resampling. This comparison checks the
software. It cannot establish the sensitivity of the antenna or tuner.

### A separate thermometer on 433.92 MHz

Narrowing the recording to the carrier near 433.919 MHz recovered three
reports at 12.72, 65.72 and 118.72 seconds. All passed the integrity check
in [rtl_433 protocol 73](https://github.com/merbanan/rtl_433/blob/25.12/src/devices/lacrosse_tx141x.c).
They shared a sensor ID and reported **4.0 °C, 71% relative humidity and
low battery** on channel 1. The low-battery flag belongs to this
thermometer. We have no battery reading for the roof unit.

The decoder calls this format `LaCrosse-TX141THBv2`. Other brands use it
too. To reproduce the first three decodes, shift the carrier to baseband,
low-pass filter with a 3.8–6.2 kHz transition, and decimate 1.024 MS/s
to 256 kS/s. For each 0.65 s clip, scale the 98th percentile magnitude to
92 counts in unsigned 8-bit IQ centred on 127.5. Run
`rtl_433 -c 0 -r clip_433.9192M_256k.cu8 -R 73 -Y level=-10 -F json`.
In the second recording, averaging the two copies of the pulse envelope
294 ms apart recovered the same reading at 35.64 s.

We then fitted the long mast for a 115.45 s recording covering
433.05–434.79 MHz, centred on 433.92 MHz at 2.4 MS/s and 40.2 dB gain.
The wide recording produced no direct decoder match or VEVOR checksum.
After filtering and decimating to 240 kS/s, the same thermometer appeared
at 48.409 and 101.409 s. Both reports passed the integrity check and gave
**4.1 °C, 71% humidity and low battery**. The 53 s interval and the data
format distinguish this transmitter from the expected 7-in-1 reports.

### Heating signals near 868.3 MHz

The main 868.3 MHz bursts are a strong match for **tado° heating traffic**.
There are tado° devices on site. [tado° confirms the 868 MHz link](https://support.tado.com/en/articles/3557440-how-does-the-tado-internet-bridge-communicate-with-other-tado-devices)
for its Internet Bridge systems. More specific evidence comes from comparing
the 868.380 MHz recording with the independent Freedo measurements.

| Measured locally | Published tado° behaviour |
| --- | --- |
| Two tones near 868.316 and 868.364 MHz, about 50,000 symbols/s | [Two-frequency modulation at 49.99 kbaud, about 25 kHz either side of the centre](https://github.com/CappyT/freedo/blob/2f598cc99453aee3fa106c1bcc2b9e11a67962eb/hardware/radio/README.md#L326-L328) |
| 21 frames spanning 79.34 ms or 254 spanning 1.004 s, starts 3.97 ms apart | [The bridge wakes devices with 21 or 254 frames at 4 ms intervals](https://github.com/CappyT/freedo/blob/2f598cc99453aee3fa106c1bcc2b9e11a67962eb/docs/PROTOCOL.md#L2425-L2433) |
| A separate 10.1 ms burst every 3 s, first seen 0.92 s into the recording | [A device searching for its coordinator can send a 10 ms request every 3 s](https://github.com/CappyT/freedo/blob/2f598cc99453aee3fa106c1bcc2b9e11a67962eb/docs/PROTOCOL.md#L2780-L2785) |

Some busy periods also line up 20 seconds apart. In two
recordings, all six of those samples had a symbol rate near 50 kbaud and
five showed the same 3.97 ms spacing. Timing alone cannot confirm a
weather report, identify a particular thermostat or show that a tado°
device has lost contact. No heating settings were changed.

### Filtering the heating traffic

We decoded the public radio framing in four saved recordings, using
[Freedo’s measured radio settings](https://github.com/CappyT/freedo/blob/2f598cc99453aee3fa106c1bcc2b9e11a67962eb/hardware/radio/README.md#L326-L328)
and the [TI CC1101 packet checksum](https://www.ti.com/lit/an/swra111e/swra111e.pdf).
The receiver looked for the repeated D391 sync word at 49.99 kbaud, read
the length and checked the CRC-16. We used only times, lengths and frame
types. No heating payload was decrypted.

| Centre | Duration | Frames passing CRC | Strong activity outside these frames |
| --- | ---: | ---: | ---: |
| 868.380 MHz | 129.280 s | 7,596 | 68.5 ms |
| 868.300 MHz | 64.662 s | 4,186 | 1.0 ms |
| 868.350 MHz | 110.100 s | 7,903 | 70.0 ms |
| 868.180 MHz | 69.888 s | 2,385 | 58.0 ms |

Of 22,070 valid frames, 21,603 matched the 12-byte wake-up format.
The rest comprised 315 data frames, 151 acknowledgements and one beacon.
The first seven three-second bursts in the 868.380 MHz recording were
valid 52-byte broadcasts. Their purpose and sender remain unconfirmed.

We measured power across 868.250–868.410 MHz in 0.5 ms bins and counted
bins more than 6 dB above each recording's median. Of 88.59 s of strong
activity, **99.78% overlapped verified frames** including a 0.1 ms margin
on each side. The remaining 197.5 ms included gaps in wake-up sequences
and a brief downward frequency sweep. No recording contained three
remaining bursts spaced 20 s apart within 0.1 s.

On temporary copies we blanked those frame times and replayed both
decoder modes with all 83 weather and temperature protocols. We also
repeated the separate VEVOR pattern search. Neither approach recovered a
weather reading. Blanking also hides simultaneous transmissions. A weak
signal or an unsupported sensor format could still go undetected.

## Next check

If the LED is visible, compare the flash times with a fresh 868 MHz
recording using the short mast. Look for bursts at the same delay after
several flashes. If the console still works, record any saved all-in-one
sensor ID before trying to pair again.
