## Impulse Responses from Resident Evil Village

This repository contains 86 impulse responses captured in Resident Evil Village, including locations inside House Beneviento and the iconic Castle Dimitrescu.

The collection is not yet complete and will be expanded over time.

## How were these impulse responses captured?

Using **ACE (Atmos Capture Engine)**.

ACE is my Atmos Capture Engine, which interfaces directly with the game's Wwise audio engine. It allows me to mute all other audio sources and play an exponential sine sweep (ESS) through the game's acoustic environment.

The resulting audio signal, including spatial reflections and reverberation, is captured and processed through deconvolution using an inverse sweep to obtain the impulse response.

The impulse responses can then be used in convolution reverb plugins.

## Technical specifications

- 86 impulse responses
- 48 kHz sample rate
- 32-bit IEEE floating-point WAV
- Stereo
- Embedded cover artwork

### IR's in Ableton (don't forget to turn the volume on):

https://github.com/user-attachments/assets/b5aeca96-8c96-4d60-8f80-18a42b3f610e

ACE has not been publicly released yet, but here is a screenshot of the application:

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/b5509958-e8b3-4a79-98b7-9ea1f45c3ae9" />

---

## Acoustic analysis

Here is a waterfall analysis of one of the captured impulse responses using Room EQ Wizard (REW), showing its frequency-dependent decay:

<img width="1596" height="833" alt="Waterfall analysis" src="https://github.com/user-attachments/assets/6212863e-ae3e-44cb-adbd-81f40fabe38f" />

## Visual location reference

Each WAV file contains embedded cover artwork showing the exact in-game position where the impulse response was captured.

<img width="752" height="421" alt="Impulse responses with embedded location artwork" src="https://github.com/user-attachments/assets/cc1ba7e0-20d2-46cb-ac85-1fe492a81e5d" />
