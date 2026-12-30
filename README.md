# Biopotential front-end

A single-channel analog front-end for muscle and brain signals (EMG and EEG), built from individual parts: instrumentation amplifier, active filtering and gain, and a 16-bit converter read by an Arduino. Each stage was built and measured on its own before it was connected to the next.

| Result | Value |
|---|---|
| Total gain (first build) | about 740 (9.2 x 80) |
| Passband (design) | 16 to 160 Hz |
| Reference | 1.64 V (target 1.65 V) |
| Noise at the amplifier output after debugging | about 0.6 mV RMS, down from about 18 mV |

## How it works

```
electrodes -> INA333 -> high-pass -> gain stage -> low-pass -> ADS1115 -> Arduino Uno
```

Everything runs from 3.3 V, so the signal sits on a buffered 1.65 V reference and can swing both ways.

| Stage | Parts | Design | Measured on the first build |
|---|---|---|---|
| Reference | Resistor divider, LMC6482 buffer | 1.65 V | 1.64 V |
| Amplifier | INA333 | gain of 10 | gain of 9.2 |
| High-pass | 10 nF, 1 MOhm | 16 Hz | blocks DC |
| Gain stage | LMC6482, 1 MOhm and 10 kOhm | gain of 101 | gain of 80 |
| Low-pass | 100 kOhm, 10 nF | 160 Hz | frequency response not swept |
| Converter | ADS1115, 16-bit, differential | up to 860 samples/s | I2C checked with a logic analyzer |

The filters keep roughly 16 to 160 Hz, which covers much of the muscle signal and blocks the slow drift from the electrodes.

## Build and test

### Step 1: converter

I connected the ADS1115 to an Arduino Uno and read a known 3.3 V input. Then I captured the I2C lines with a logic analyzer and decoded them in PulseView. The capture shows the Arduino talking to the chip at address 0x48.

![Logic analyzer capture of the I2C traffic](docs/step1/pulseview_result.png)

<img src="docs/step1/Step1_breadboard.jpeg" width="420" alt="ADS1115 on a breadboard, connected to an Arduino Uno and a logic analyzer">

### Step 2: amplifier

I tested the INA333 alone with a small known voltage from a resistor divider.

| Measurement | Value |
|---|---|
| Reference | 1.70 V |
| Input difference | 16 mV |
| Output difference | 147 mV |
| **Gain** | **about 9.2** (target was 10) |

### Step 3: filters and gain stage

I measured the gain stage with a 1.77 mV input. The output was 159.5 mV, and 17.4 mV of that was offset, which gives a gain of about 80. The design value was 101. I think resistor tolerance explains the difference, but I haven't confirmed it.

## Problems I found and fixed

| Symptom | Cause |
|---|---|
| Amplifier output stuck at the supply rail | Both inputs were floating |
| Reference read 3 V instead of 1.7 V | This breadboard's ground rail is split in the middle |
| Gain stage stuck at 3.3 V, with 1.5 V on its negative input | The low-pass was wired to the op-amp's input instead of its output, one row off. I worked back from the 1.5 V to a 100 kOhm path to ground |
| About 18 mV of noise at the amplifier output | The converter's reference input was floating. Fixing it cut the noise to about 0.6 mV RMS |

The amplifier wiring and gain tuning are in the [step 2 notes](docs/step2/step2_notes.txt).

## Parts

- Arduino Uno
- ADS1115 breakout
- INA333 module (WCMCU-333)
- LMC6482 dual op-amp
- 3M Red Dot electrodes
- Multimeter (AstroAI AM33D)
- 24 MHz 8-channel logic analyzer, with PulseView

## Run it

1. Install the **Adafruit ADS1X15** library in the Arduino IDE.
2. Wire the ADS1115: VDD to 5V, GND to GND, SCL to A5, SDA to A4, ADDR to GND.
3. Upload `firmware/ads1115_read/ads1115_read.ino`. It is based on Adafruit's example sketch.
4. Open the Serial Monitor at 9600 baud. It prints the voltage on all four inputs once a second.

## Folders

- `firmware/`: Arduino code
- `docs/`: notes, photos and captures for each step

## Current status

The electronics are built and measured as described above. Recording from electrodes is still in progress: after the board was rebuilt with a cleaner layout, stage 2 measured a gain near 5 instead of the 80 from the first build. A forearm muscle signal has not been captured yet.

## Safety

This is not a medical device. When electrodes are on a person, run it from a battery or a laptop that is unplugged from the wall.

## License

See [LICENSE](LICENSE).
