# PreSonus-Studio24c-PipeWire

## Description
By default, PreSonus Studio 24c mono inputs appear as one stereo: Input 1 appears as Left Channel and Input 2 as Right Channel of the same one Stereo Input. Therefore connected microphone appears only in left or right channel. I have created a PipeWire config file that fixes the problem by creating new sources (via loopback modules).

## Setup
1. Get the device identifier

   - In the Terminal run the command `pactl list short sources`

   - Copy the second column that will be looking like `alsa_input.usb-PreSonus_Studio_24c_<YOUR_DEVICE_IDENTIFIER>.analog-stereo` - you will need to use `<YOUR_SERIAL_NUMBER>` later.
2. Create directories for the config: `mkdir -p ~/.config/pipewire/pipewire.conf.d`
3. Download the config file from this repository: [studio24c-mono-inputs.conf](.config/pipewire/pipewire.conf.d/studio24c-mono-inputs.conf)
4. Place the config file in the config path you've earlier created: `~/.config/pipewire/pipewire.conf.d`
5. Open config file with any text editor and replace `<YOUR_DEVICE_IDENTIFIER>` (in 2 places) with the real one from the 1st step of the instruction
6. Restart PipeWire (or just reboot): `systemctl --user restart pipewire pipewire-pulse wireplumber`

## Ways to verify
1. `pactl list short sources`  should now list our new sources as `studio24c_in1` and `studio24c_in2`
2. `pactl list sources | grep -A12 'Name: studio24c_in1'` should show `Channel Map: mono`
3. Record and listen the audio using new mono inputs. For example:

   - `pw-record --target studio24c_in1 /tmp/in1.wav`

   - Record some audio in the microphone (physical input 1)

   - Press `Ctrl+C` to stop recording

   - Listen the record `pw-play /tmp/in1.wav`
4. `pw-link -l` should list `capture.studio24c_in1:input_FL` and `capture.studio24c_in2:input_FR`

## Usage
To use proper mono inputs in any app always chose `Studio 24c Input 1 (mono)` or `Studio 24c Input 2 (mono)` as a source.

## Restore to default
To restore to default just delete the config file from the path (`.config/pipewire/pipewire.conf.d/`) and Restart PipeWire / Reboot

## Future updates
Currently ALSA doesn't have profile for PreSonus Studio 24c audio interface (last time I checked Dec-19-2026 on the Arch package page: https://archlinux.org/packages/extra/any/alsa-ucm-conf/files/). In the future if the profile appears there - this config becomes unnecessary and could be just deleted.

## Two more important points
- If you run into any problems - open an issue.
- And if you solve any problem yourself, or you think there is a reason for any change in the repo - feel free to send the reasonable PR.