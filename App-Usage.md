# Using the Fabrica-IO App

The Fabirca-IO App is designed to help configure your Fabirca-IO project in an easy and convenient way.
> [!NOTE]
> This app uses the esptool precompiled binaries for flashing over serial (USB flashing), check system compatibility [here](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html#binary-releases). All other functions of the app shouldn't share those limitations. If you need to flash over serial on an incompatible system, [install esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html#global-installation) and manually flash the generated firmware, or install [Platform-IO for VS Code](https://github.com/FabricaIO/FabricaIO-esp32hub/wiki/Initial-Setup#toolchain) and open the project folder (after building) and flash from there.

> [!CAUTION]
> This app is currently in very early development. It is unoptimized, unrefined, and subject to frequent and potentially breaking changes. There is no input validation, so this app should be used with caution.

## Setup
1. Docker is required for this app, follow these instructions to install either the [Docker Engine](https://docs.docker.com/engine/install/) (not available for Windows) or [Docker Desktop](https://docs.docker.com/desktop/).
2. Install app from the [releases](https://github.com/FabricaIO/FabricaIO-App/releases) page.
3. Launch the app and, from the [Project Menu](#project-menu), select an empty folder as the project directory. You may need to create new empty folder.
4. Setup the project directory from the [Project Menu](#project-menu).

## Usage
When first started, the app will show you a blank project canvas with a menu at the top. The functions are, from left to right:
1. `Hamburger Menu` (three horizontal lines): Click this to show or hide the drawer containing devices that can be added to your project.
2. `Project`: This menu is used to configure the settings for your project (see [below](#project-menu)).
3. `Flash Firmware`: This menu is used compile and upload (flash) the firmware to a device (see [below](#flash-firmware-menu))
4. `Help`: This menu contains information about the app and access to updates (see [below](#help-menu))
5. `Current project folder`: This shows the directory of your currently selected project, or blank if none has been selected yet.
6. `Build Project`: This will write the configuration to the selected project folder and compile the project.

> [!NOTE]  
> Building the project, especially after changing the project folder or after an update, may take a while as it downloads, installs, and configures PlatformIO. Please be patient.

### Project Menu
This menu contains a number of options to configure your project. They are as follows:
1. `Open Project Directory`: Let's you select the project directory. This should either be an empty folder, or an existing project folder.
2. `Setup Project Directory`: If used with an empty folder this will setup the folder as a new Fabrica-IO project. If used with a folder that had previously already been setup as a Fabrica-IO project, then this will update it to the latest version. Only an empty folder or an existing Fabrica-IO project should be used with this option, otherwise there could be unpredictable results.
3. `Save Project`: Saves the project to a JSON file.
4. `Save Project As`: Lets you pick a new file to save the project to.
5. `Load Project`: Loads a project from a JSON file.
6. `Board`: Shows the currently selected board and lets you select a different or custom board. Note that a board definition can work for multiple different boards as long as they're similar enough.
7. `Partition Map`: Allows entering a partition map CSV for the ESP32 device. This can either be the name of [predefined partition map](https://github.com/espressif/arduino-esp32/tree/master/tools/partitions), or the relative path (from the project directory) to a custom partition map CSV.
8. `Storage System`: Changes the storage system used. Either using the internal flash storage (default) or an SD or MMC card connected through SPI or SDIO.
9. `WiFi`: Shows the current WiFi configuration. For more details see [below](#wifi-config).
10. `Quit`: Closes the app

> [!IMPORTANT]
> If want to change the partition map, you must [flash over serial](#flash-firmware-menu). OTA updates cannot update the partition map.

> [!IMPORTANT]
> For ESP32-S3 and ESP32-C3 based boards a partition map **must** be defined. If the device fails to boot after flashing it may be failing to mount the LittleFS storage due to not having a SPIFFS partition in the partition map for the board definition. To resolve this, specify a partition map and build/flash again. A full list of predefined partition maps can be found [here](https://github.com/espressif/arduino-esp32/tree/master/tools/partitions), use one that matches your flash storage size, e.g. for devices with `4MB` of flash storage (the most common), `default.csv` or `min_spiffs.csv` can be used, for devices with `8MB` of flash, use `default_8MB.csv`, etc... If the problem persists, try flashing from PlatformIO directly by setting up the [toolchain](https://github.com/FabricaIO/FabricaIO-esp32hub/wiki/Initial-Setup#toolchain) and opening your project folder in Visual Studio Code.

#### WiFi Config
The `Auto` config mode, which is default, will have the device hub allow for on-the-fly association with a WiFi network ([see the ESp32Hub documentation for deatials](https://github.com/FabricaIO/FabricaIO-esp32hub/wiki/WiFi-and-Web-Interface#connecting-to-wifi)) or dynamically moving between being a WiFi client or access point. In `Client` mode you can specify a WiFi network and password and the device hub will always try to connect to the specified network first, falling back the dynamic behavior if that fails. However, any new network details entered will **not be saved**, and after a reboot the device will again look for the preconfigured WiFi network. In `Access Point` mode the device hub will always start as a WiFi access point, broadcasting its own network for others to connect to. In all cases, you need to make sure the password is long enough or it will not work. Try to use a password of least ten characters to be safe.

> [!WARNING]
> While the WiFi network details entered into the builder app are not exported when a project is saved, the WiFi credentials will be written to the [main.src](https://github.com/FabricaIO/FabricaIO-esp32hub/blob/main/src/main-example.bak) file in the project directory in plain-text when the project is built, so care should be taken not to share the project directory in any way that could expose those credentials.

### Flash Firmware Menu
1. `Serial Port`: Allows the selection of a serial port to use for uploading.
2. `Upload Firmware`: Attempts to upload the firmware to the device at the chosen port (see the notes below for issues with or after uploading).
3. `Monitor Serial Output`: This will open a window to show the output of the serial port selected above.
4. `OTA Target`: Sets the details for the OTA target device. This will be the address (either an IP address like `192.168.1.26` or domain name like `fabricaio.local`) and the user name and password for the device's web interface/API.
5. `Perform OTA Update`: Attempts to upload the built firmware to the OTA target. Note that a device must already have been configured once with a serial upload to work.

> [!NOTE]
> If you have trouble uploading over serial on Linux, you may need to add yourself to the dialout group using this command from the terminal: `sudo useradd -aG dialout $USER`. You will need to log out/log back in or restart the computer to apply this fix.

> [!NOTE]
> The serial monitor on Windows can be a bit flakey, so for best results reset the ESP device (or plug it in) just before opening the serial monitor. If you reset the device while the serial monitor is open, you may need to close and then reopen it.

### Help Menu
1. `Documentation`: Opens app documentation.
2. `Auto Update Enabled/Disabled`: Enables or disables automatic update checking on app start.
3. `Check for Updates`: Forces an update check, as described [below](#updates).

### Adding a Device
The device drawer (accessed from the hamburger menu in the upper left corner) allows you to import devices, and add devices to your project. A device can be imported from any GitHub repository with the appropriate `library.json` file. To import a device, click the button and paste the URL to the GitHub repo (e.g. https://github.com/FabricaIO/actor-GenericOutput).

You can add devices to your project by clicking the appropriate button on a device in the drawer. This will add a copy of that device to your project canvas. If the device has any configurable parameters, there will be tabs at the top labeled `Constructors` which will allow to select, and configure, a set of parameters for the device. Please refer to the documentation in each device repository, which can be found by clicking the `Details` button, for details on their configurations.

When you've configured your project with all the devices and settings, you can save and/or build your project. After saving, you can also share the saved `.json` file so others can replicate your project.

## Updates
The app will automatically check for updates when it's started, if enabled, and automatically download and install updates if they're available. If you want to trigger an update check manually you can do so from the [help menu](#help-menu). You can also manually install updates by downloading them from the [releases](https://github.com/FabricaIO/FabricaIO-App/releases) page.