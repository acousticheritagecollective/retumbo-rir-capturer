<picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/retumbo-logo-white.svg"><img src="docs/brand/retumbo-logo-black.svg" alt="Retumbo, acoustics for the masses" width="460"></picture>

# Retumbo: The Capturer

**Acoustics for the masses.** Impulse response recorder, v.1.5.

Record the impulse response of a space or an audio device from the browser. It plays a test signal, records it through one or more microphones, calculates the response of each input and exports it as WAV.

It is part of the Retumbo project, and works on its own. [Retumbo](https://github.com/acousticheritagecollective/retumbo-rir-estimator) estimates the response of a virtual space. The Capturer measures a real one.

By the Acoustic Heritage Collective.

![The result of a measurement: decay curve, parameters and export formats](docs/result.png)

## Install

There is nothing to build or install. Upload the whole folder to your web host, for example `/capturer/`.

The address must start with `https://`, because browsers only allow microphones on secure pages. On your own computer you can also use `http://localhost`.

Use **Chrome or Edge on a computer**. They let you choose the output device and save directly in a folder. In Firefox and Safari the output is the one selected in the system, and files go to your downloads.

Recordings stay on your computer and are never uploaded.

For step by step instructions, recipes for each kind of place and solutions to common problems, see the [user guide (PDF)](docs/User_Guide.pdf). The **User guide** link in the app opens the same file, so upload the `docs` folder next to `index.html`.

## Quick start

1. **Audio:** press **Detect audio devices** and allow the microphone. Choose input, output and channels.
2. Leave the format on **Match the system**, so that nothing is converted. The app shows the real rate of both devices.
3. Press **Play test noise**. Start low and raise it until the inputs reach the marked zone, between −24 and −6 dBFS. If they stay low, raise the preamp of the interface.
4. **Signal:** choose a method and the recommended values for your place.
5. **Session:** write the project name, choose a folder and add a tag, for example `BACK`.
6. Check the list **Before you measure**: a green tick is ready, a red cross is still to do. Press a line to go to its settings.
7. Press **MEASUREMENT** and keep quiet until it ends.
8. Read the checks above the graph, then **Export** or **Discard measurement**.
9. Choose **New measurement** or **Save and close**.

To practise without equipment, choose **Simulated room** as the audio engine.

![Input and output levels while the test noise plays](docs/levels.png)

> Protect your ears and loudspeakers. A sweep is loud and has strong high frequencies. Start with a low level, and warn anyone nearby.

## Audio engine

A browser always uses the audio engine of the system: Core Audio on macOS, WASAPI on Windows, PipeWire or ALSA on Linux. **It cannot use ASIO.** How many inputs it receives depends on the browser, the system and the driver. The app shows the inputs it really gets.

A page cannot change the sample rate of the system, but it can read it. **Match the system** records at the rate of the input. If input and output run at different rates, the app tells you: set both to the same one in Audio MIDI Setup (macOS) or in the Sound settings (Windows), and press **Detect again**. The app also measures the bit depth that really arrives.

For ASIO, more channels, true 24-bit or a field recorder, choose **Another recorder or DAW**:

1. Download the test signal.
2. Play it and record all the microphones at once, in one multichannel WAV without processing.
3. Import the WAV. The app finds the signal in it and calculates every channel.

Keep the same signal settings between the download and the import.

## If something does not work

- **The folder button is missing:** the browser cannot write in a folder. Files go to your downloads. Use Chrome or Edge on a computer.
- **The folder is not accepted:** browsers refuse Desktop, Documents or Downloads themselves. Create a new folder inside one of them and choose it.
- **The app says that the input is silent:** the system may be blocking the microphone even if the page has permission. On macOS, open System Settings, Privacy & Security, Microphone, turn on the browser, quit it and open it again. In Windows, open Settings, Privacy, Microphone, and allow desktop apps.
- **Nothing arrives at the chosen input:** look at the meters. The app tells you which inputs have sound.

## Methods

| Method | Use it for | Take care |
|---|---|---|
| Exponential sweep | Almost everything. It separates the distortion of the loudspeaker | Sudden noises during the sweep |
| Linear sweep | High frequencies, electronic devices | Weak in the low range |
| MLS | Steady background noise, long averages | Distortion, and anything that moves |
| Clap, balloon, starting pistol | Places without power or a loudspeaker | The result includes the colour of the source. A clap has little bass |
| Click from the loudspeaker | Reverbs, pedals, plug-ins | Too weak for most rooms |

Each method has recommended values and accepts your own: range, duration, repetitions and safety time. The safety time must be longer than the reverberation. **Countdown** gives you time to leave the room.

**Loopback:** leave it on None unless you have the cable. Connect an output of the interface directly to a free input, not the one of the microphone, and select it. The app removes the delay of the system and shows the true travel time and distance of the direct sound.

**Makeup gain** adds level to the signal, up to 0 dBFS. After that, raise the interface or the amplifier.

## Files

Each measurement is named `Project_date_time_tag`, for example `Chapel_2026-12-30_10-15-42_BACK`. Without a tag, it is numbered 01, 02, 03 and so on.

| Format | Inputs | Contents |
|---|---|---|
| Mono | 1 or more | One file per input |
| Stereo | 2 or more | The first two inputs |
| Ambisonics A | 4 | Capsules in this order: FLU, FRD, BLD, BRU |
| Ambisonics B | 4 | AmbiX (ACN, SN3D), converted from A without capsule correction |
| Multichannel | 3 or more | All inputs in one file |
| RAW | 1 or more | All inputs, untrimmed and at their real level, at the recorded rate, with at least 24 bits by default |

- All formats except RAW can be converted to other sample rates and to 16-bit, 24-bit or 32-bit float.
- All channels of a measurement are trimmed at the same point and get the same gain, so the differences between microphones are kept.
- You can also save the original recording and a CSV with the parameters.
- `Project.capture.json` keeps the settings, notes and list of measurements. **Open session** continues a project.
- For Ambisonics A, connect the capsules to the inputs in the order above. If your microphone comes with its own converter, export A and use it, because it corrects the capsules.

## Results

The app shows EDT, T20, T30, C50, C80, D50 and Ts by octave band, the energy decay, the frequency response and the recording. It removes the background noise before calculating the decay. A dash means that the noise did not allow a reliable value: T20 needs 35 dB of range and T30 needs 45 dB.

It also warns you about clipping, low level, a tail that was cut, lost audio, distortion and inputs that seem disconnected.

## Checks so far

| Check | Result | Expected |
|---|---|---|
| T30 at 1 kHz of a synthetic response, sweep and MLS | 1.21 s and 0.81 s | 1.20 s and 0.80 s |
| Position and level of the direct sound and one reflection | exact to the sample, within 3% | synthetic response |
| Harmonic distortion of a known device | 1.00% | 1% |
| Full measurement in the browser, simulated room | T30 1.40 s | 1.40 s |
| Imported 6-channel recording with an unknown start | T30 1.71 s | 1.70 s |

These checks use synthetic rooms. It has not yet been tested with real audio interfaces, or compared with other measurement software.

## Limitations

- Different input and output devices have different clocks, which blurs long signals. Use one interface for both.
- Some browsers deliver 16-bit audio whatever the interface can do. The app warns you when it detects it.
- Parameters depend on the loudspeaker and microphones. For standard results you need an omnidirectional source and several positions, as in ISO 3382.
- The frequency response includes the loudspeaker and the microphone.
- The level is relative. The app is not a calibrated sound level meter.

## Repository contents

```
index.html                 the complete app
docs/                      user guide, screenshots and logos
LICENSE                    MIT licence
THIRD_PARTY_LICENSES.txt   licence of the embedded font
```

## License

MIT. See [LICENSE](LICENSE). The font has its own licence, in `THIRD_PARTY_LICENSES.txt`.
