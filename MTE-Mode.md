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


- Enabling MTE mode via menuconfig
- Setting up Wifi info
- Running Command Shell
- Shell commands and example usage

