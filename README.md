# Biopotential front-end

A single-channel circuit for reading the small electrical signals that muscles and the brain produce (EMG, and later EEG). I'm building it from scratch on a breadboard and testing each stage before adding the next.

**Status:** the converter and amplifier work. I'm building the filter stage now.

## How it works

```
electrodes -> INA333 amplifier -> filters -> ADS1115 converter -> Arduino Uno -> Python
```

| Stage | Part | Status |
|---|---|---|
| Convert | ADS1115, 16-bit, over I2C | Working, checked with a logic analyzer |
| Amplify | INA333 instrumentation amplifier | Working, gain of about 9.2 |
| Filter | Op-amp high-pass, gain and low-pass stages | In progress |
| Read the amplifier with the converter | INA333 into ADS1115 | To do |
| Record EMG | Forearm electrodes | To do |
| Analyze | Python | To do |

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

Two problems that taught me the most:

- **Floating inputs:** the output sat at the supply rail until I wired both amplifier inputs.
- **Split ground rail:** the reference read 3 V instead of 1.7 V, because this breadboard's ground rail is broken in the middle.

The full wiring, gain tuning and fixes are in the [step 2 notes](docs/step2/step2_notes.txt).

## Parts

- Arduino Uno
- ADS1115 breakout
- INA333 module (WCMCU-333)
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
