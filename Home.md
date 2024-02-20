## Notice: If you're trying to troubleshoot a problem, see the [common issues](https://github.com/pynch-tv/Nexa/wiki/Common-Issues) page.

# Installation
The easiest way to get started is to use the installer. This is found in the [releases](https://github.com/pynch-tv/Nexa/releases). The file is called `PynchNexaSetup-1.2.0.0.exe` (in this case version is `v1.2.0.0`).

**Note 1**: The installer does **not** add/remove/alter entries into the Registry and does **not** alter any other system settings (like Environment Variables, Path, ...).

**Note 2**: **No** personal information is kept in any way. **No** cookies are used. Nexa does not attempt to connect to the internet.

**Note 3**: The installer is self contained and has everything on-board to successfully install the software. Reason is that many audio video server are not connected to the internet at all, for safety reasons.

### Installer steps
These are the individual installer steps:

![Screenshot 2024-01-12 215545](https://github.com/pynch-tv/Nexa/assets/4082369/61cc0cd5-5244-450a-8cd0-de28d42a0dc3)

This is the Pynch Nexa EULA, read carefully and decided if you want to agree.

![Screenshot 2024-01-12 215600](https://github.com/pynch-tv/Nexa/assets/4082369/bf224a5c-939c-47b0-8882-12b4dda63d4c)

This is the EVS LinX EULA, read carefully and decided if you want to agree. Nexa ships with the EVS LinX libraries that require you to agree to the EVS EULA (as per their agreement).

![Screenshot 2024-01-12 215615](https://github.com/pynch-tv/Nexa/assets/4082369/6dcec635-79b2-4d46-b184-f2ae0eae6965)

Nexa can run as a Desktop application with a UI or as a Windows service - you decide here how to start. This can be changed later.

![Screenshot 2024-01-12 215630](https://github.com/pynch-tv/Nexa/assets/4082369/0c56efed-5dc2-4060-b176-e71f90727fe2)

Nexa can output Html for human consumption. To make the user experience recognizable to your organisation, you can spefify a service name and description, as well as landing page image and logo (displayed on all pages). By default 'vanilla' images are provided. The image are located in ProgramData folder (often `C:\ProgramData`) then `Pynch`, `Nexa `, `wwwroot`, `img`. Replace these images with yours. If the name differs, correct the names in the config.ini file.

![Screenshot 2024-01-12 215724](https://github.com/pynch-tv/Nexa/assets/4082369/3b91f200-5da5-4c5a-996b-4190aa4f2163)

The root address is empty by default, but can be replaced with prefix, that will be visible in the root url of the service. So if you make root `/abc` the service root will be `http://<your ip>:8080/abc/v1`.

The port is 8080 by default. If you change it later, you need to alter the http reservations as Administrator. See [here](https://github.com/pynch-tv/Nexa/wiki/Common-Issues#permissions-addressaccessdeniedexception).

![Screenshot 2024-01-12 215735](https://github.com/pynch-tv/Nexa/assets/4082369/d1b291f7-9b44-4a99-af0c-d54be2553bed)

All set, ready to run

![Screenshot 2024-01-12 215750](https://github.com/pynch-tv/Nexa/assets/4082369/0a9b2950-d30d-47f1-bdd8-bde63ff2c81c)

## Installed files and locations

Core files (64bit only) are located in the `<Program Files>/Pynch/Nexa` folder.

PlugIns (inclusing the EVS LinX libraries) is installed in `<ProgramData>/Pynch/Nexa` folder

User settings in `<disk>:\Users\<user>\AppData\Local\Pynch\Nexa`

# Uninstall

Uninstall from the App Settings