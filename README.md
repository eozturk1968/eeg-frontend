# Biopotential front-end

A single-channel circuit for reading the small electrical signals that muscles and the brain produce (EMG, and later EEG). I'm building it from scratch on a breadboard and testing each stage before adding the next.

**Status:** the full signal chain is built. On the first build I measured a gain of 9.2 in the amplifier and about 80 in the op-amp stage, or about 740 in total. I then rebuilt the board with a cleaner layout. I'm now finding out why a muscle squeeze doesn't show up at the output yet.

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
| Low-pass | 100 kOhm, 10 nF | 160 Hz | not swept yet |
| Converter | ADS1115, 16-bit, differential | up to 860 samples/s | I2C checked with a logic analyzer |

The filters keep roughly 16 to 160 Hz, which covers much of the muscle signal and blocks the slow drift from the electrodes.

## Roadmap

- [x] Read the converter over I2C and check it with a logic analyzer
- [x] Set and measure the amplifier gain
- [x] Build the reference, filters and gain stage, and read the output with the converter
- [ ] See a muscle signal (EMG) from the forearm
- [ ] Heartbeat (ECG)
- [ ] Alpha waves (EEG), which are far smaller than muscle signals
- [ ] Schematic and PCB in KiCad

## Results so far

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
- `hardware/` and `analysis/`: empty for now, for the schematic and the Python code

## Safety

This is a learning project, not a medical device. When electrodes are on a person, run it from a battery or a laptop that is unplugged from the wall.

## License

See [LICENSE](LICENSE).
