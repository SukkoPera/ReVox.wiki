# ReVox

For the Commodore 16, 116, and Plus/4

**User Manual**

ReVox hardware design and documentaton © 2023 SukkoPera. ReVox is Open Hardware. The hardware design files and technical documentation are available at https://github.com/ SukkoPera/ReVox. They may be used, modified, manufactured, and distributed in accordance with the license terms included in the repository.

ReVox User Manual © 2026 Spektro is licensed under Creative Commons Attribution–ShareAlike 4.0 International (CC BY-SA 4.0) license.

**Disclaimer**

THIS HARDWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED. THE DESIGNER SHALL NOT BE LIABLE FOR ANY DAMAGES ARISING FROM THE USE OF THIS HARDWARE.

# 1. Introduction

ReVox is an Open Hardware sound card designed to enhance the audio experience on the Commodore 264 Series computers. It plugs into the computer’s memory expansion port and provides an 8-bit Digital-to-Analog Converter (DAC) that ensures crystal-clear digital sample output in demos, games, and multimedia applications.

ReVox is compatible with the Commodore 16, Commodore 116, and Commodore Plus/4 computers.

The device is powered via the memory expansion port, eliminating the need for an external power source, and it supports plug-and-play functionality for easy installation. ReVox is an excellent choice for users seeking to upgrade their audio experience with high-quality, versatile, and user-friendly sound card solutions.

# 2. System Requirements

* Commodore 16, 116, or Plus/4 computer
* 16 kB of RAM
* Available memory expansion port
* Amplified speakers, headphones, or recording equipment

# 3. Hardware Overview

# 4. Setting Up

1. Turn off your computer before inserting or removing the ReVox cartridge.
2. Insert the ReVox cartridge carefully and firmly, with the label side up, into the memory expansion port on the back of your computer.
3. Turn the computer on. The BASIC start screen should appear. If the screen remains blank, turn the computer off and on again. If the screen is still blank, turn the computer off and remove the ReVox cartridge. Carefully reinsert the cartridge and try again.

**Warning:** Do not insert or remove ReVox while the computer is powered on.

# 5. Programming ReVox

ReVox provides a single-channel 8-bit digital-to-analog converter (DAC) intended for straightforward, CPU-driven audio playback. Software must explicitly implement support for ReVox, as no automatic audio handling is provided by the hardware.

Audio samples are played by writing sample data to the ReVox output register with precise timing. ReVox does not include a sample buffer or DMA support; therefore, all sample playback is performed directly by the CPU. As a result, the achievable playback rate depends entirely on the available system resources. In practice, typical playback rates range approximately from 6 kHz to 20 kHz.

Sound quality is influenced not only by the selected playback rate, but also by how accurately writes to the ReVox register are timed. To achieve the best possible audio quality, screen updates and other CPU-interrupting activities should be disabled during playback. Precise timing is typically implemented using a hardware timer.

ReVox features two registers, both of which are connected to the same DAC. The device supports unsigned 8-bit PCM sample data. Values written to the registers must be 8-bit unsigned integers in the range 0–255. The registers are write-only; the DAC state cannot be read back from the hardware.

A sound sample stored in RAM can be played back using the
following procedure:

1. Load a pointer to the sample data in RAM.
2. Repeatedly write sample bytes to a ReVox register.
3. Maintain a constant delay between writes to control the playback rate.
4. Stop playback when the end of the sample is reached.

Below is a listing of the PlaySample subroutine, which demonstrates how to play an audio sample stored in RAM using ReVox.

## 5.1 Sample Playback Routine

PlaySample is a subroutine that plays an 8 bit unsigned PCM sample with the supplied sample rate. The subroutine accepts two parameters: pointer to sample data and sample rate.

Sample data must be located at the start of memory page, and it can contain only the sample values between 0-254. Value 255 is an end-of-sample mark, that tells to PlaySample where the sample data ends.

Before calling the subroutine, the high byte (Most Significant Byte, MSB) of the sample data address must be supplied in .A (accumulator) and sample rate in .X (X register).

### 5.1.1 Defines
### 5.1.2 How It Works?
### 5.1.3 PlaySample Listing
### 5.1.4 How to Use PlaySample?


# 6. Limitations

* Monophonic sound, one audio channel
* No audio buffering
* No DMA support

# 7. Safety and Handling

* Always power off before connecting or disconnecting the device
* Avoid excessive force when inserting into the memory expansion port
* Keep the device away from moisture and static electricity

# 8. Technical Summary
# 9. Troubleshooting
# Appendices
## Appendix A. ReVox Memory Map
## Appendix B. Sample Rate
## Appendix C. Glossary