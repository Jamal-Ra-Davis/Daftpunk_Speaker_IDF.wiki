# Intro
The system can be flashed with a special MTE image that allows for connecting to the device over WiFi and running commands for testing and provisioning it via a python based command shell. 

_Note: The EPS32 does not have enough code storage space to included both the Bluetooth Audio and WiFi libraries, as such the MTE functionality was split out into a separate build_

## Enabling MTE mode
MTE mode can be enabled via menuconfig with the following sequence:
1. Open menuconfig: `idf.py menuconfig`
2. Navigate to `MTE Config` -> `Operation Mode` -> `Include WIFI in build`
![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/c8323de2-caee-49ab-b7cb-0d5bd31f69d1)
![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/a986de73-121d-420e-93c9-5652cccc63b0)
![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/04c98373-c0e1-46af-ad09-cae871440c9e)
3. Make sure `Include WIFI in build` is selected and press `S` to save and then exit

## Setup WiFi Credentials
1. Open menuconfig: `idf.py menuconfig` 
2. Navigate to `WiFi SSID` and replace `myssid` with your networks SSID info
![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/7c359df8-10d0-4914-9012-ffc1803c43fe)
3. Navigate to `WiFi Password` and replace `mypassword` with your networks SSID info
![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/f32951b4-64bb-42dd-8bc0-af57b761c654)
4. Press `S` to save and then exit


## Command Shell
### <u>Running Command Shell</u>
While the system is flashed with the MTE image, the system can be connected to via WiFi and execute test/provisioning commands it receives. The command shell can be used as an interface to send these commands. Note: The IP address of the unit will be displayed on the display as it boots.
- Navigate to `Scripts` directory inside `Daftpunk_Speaker_IDF`
- Run `cmd_test.py --ip <IP address of unit>` to open command shell
- Run the `help` command to see what commands are available. _Note: Commands are documented below_
    ![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/fab9a802-c645-4d31-b4db-9339146d874c)

### <u>Command Shell APIs</u>
### Echo Command
- **Description:** Sends string to device and echoes the response back
- **Command Format:** echo <echo_string>
- **Arguments:**
   - **echo_string:** String to be echoed back 
- **Usage:**

![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/c92c3998-589e-4282-9efb-6550199baff3)

### CRC Command
- **Description:** Calculates CRC-16 for a given input buffer
- **Command Format:** crc <input>
- **Arguments:**
   - **input:** Input string to be converted to bytearray and used to perform CRC 
- **Usage:**

![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/d8edcf87-77b4-468d-b2b3-f7bf00724bae)

### NVM Write
- **Description:** Writes specified file into fixed NVM location on device
- **Command Format:** nvm_write <file_path>
- **Arguments:**
   - **file_path:** Path of file to be written to NVM
- **Usage:**

![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/446e646c-5a85-4ff7-8024-557e10395c25)

### Write Audio Asset
- **Description:** Writes specified audio file to NVM on device. 

>_Note: Audio file must be in raw format (Signed 16-bit PCM, Little Endian, Stereo, 44.1KHz Sample Rate). See below for instructions on converting files with Audacity_
- **Command Format:** write_audio_asset <Audio ID (0 - 7)> <file_path> <filename_dev>
- **Arguments:**
   - **Audio ID:** Audio reference ID for the audio file.
   - **File Path:** Path of the audio file to be written to NVM
   - **File Name Device:** Name of the file saved into NVM's filesystem
- **Usage:**

![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/0de98125-c763-4ce7-806d-15d9ad6b1c34)

### Get Audio Meta Data
- **Description:** Prints audio metadata for each audio slot
- **Command Format:** get_audio_metadata
- **Arguments:** None
- **Usage:**

![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/2f67c5c7-592d-44d8-9dc4-b11cfbcc67e0)

### Play Audio Asset
- **Description:** Plays specificed audio file based on Audio ID
- **Command Format:** play_audio_asset <Audio ID (0 - 7)>
- **Arguments:**
   - **Audio ID:** Audio reference ID for the audio file
- **Usage:**

![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/e21c8965-1ed0-4912-b04e-044bdaf984bb)

### Erase NVM
- **Description:** Formats flash storage and erases all NVM data
- **Command Format:** nvm_erase_chip
- **Arguments:** None
- **Usage:**

![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/284f378b-57ad-4c99-9a66-39a17e755ec2)

## Converting Audio to raw with Audacity
- Open audio file with Audacity
- In lower-left corner, set `Project Rate (Hz)` to 44100
    
    ![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/8a379111-c90d-4ae9-9244-e4d762a70183)
- Navigate to `File` -> `Export` -> `Export Audio`
    - In the `Save as type:` dropdown, select `Other uncompressed files`
    - In the `Header:` dropdown, select `RAW (header-less)`
    - In the `Encoding:` dropdown, select `Signed 16-bit PCM`
    - Give the file a name and save

    ![image](https://github.com/Jamal-Ra-Davis/Daftpunk_Speaker_IDF/assets/5514722/c81c2e0a-3704-4b63-8a99-d643cb154ab0)
