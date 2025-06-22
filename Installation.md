**Note 1**: The installer does **not** add/remove/alter entries into the Registry and does **not** alter any other system settings (like Environment Variables, Path, ...).

**Note 2**: **No** personal information is kept in any way. **No** cookies are used. Nexa does not attempt to connect to the internet.

**Note 3**: The installer is self contained and has everything on-board to successfully install the software. Most audioVideo servers in broadcast environments are not connected to the internet, for obvious safety reasons.

## Installation, step by step
These are the individual installer steps:

![p1](https://github.com/user-attachments/assets/4f222823-e12c-44c5-999b-e643e2f90ac4)

This is the Pynch Nexa EULA, read carefully and decided if you want to agree.

![p2](https://github.com/user-attachments/assets/bfb01234-5005-4fd8-ace0-3a71409d0654)

The EVS LinX Provider requires an extra EULA (Nexa ships with EVS LinX libraries that require this EULA), read it carefully and decided if you want to agree.

![p3](https://github.com/user-attachments/assets/41847716-a426-4144-ae40-add51ac2c890)

Typically, Nexa installs for the local user, with a link to the Nexa UI on the Desktop.

![p4](https://github.com/user-attachments/assets/18aa5ad3-a432-434f-b6b9-90bc2d72772d)

Nexa outputs json and html: json for machine consumption and html for human consumption. To make the user experience recognizable to your organisation, you can spefify a service name and description. Other material like logo and licenses can be customized later (see [configuration]())

![p5](https://github.com/user-attachments/assets/ab786fb2-41cd-4d67-a70b-3d0334e9b4bc)0

The root address is empty by default, but can be replaced with a path prefix, that will be visible in the root url of the service. So if you make root `/abc` the service root will be `http://<your ip>:8080/abc/v1`.

The port is 8080 by default.

Both can be configured later.

![p6](https://github.com/user-attachments/assets/3078ac22-a178-4ab3-8441-350d2ed1e092)

All set, ready to run

![p8](https://github.com/user-attachments/assets/a60cdc02-3fa0-42a3-8262-97c1c2c9d6f2)

## Installed files and locations

* Core files (Win 64bit only) are located in the `<Program Files>/Pynch/Nexa` folder.

* Providers (including the EVS LinX libraries) are installed in their own folder in `<User>/AppData/Local/Pynch/Nexa/Providers`. The provider folder will also contain all its dependencies and configuration files.

* www content is installed in `<User>/AppData/Local/Pynch/Nexa/wwwroot`

* Nexa configuration files in `<User>/AppData/Local/Pynch/Nexa/Config`

* Nexa log files in `<User>/AppData/Local/Pynch/Nexa/Logs`

## Uninstall

Uninstall from the App Settings